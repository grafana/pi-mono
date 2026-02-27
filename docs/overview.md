# Pi Monorepo -- Architecture Overview

This document provides a high-level map of the pi-mono repository, scoped to the packages relevant for building and deploying a fleet of AI agents.

## Package Dependency Graph

```mermaid
graph TD
    AI["@mariozechner/pi-ai<br/>Unified LLM API"]
    AGENT["@mariozechner/pi-agent-core<br/>Agent Runtime"]
    CODING["@mariozechner/pi-coding-agent<br/>Coding Agent CLI"]
    MOM["@mariozechner/pi-mom<br/>Slack Bot"]
    PODS["@mariozechner/pi-pods<br/>vLLM Deployment"]

    AGENT --> AI
    CODING --> AGENT
    CODING --> AI
    MOM --> CODING
    MOM --> AGENT
    MOM --> AI
    PODS -.->|"deploys LLM backends<br/>consumed by"| AI
```

## Package Responsibilities

### `@mariozechner/pi-ai` (packages/ai)

Unified multi-provider LLM streaming API. Handles model discovery, provider configuration, token/cost tracking, and context persistence. Supports 20+ providers (OpenAI, Anthropic, Google, Mistral, Groq, etc.) with tool calling, image input, thinking/reasoning, and cross-provider handoffs. All other packages depend on this for LLM communication.

### `@mariozechner/pi-agent-core` (packages/agent)

Stateful agent runtime with tool execution and event streaming. Manages the agent loop (prompt -> LLM call -> tool execution -> result injection -> next turn), message queuing (steering and follow-up), and state accumulation. This is a library -- it has no opinions about what tools exist, what the system prompt says, or how the agent is deployed.

### `@mariozechner/pi-coding-agent` (packages/coding-agent)

Interactive coding agent harness built on `pi-agent-core`. Adds the extension system, skill loading, prompt template expansion, session management, context compaction, and multiple execution modes (interactive TUI, print, JSON, RPC). This is the primary integration point for building custom agents -- its extension API and system prompt injection mechanisms allow full customization without source changes.

### `@mariozechner/pi-mom` (packages/mom)

Self-managing Slack bot that delegates to the pi agent. Demonstrates a production deployment pattern: persistent workspace, Docker sandboxing, self-installing tools, per-channel memory, and event scheduling. See [mom.md](mom.md) for the design rationale.

### `@mariozechner/pi-pods` (packages/pods)

CLI for deploying and managing self-hosted LLMs on GPU pods via SSH. Configures vLLM instances with OpenAI-compatible endpoints that can be consumed by `pi-ai` as a custom provider. Orthogonal to the agent stack -- useful when you need to self-host models instead of using commercial APIs.

## Layering

The stack has three layers:

| Layer | Package | Role |
|-------|---------|------|
| **LLM** | `pi-ai` | Provider abstraction, streaming, model registry |
| **Runtime** | `pi-agent-core` | Agent loop, tool execution, state management |
| **Harness** | `pi-coding-agent` | Extensions, skills, prompts, sessions, execution modes |

`pi-mom` and `pi-pods` are deployment-level concerns that sit alongside the harness layer. `pi-mom` uses the harness SDK. `pi-pods` provides LLM backends.

For fleet deployments, the typical integration path is:

1. Use `pi-coding-agent` as the agent harness (via CLI in print/JSON/RPC mode, or via the SDK)
2. Customize each agent's behavior through `.pi/SYSTEM.md`, extensions, and skills
3. Optionally use `pi-pods` to self-host models behind OpenAI-compatible endpoints

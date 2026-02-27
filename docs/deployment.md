# Deployment and Infrastructure

This document covers how to run pi agents in production: non-interactive execution modes, SDK embedding, self-hosted LLM backends, Docker sandboxing, and concrete patterns for Kubernetes and GitHub Actions deployments.

## Execution Modes

The coding agent supports four execution modes. For fleet deployments, you'll use print, JSON, or RPC mode.

### Print Mode

Single-shot execution. Runs the prompt, prints the final text response, exits.

```bash
pi -p "Analyze this codebase for security issues"
pi --mode print "Summarize the README"
```

Suitable for CI jobs, scripts, and one-off tasks. Exit code reflects success/failure.

### JSON Mode

Streams all agent events as JSONL (one JSON object per line) to stdout.

```bash
pi --mode json "Review the latest commit"
```

Each line is a typed event (`message_start`, `message_update`, `tool_execution_start`, etc.). Suitable for programmatic consumption where you need visibility into tool calls and intermediate steps.

### RPC Mode

Full bidirectional control over stdin/stdout using a JSON protocol.

```bash
pi --mode rpc
```

Supports: `prompt`, `steer`, `follow_up`, `abort`, `get_state`, `get_messages`, `set_model`, `fork`, `switch_session`, and more. See `packages/coding-agent/docs/rpc.md` for the full protocol reference.

RPC mode is the right choice when embedding pi in a long-running orchestrator process that needs to send multiple prompts, monitor progress, and control the agent.

### SDK Embedding

For Node.js/TypeScript processes, use the SDK directly instead of spawning a subprocess:

```typescript
import { createAgentSession } from "@mariozechner/pi-coding-agent";

const session = await createAgentSession({
  cwd: "/workspace",
  mode: "print",
});

// session provides the same capabilities as the CLI
```

## Self-Hosted LLM Backends (Pods)

The `pi-pods` package deploys vLLM on GPU pods via SSH, exposing OpenAI-compatible endpoints.

### How It Works

1. `pi pods setup` -- SSH into a GPU pod, install Python/CUDA/vLLM, detect GPUs
2. `pi start <model>` -- Allocate GPUs, start a vLLM instance, expose `http://{pod-ip}:{port}/v1`
3. `pi stop <model>` -- Stop the vLLM instance, release GPUs

The resulting endpoint is consumed by `pi-ai` as any OpenAI-compatible provider. Register it via an extension:

```typescript
pi.registerProvider("self-hosted", {
  baseUrl: "http://gpu-pod.internal:8001/v1",
  apiKey: "not-required",
  api: "openai-chat",
  models: [
    {
      id: "Qwen/Qwen3-32B",
      name: "Qwen3 32B (self-hosted)",
      reasoning: false,
      input: ["text"],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: 32768,
      maxTokens: 8192,
    },
  ],
});
```

### GPU Management

Pods supports multi-model deployments with automatic GPU allocation. Models are assigned GPUs round-robin (least-used first), with support for tensor and data parallelism for large models.

## Docker Sandboxing

The `mom` package demonstrates Docker-based sandboxing for agent execution:

- Commands execute via `docker exec` in an isolated Alpine container
- The working directory is mounted as a volume (`-v $(pwd)/data:/workspace`)
- Path translation maps host paths to container paths transparently

This pattern applies directly to fleet deployments: each agent runs in its own container with a mounted `.pi/` configuration directory.

## Kubernetes Deployment Patterns

### Directory Layout for Agent Configurations

Organize agent personalities in a configuration repository:

```
agent-configs/
  security-agent/
    .pi/
      SYSTEM.md
      APPEND_SYSTEM.md
      extensions/
        audit-logger.ts
      skills/
        owasp/SKILL.md
  deploy-agent/
    .pi/
      SYSTEM.md
      extensions/
        k8s-tools.ts
      skills/
        rollback/SKILL.md
  review-agent/
    .pi/
      SYSTEM.md
      skills/
        style-guide/SKILL.md
```

### ConfigMap for Agent Personality

Store each agent's `.pi/` directory as a ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: security-agent-config
  namespace: agents
data:
  SYSTEM.md: |
    You are a security review agent. You analyze code for vulnerabilities,
    misconfigurations, and compliance issues.

    Available tools: read, bash, grep, find (no write access).

    Report findings as structured JSON with severity levels.
  APPEND_SYSTEM.md: |
    Always check for OWASP Top 10 vulnerabilities.
    Flag any hardcoded credentials or secrets.
```

For extensions and skills (binary-like content), use a ConfigMap from a directory:

```bash
kubectl create configmap security-agent-extensions \
  --from-file=agent-configs/security-agent/.pi/extensions/ \
  -n agents

kubectl create configmap security-agent-skills \
  --from-file=agent-configs/security-agent/.pi/skills/ \
  -n agents
```

### API Keys as Secrets

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: agent-api-keys
  namespace: agents
type: Opaque
stringData:
  ANTHROPIC_API_KEY: "sk-ant-..."
  OPENAI_API_KEY: "sk-..."
```

### Pod Spec

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: security-agent
  namespace: agents
spec:
  containers:
    - name: agent
      image: node:22-slim
      command: ["npx", "@mariozechner/pi-coding-agent"]
      args:
        - "--mode"
        - "rpc"
      workingDir: /workspace
      envFrom:
        - secretRef:
            name: agent-api-keys
      volumeMounts:
        - name: pi-config
          mountPath: /workspace/.pi/SYSTEM.md
          subPath: SYSTEM.md
        - name: pi-config
          mountPath: /workspace/.pi/APPEND_SYSTEM.md
          subPath: APPEND_SYSTEM.md
        - name: extensions
          mountPath: /workspace/.pi/extensions
        - name: skills
          mountPath: /workspace/.pi/skills
        - name: workspace
          mountPath: /workspace/repo
  volumes:
    - name: pi-config
      configMap:
        name: security-agent-config
    - name: extensions
      configMap:
        name: security-agent-extensions
    - name: skills
      configMap:
        name: security-agent-skills
    - name: workspace
      emptyDir: {}
```

### Deployment Per Agent Personality

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: security-agent
  namespace: agents
spec:
  replicas: 2
  selector:
    matchLabels:
      app: security-agent
  template:
    metadata:
      labels:
        app: security-agent
        agent-type: security
    spec:
      containers:
        - name: agent
          image: node:22-slim
          command: ["npx", "@mariozechner/pi-coding-agent", "--mode", "rpc"]
          workingDir: /workspace
          envFrom:
            - secretRef:
                name: agent-api-keys
          volumeMounts:
            - name: pi-config
              mountPath: /workspace/.pi/SYSTEM.md
              subPath: SYSTEM.md
            - name: extensions
              mountPath: /workspace/.pi/extensions
            - name: skills
              mountPath: /workspace/.pi/skills
            - name: workspace
              mountPath: /workspace/repo
          resources:
            requests:
              memory: "256Mi"
              cpu: "100m"
            limits:
              memory: "1Gi"
              cpu: "500m"
      volumes:
        - name: pi-config
          configMap:
            name: security-agent-config
        - name: extensions
          configMap:
            name: security-agent-extensions
        - name: skills
          configMap:
            name: security-agent-skills
        - name: workspace
          emptyDir: {}
```

### Fleet Orchestrator Pattern

```mermaid
flowchart TD
    Orchestrator["Fleet Orchestrator<br/>(your service)"]

    subgraph K8s["Kubernetes Cluster"]
        SA["Security Agent<br/>RPC mode"]
        DA["Deploy Agent<br/>RPC mode"]
        RA["Review Agent<br/>RPC mode"]
    end

    subgraph Config["ConfigMaps"]
        SC[".pi/SYSTEM.md<br/>security personality"]
        DC[".pi/SYSTEM.md<br/>deploy personality"]
        RC[".pi/SYSTEM.md<br/>review personality"]
    end

    subgraph LLM["LLM Backends"]
        API["Commercial APIs<br/>(Anthropic, OpenAI)"]
        Self["Self-hosted vLLM<br/>(GPU pods)"]
    end

    Orchestrator -->|"stdin/stdout JSON"| SA
    Orchestrator -->|"stdin/stdout JSON"| DA
    Orchestrator -->|"stdin/stdout JSON"| RA

    SC -.-> SA
    DC -.-> DA
    RC -.-> RA

    SA & DA & RA --> API
    SA & DA & RA --> Self
```

The orchestrator communicates with each agent via the RPC protocol (stdin/stdout JSON). It can:

- Send prompts and receive streaming events
- Steer agents mid-execution
- Abort and retry on failures
- Monitor agent state

## GitHub Actions Patterns

### Single Agent Workflow

```yaml
name: Security Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Install pi
        run: npm install -g @mariozechner/pi-coding-agent

      - name: Run security agent
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          # Create agent personality
          mkdir -p .pi
          cat > .pi/SYSTEM.md << 'PROMPT'
          You are a security review agent. Analyze the git diff for:
          - Hardcoded secrets and credentials
          - SQL injection, XSS, command injection
          - Insecure cryptographic practices
          - Dependency vulnerabilities

          Output a structured report with severity levels.
          PROMPT

          # Run agent in print mode
          pi -p "Review the changes in this PR: $(git diff origin/main...HEAD)"
```

### Matrix Strategy for Multiple Agents

```yaml
name: Agent Fleet Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  agent-review:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        agent:
          - name: security
            prompt-file: .github/agent-prompts/security.md
            task: "Review for security vulnerabilities"
          - name: api-compat
            prompt-file: .github/agent-prompts/api-compat.md
            task: "Check for API breaking changes"
          - name: docs
            prompt-file: .github/agent-prompts/docs.md
            task: "Verify documentation is updated"
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Install pi
        run: npm install -g @mariozechner/pi-coding-agent

      - name: Run ${{ matrix.agent.name }} agent
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          mkdir -p .pi
          cp "${{ matrix.agent.prompt-file }}" .pi/SYSTEM.md

          DIFF=$(git diff origin/main...HEAD)
          pi -p "${{ matrix.agent.task }}: $DIFF"
```

### Reusable Workflow

```yaml
# .github/workflows/run-agent.yml
name: Run Pi Agent
on:
  workflow_call:
    inputs:
      system-prompt:
        required: true
        type: string
      task:
        required: true
        type: string
      model:
        required: false
        type: string
        default: "anthropic:claude-sonnet-4-5"
    secrets:
      ANTHROPIC_API_KEY:
        required: false
      OPENAI_API_KEY:
        required: false

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Install pi
        run: npm install -g @mariozechner/pi-coding-agent

      - name: Run agent
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: |
          pi --system-prompt "${{ inputs.system-prompt }}" \
             --model "${{ inputs.model }}" \
             -p "${{ inputs.task }}"
```

## Configuration Reference

### Environment Variables

API keys are resolved from environment variables per provider:

| Variable | Provider |
|----------|----------|
| `ANTHROPIC_API_KEY` | Anthropic |
| `OPENAI_API_KEY` | OpenAI |
| `GOOGLE_GENERATIVE_AI_API_KEY` | Google |
| `MISTRAL_API_KEY` | Mistral |
| `GROQ_API_KEY` | Groq |
| `XAI_API_KEY` | xAI |
| `DEEPSEEK_API_KEY` | DeepSeek |

### `.pi/` Directory Structure

```
.pi/
  SYSTEM.md              # Replace default system prompt
  APPEND_SYSTEM.md       # Append to system prompt
  extensions/            # TypeScript extension modules
    *.ts
  skills/                # Skill markdown files
    */SKILL.md
    *.md
  prompts/               # Prompt templates
    *.md
  themes/                # UI themes (interactive mode only)
    *.json
```

### CLI Flags for Non-Interactive Use

| Flag | Description |
|------|-------------|
| `-p <prompt>` | Print mode: single-shot execution |
| `--mode json` | JSON mode: JSONL event stream |
| `--mode rpc` | RPC mode: bidirectional JSON protocol |
| `--system-prompt <text\|file>` | Replace system prompt |
| `--append-system-prompt <text\|file>` | Append to system prompt |
| `--model <provider:model>` | Select model |
| `-e <path>` | Load extension from path |
| `--skill <path>` | Load skill from path |
| `--allowedTools <tools>` | Restrict available tools |

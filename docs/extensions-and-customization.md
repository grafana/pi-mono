# Extensions and Customization

This document covers how to customize agent behavior -- system prompts, tools, lifecycle hooks, and skills -- without modifying pi source code.

## System Prompt Injection

There are four mechanisms for customizing the system prompt, from simplest to most powerful.

### 1. Config Files (no code required)

Place markdown files in the project or global config directory:

| File | Scope | Effect |
|------|-------|--------|
| `.pi/SYSTEM.md` | Project | Replaces the entire default system prompt |
| `~/.pi/agent/SYSTEM.md` | Global | Replaces the entire default system prompt (project takes precedence) |
| `.pi/APPEND_SYSTEM.md` | Project | Appended to the base prompt (default or custom) |
| `~/.pi/agent/APPEND_SYSTEM.md` | Global | Appended to the base prompt |

For fleet deployments, `.pi/SYSTEM.md` is the primary mechanism. Each agent gets its own working directory with a `.pi/` folder containing its personality.

Example `.pi/SYSTEM.md`:

```
You are a security review agent. You analyze code changes for vulnerabilities,
misconfigurations, and compliance issues.

You have access to bash, read, grep, and find tools. You do not have write or
edit access.

When reviewing code:
- Check for hardcoded secrets and credentials
- Identify injection vulnerabilities (SQL, XSS, command injection)
- Flag insecure cryptographic practices
- Report findings in a structured format with severity levels
```

### 2. CLI Flags

```bash
pi --system-prompt "You are a security agent." -p "Review this diff"
pi --system-prompt ./prompts/security-agent.md -p "Review this diff"
pi --append-system-prompt "Always respond in JSON format."
```

Both flags accept a literal string or a file path (if the path exists, its contents are read).

### 3. Context Files (AGENTS.md)

Files named `AGENTS.md` or `CLAUDE.md` in the working directory (or any ancestor directory) are automatically discovered and appended to the system prompt under a `# Project Context` section. The global `~/.pi/agent/AGENTS.md` is also loaded.

These are useful for project-specific instructions that apply regardless of which agent personality is running.

### 4. Extensions (before_agent_start event)

Extensions can modify the system prompt per-turn via the `before_agent_start` event:

```typescript
import type { ExtensionFactory } from "@mariozechner/pi-coding-agent";

const extension: ExtensionFactory = (pi) => {
  pi.on("before_agent_start", async (event, ctx) => {
    return {
      systemPrompt: event.systemPrompt + "\n\nAdditional context for this turn."
    };
  });
};

export default extension;
```

If multiple extensions return `systemPrompt`, they chain -- each extension sees the prompt after previous modifications.

### Composition Order

The final system prompt is assembled in this order:

```mermaid
flowchart TD
    A["Base prompt<br/>(default or SYSTEM.md)"] --> B["Append prompt<br/>(APPEND_SYSTEM.md)"]
    B --> C["Project context<br/>(AGENTS.md / CLAUDE.md)"]
    C --> D["Skills section<br/>(formatted skill list)"]
    D --> E["Date/time + working directory"]
    E --> F["Extension modifications<br/>(before_agent_start)"]
    F --> G["Final system prompt"]
```

## Extensions

Extensions are TypeScript modules that hook into the agent lifecycle. They can register tools, subscribe to events, register commands, and interact with the user.

### Discovery

Extensions are auto-discovered from:

- `~/.pi/agent/extensions/*.ts` (global)
- `.pi/extensions/*.ts` (project-local)
- Explicit paths via CLI `-e` flag or settings

They are loaded at startup via jiti (TypeScript executed without a build step).

### Extension API

Each extension exports a default factory function that receives the `ExtensionAPI`:

```typescript
import type { ExtensionFactory } from "@mariozechner/pi-coding-agent";

const extension: ExtensionFactory = (pi) => {
  // Register tools, subscribe to events, register commands
};

export default extension;
```

### Registering Custom Tools

```typescript
import { Type } from "@sinclair/typebox";
import type { ExtensionFactory } from "@mariozechner/pi-coding-agent";

const extension: ExtensionFactory = (pi) => {
  pi.registerTool({
    name: "check_compliance",
    label: "Compliance Check",
    description: "Check a file against compliance rules",
    parameters: Type.Object({
      file: Type.String({ description: "Path to the file to check" }),
      rules: Type.Array(Type.String(), { description: "Rule IDs to check" }),
    }),
    async execute(toolCallId, params, signal, onUpdate, ctx) {
      // Implementation
      return {
        content: [{ type: "text", text: "Compliant" }],
        details: { passed: true },
      };
    },
  });
};

export default extension;
```

### Lifecycle Events

Extensions can subscribe to events covering the full agent lifecycle:

| Event | Phase | Can Modify |
|-------|-------|------------|
| `session_start` | Session | -- |
| `session_shutdown` | Session | -- |
| `resources_discover` | Startup | Skill/prompt/theme paths |
| `before_agent_start` | Per-prompt | System prompt, inject messages |
| `agent_start` / `agent_end` | Agent loop | -- |
| `turn_start` / `turn_end` | Per-turn | -- |
| `context` | Before LLM call | Message list |
| `message_start` / `message_update` / `message_end` | Streaming | -- |
| `input` | User input | Transform or handle input |
| `tool_call` | Before tool | Block execution |
| `tool_result` | After tool | Modify result |
| `tool_execution_start` / `tool_execution_end` | Tool lifecycle | -- |
| `model_select` | Model change | -- |

### Tool Wrapping

Extensions can intercept built-in tool calls via `tool_call` and `tool_result` events:

```typescript
const extension: ExtensionFactory = (pi) => {
  // Block write access for read-only agents
  pi.on("tool_call", async (event, ctx) => {
    if (event.toolName === "write" || event.toolName === "edit") {
      return { block: true, reason: "This agent has read-only access." };
    }
  });

  // Audit all bash commands
  pi.on("tool_result", async (event, ctx) => {
    if (event.toolName === "bash") {
      console.log(`[audit] bash: ${JSON.stringify(event.input)}`);
    }
  });
};

export default extension;
```

### Registering Commands, Shortcuts, and Flags

```typescript
const extension: ExtensionFactory = (pi) => {
  // Custom slash command
  pi.registerCommand("review", {
    description: "Start a code review",
    handler: async (args, ctx) => {
      // args is the string after "/review "
    },
  });

  // CLI flag (accessible via pi.getFlag())
  pi.registerFlag("strict-mode", {
    description: "Enable strict compliance checking",
    type: "boolean",
    default: false,
  });
};

export default extension;
```

### Registering Custom Providers

Extensions can register LLM providers for corporate proxies, custom endpoints, or OAuth-based access:

```typescript
const extension: ExtensionFactory = (pi) => {
  pi.registerProvider("corp-proxy", {
    baseUrl: "https://ai-proxy.corp.internal",
    apiKey: "CORP_AI_KEY",
    api: "openai-chat",
    models: [
      {
        id: "gpt-4o",
        name: "GPT-4o (corp proxy)",
        reasoning: false,
        input: ["text", "image"],
        cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
        contextWindow: 128000,
        maxTokens: 16384,
      },
    ],
  });
};

export default extension;
```

## Skills

Skills are markdown files that follow the [Agent Skills specification](https://agentskills.io/specification). They provide on-demand instructions that the agent reads when relevant.

### Discovery

Skills are auto-discovered from:

- `~/.pi/agent/skills/` (global)
- `.pi/skills/` (project-local)
- `~/.agents/skills/` (compatibility with other tools)
- Explicit paths via `--skill` CLI flag

Direct `.md` files in root directories and recursive `SKILL.md` files in subdirectories are both supported.

### How Skills Work

1. At startup, all discovered skills are validated against the spec (name format, description length)
2. Valid skills are listed in the system prompt with their name, description, and file path
3. When the agent decides a skill is relevant, it uses the `read` tool to load the full skill content
4. Skills with `disable-model-invocation: true` in frontmatter are hidden from the prompt (invoked only via `/skill:name`)

### Skill File Format

```markdown
---
name: kubernetes-deployment
description: Guide for deploying applications to Kubernetes clusters
---

# Kubernetes Deployment

When deploying to Kubernetes:

1. Generate a Deployment manifest with...
2. Create a Service for...
```

### Using Skills for Agent Specialization

For fleet deployments, skills define what each agent knows how to do:

```
agents/
  security-agent/.pi/
    SYSTEM.md                    # Security agent personality
    skills/
      owasp-checks/SKILL.md     # OWASP vulnerability checks
      cve-lookup/SKILL.md       # CVE database lookup
  deploy-agent/.pi/
    SYSTEM.md                    # Deployment agent personality
    skills/
      k8s-deploy/SKILL.md       # Kubernetes deployment guide
      rollback/SKILL.md         # Rollback procedures
```

## Prompt Templates

Prompt templates are markdown files that expand when typed as slash commands in the editor.

### Discovery

- `~/.pi/agent/prompts/*.md` (global)
- `.pi/prompts/*.md` (project-local)
- Explicit paths via `--prompt-template` CLI flag

### Format

```markdown
---
description: Review a pull request
---
Review PR #$1. Focus on security issues and API compatibility.
Check the diff, read changed files, and provide a structured report.
```

Arguments: `$1`, `$2` for positional, `$@` for all remaining, `${@:N}` for rest starting at N.

## Tool Scoping

The active tool set can be controlled at runtime:

- **Built-in tools**: `read`, `bash`, `edit`, `write`, `grep`, `find`, `ls`
- **Extension tools**: Registered via `pi.registerTool()`
- **Active set**: Controlled via `pi.setActiveTools(names)` or `pi.getActiveTools()`

The system prompt only describes active tools. Restricting tools is useful for creating read-only agents or agents with specialized capabilities.

## Putting It Together: Custom Agent Configuration

A complete agent personality is defined by its `.pi/` directory:

```
.pi/
  SYSTEM.md              # Agent personality and instructions
  APPEND_SYSTEM.md       # Additional instructions (optional)
  extensions/
    audit-logger.ts      # Custom extension
    tool-restrictions.ts # Block certain tools
  skills/
    domain-skill/SKILL.md  # Domain-specific knowledge
  prompts/
    review.md            # Prompt templates
```

No source code changes required. The agent is launched with:

```bash
cd /path/to/agent/workdir
pi -p "Your task here"
```

Or via the SDK:

```typescript
import { createAgentSession } from "@mariozechner/pi-coding-agent";

const session = await createAgentSession({
  cwd: "/path/to/agent/workdir",
  // .pi/ directory in cwd is auto-discovered
});
```

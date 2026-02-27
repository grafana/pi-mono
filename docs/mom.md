# Mom: Self-Managing Agent Design

This document explains why the `pi-mom` Slack bot is designed as a self-managing agent, how its bootstrap and persistence mechanisms work, and what patterns transfer to fleet deployments.

## Why Self-Managing

Traditional bots require manual setup: install dependencies, configure credentials, deploy with a fixed set of capabilities. When requirements change, someone redeploys.

Mom takes a different approach: the agent manages its own environment. It installs tools, configures credentials, creates custom scripts, and maintains persistent memory -- all through the same LLM-driven loop it uses for user requests.

The rationale:

- **Zero manual setup** -- Drop mom into a Slack workspace and it bootstraps itself. No playbooks, no provisioning scripts beyond starting the container.
- **Adaptive capabilities** -- When mom needs `jq` to parse JSON or `gh` to interact with GitHub, it installs them. No pre-baked dependency list that gets stale.
- **Persistent learning** -- Mom records what it installed, what worked, and what didn't in `MEMORY.md` files. Across sessions, it builds up domain knowledge without retraining.

## Bootstrap Sequence

When mom starts for a channel:

1. **Load environment state** -- Read `SYSTEM.md` from the channel's workspace directory. This file contains a log of all environment modifications the agent has made (installed packages, configured tools, created scripts).
2. **Restore environment** -- If the container was recreated, mom re-reads `SYSTEM.md` and reinstalls what's needed. The file is the source of truth for the environment, not the container state.
3. **Load memory** -- Read `MEMORY.md` (global) and channel-specific `MEMORY.md` for context that persists across conversations.
4. **Load skills** -- Discover and load custom tools (shell scripts with `SKILL.md` descriptors) that mom created in previous sessions.

## Self-Management Mechanisms

### Tool Creation

Mom creates its own tools as shell scripts with accompanying `SKILL.md` files:

```
data/skills/
  check-ci/
    SKILL.md         # Agent Skills spec file
    check-ci.sh      # Shell script implementing the tool
  deploy/
    SKILL.md
    deploy.sh
```

These are discovered by the agent's skill loading system and become available as on-demand instructions. Mom can create, modify, and delete these tools through normal conversation.

### Environment Persistence (SYSTEM.md)

Every modification mom makes to its environment is logged in `SYSTEM.md`:

- Packages installed (`apk add git jq curl`)
- Configuration files created
- Environment variables set
- Credentials stored

When the container restarts, mom reads this file to understand what state needs to be restored. This is not an automatic replay mechanism -- the agent reads the log and decides what to reinstall.

### Memory System (MEMORY.md)

Mom maintains two levels of memory:

- **Global** (`data/MEMORY.md`) -- Shared across all channels. Contains workspace-wide knowledge like available services, deployment procedures, team conventions.
- **Per-channel** (`data/{channel}/MEMORY.md`) -- Channel-specific context. Contains project details, recurring tasks, user preferences for that channel.

Memory files are read into the system prompt at the start of each conversation. Mom updates them when it learns something worth remembering.

### Event Scheduling

Mom can schedule events for future execution:

- **Immediate** -- Execute now (used for deferred tasks)
- **One-shot** -- Execute at a specific time
- **Periodic** -- Execute on a cron schedule

Events are stored in `data/events/` and processed by the main event loop. This enables use cases like daily CI checks, scheduled deployments, or periodic report generation.

## Workspace Structure

```
data/
  MEMORY.md                  # Global memory
  settings.json              # Global settings
  skills/                    # Global custom tools
  events/                    # Scheduled events
  {channel-id}/              # Per-channel directory
    MEMORY.md                # Channel memory
    log.jsonl                # Full message history (source of truth)
    context.jsonl            # LLM context (synced from log, includes tool results)
    attachments/             # User-uploaded files
    scratch/                 # Working directory for bash commands
    skills/                  # Channel-specific tools
```

### Message Storage

Mom uses a dual-log architecture:

- **`log.jsonl`** -- Complete channel history. Every message, tool call, and result. This is the source of truth that survives context compaction.
- **`context.jsonl`** -- The current LLM context window. Synced from `log.jsonl` but compacted when it exceeds the model's context limit. When compacted, older entries are summarized and the full history remains in `log.jsonl` for retrieval.

The agent can search `log.jsonl` to find information from conversations that were compacted out of the current context.

## Slack Integration

- **Socket Mode** -- No webhook server required. Mom connects to Slack via WebSocket, which simplifies deployment (no ingress, no TLS certificates, no public endpoints).
- **Per-channel queues** -- Messages are processed sequentially within each channel. Multiple channels run concurrently.
- **Thread-based details** -- Clean, concise messages in the main channel. Verbose tool output (bash results, file contents) goes into threads to keep the channel readable.

## Docker Sandboxing

Mom runs agent commands inside a Docker container:

```bash
docker run -d --name mom-sandbox \
  -v $(pwd)/data:/workspace \
  alpine:latest tail -f /dev/null
```

All `bash` tool executions go through `docker exec`:

```bash
docker exec mom-sandbox sh -c "cd /workspace && <command>"
```

Path translation maps host paths (`/Users/.../data/`) to container paths (`/workspace/`) transparently. The agent sees `/workspace` as its working directory.

This provides:

- **Isolation** -- The agent can only access mounted volumes
- **Reproducibility** -- A fresh container starts from a known state
- **Safety** -- Mistakes are contained; `rm -rf /` destroys the container, not the host

## Lessons for Fleet Agents

Mom's design demonstrates several patterns that apply to fleet deployments:

### Persistent Workspace per Agent

Each agent should have its own persistent directory (volume mount in K8s) with:

- System prompt and configuration (`.pi/SYSTEM.md`)
- Skills and extensions (`.pi/skills/`, `.pi/extensions/`)
- Memory files for cross-session context
- Working directory for task execution

### Self-Describing Environment

Rather than baking dependencies into a container image, let agents install what they need and record what they installed. This makes agents adaptable without image rebuilds. The `SYSTEM.md` environment log pattern from mom can be adopted for fleet agents that need to evolve their tooling.

### Dual-Log Architecture

For agents that run many turns or long sessions, separate the full history (`log.jsonl`) from the active context (`context.jsonl`). This allows context compaction without losing history, and lets agents search older conversations when needed.

### Container-Based Isolation

Run each agent's tool execution inside a container. Mount only the directories the agent needs. This limits blast radius and makes cleanup trivial (delete the container, recreate from scratch).

# Agent Data Flow

This document describes the end-to-end flow from user prompt to agent response, covering the agent loop, LLM streaming, tool execution, and state management.

## High-Level Flow

```mermaid
sequenceDiagram
    participant Caller as Caller (CLI / SDK / RPC)
    participant Agent as Agent
    participant Loop as Agent Loop
    participant LLM as LLM Provider
    participant Tool as Tool

    Caller->>Agent: prompt(message)
    Agent->>Loop: agentLoop(messages, context, config)
    loop Until no more tool calls or messages
        Loop->>Loop: transformContext(AgentMessage[])
        Loop->>Loop: convertToLlm(AgentMessage[] -> Message[])
        Loop->>LLM: streamFn(model, context, options)
        LLM-->>Loop: AssistantMessageEvent stream
        Loop-->>Agent: message_start / message_update / message_end

        alt Has tool calls
            loop For each tool call
                Loop->>Tool: tool.execute(id, args, signal)
                Tool-->>Loop: AgentToolResult
                Loop-->>Agent: tool_execution_start / tool_execution_end
                Loop->>Loop: Check steering queue
            end
            Loop->>Loop: Add tool results to context
        end

        Loop->>Loop: Check follow-up queue
    end

    Loop-->>Agent: agent_end(newMessages)
    Agent-->>Caller: Promise resolves
```

## Entry Points

The agent loop has two entry points, both in `packages/agent/src/agent-loop.ts`:

- **`agentLoop(prompts, context, config)`** -- Starts a new conversation turn. The prompt messages are appended to the context before the first LLM call.
- **`agentLoopContinue(context, config)`** -- Continues from existing context without adding new messages. Used for retries and resuming after tool results.

The `Agent` class (`packages/agent/src/agent.ts`) wraps these into higher-level methods:

- **`agent.prompt(input)`** -- Validates the agent isn't already streaming, constructs user messages, calls `agentLoop`.
- **`agent.continue()`** -- Checks for queued steering/follow-up messages, calls `agentLoop` or `agentLoopContinue` as appropriate.

## The Agent Loop

The loop in `runLoop()` has two nested layers:

```
Outer loop (follow-ups):
  Check for follow-up messages after agent would otherwise stop.
  If found, inject them and continue.

  Inner loop (tool calls + steering):
    1. Inject any pending steering messages into context
    2. Stream assistant response from LLM
    3. If error or aborted: emit turn_end, agent_end, return
    4. Extract tool calls from response
    5. Execute tool calls sequentially
    6. After each tool: check steering queue (skip remaining tools if interrupted)
    7. Add tool results to context
    8. Emit turn_end
    9. Check for more steering messages
    Loop back to step 1 if there are tool calls or steering messages
```

### Streaming the Assistant Response

`streamAssistantResponse()` is where `AgentMessage[]` becomes `Message[]` for the LLM:

1. **`transformContext()`** (optional) -- Operates on `AgentMessage[]`. Used for context pruning, injecting external context, or rewriting messages before the LLM sees them.
2. **`convertToLlm()`** -- Converts `AgentMessage[]` to `Message[]`. Filters out custom message types that the LLM shouldn't see (UI notifications, status messages). Default implementation keeps only `user`, `assistant`, and `toolResult` messages.
3. **Build LLM context** -- Combines `systemPrompt`, converted `messages`, and `tools` into a `Context` object.
4. **Call `streamFn()`** -- Default is `streamSimple()` from `pi-ai`. Returns an `AssistantMessageEventStream`.

The stream emits these events:

| Event | Description |
|-------|-------------|
| `start` | Initial partial message, pushed into context |
| `text_start/delta/end` | Text content streaming |
| `thinking_start/delta/end` | Reasoning/thinking blocks |
| `toolcall_start/delta/end` | Tool call arguments streaming |
| `done` | Final message with usage stats and stop reason |
| `error` | Error with partial message |

During streaming, the partial message is updated in-place in `context.messages`. On `done`, the final message replaces the partial.

## Tool Execution

`executeToolCalls()` processes tool calls sequentially:

1. Extract `toolCall` content blocks from the assistant message
2. For each tool call:
   - Find the tool by name in `context.tools`
   - Validate arguments against the tool's TypeBox schema
   - Call `tool.execute(id, args, signal, onUpdate)`
   - Emit `tool_execution_start`, optional `tool_execution_update` events, then `tool_execution_end`
   - Create a `ToolResultMessage` with the result content
   - **Check the steering queue** -- if the user has injected a steering message, skip remaining tool calls (they get `"Skipped due to queued user message."` results)
3. All tool result messages are added to `context.messages` for the next LLM call

## State Management

### Within a Run

State during a single `prompt()` call is managed through:

- **`currentContext`** (`AgentContext`) -- Mutable. Contains `systemPrompt`, `messages[]`, and `tools[]`. Messages accumulate here as the loop progresses.
- **`newMessages`** (`AgentMessage[]`) -- Tracks all messages created during this run (prompts, assistant responses, tool results). Returned in the `agent_end` event.

### Across Runs

The `Agent` class maintains persistent state in `Agent._state` (`AgentState`):

```
AgentState {
  systemPrompt: string
  model: Model
  thinkingLevel: ThinkingLevel
  tools: AgentTool[]
  messages: AgentMessage[]       -- full conversation history
  isStreaming: boolean
  streamMessage: AgentMessage    -- current partial message during streaming
  pendingToolCalls: Set<string>  -- tool calls currently executing
  error?: string
}
```

Each completed message is appended via `appendMessage()`. The message history is never cleared unless `reset()` or `clearMessages()` is called explicitly.

## Steering and Follow-Up Queues

The `Agent` class maintains two message queues for mid-run interruptions:

### Steering Messages

- Queued via `agent.steer(message)`
- Polled after each tool execution
- When found: remaining tool calls are skipped, steering messages are injected into context, and the LLM is called again
- Mode: `"one-at-a-time"` (default) delivers one per poll, `"all"` delivers all at once

### Follow-Up Messages

- Queued via `agent.followUp(message)`
- Polled only when the agent would otherwise stop (no more tool calls, no steering)
- When found: messages are injected and the agent continues with another turn
- Mode: `"one-at-a-time"` (default) or `"all"`

```mermaid
stateDiagram-v2
    [*] --> StreamResponse
    StreamResponse --> ExecuteTools: has tool calls
    StreamResponse --> CheckFollowUp: no tool calls
    ExecuteTools --> CheckSteering: after each tool
    CheckSteering --> SkipRemainingTools: steering message found
    CheckSteering --> ExecuteTools: no steering, more tools
    ExecuteTools --> CheckSteering2: all tools done
    CheckSteering2 --> StreamResponse: steering or more tool calls
    CheckSteering2 --> CheckFollowUp: nothing pending
    SkipRemainingTools --> StreamResponse: inject steering
    CheckFollowUp --> StreamResponse: follow-up found
    CheckFollowUp --> [*]: nothing queued
```

## Key Types

| Type | Package | Role |
|------|---------|------|
| `AgentMessage` | agent | Union of `Message` + custom messages (via declaration merging) |
| `AgentState` | agent | Full agent state: prompt, model, tools, messages, streaming status |
| `AgentContext` | agent | Per-run context: `systemPrompt`, `messages[]`, `tools[]` |
| `AgentTool<TParams, TDetails>` | agent | Tool with TypeBox schema, label, and `execute()` function |
| `AgentLoopConfig` | agent | Loop configuration: model, convertToLlm, transformContext, queues |
| `AgentEvent` | agent | Lifecycle events emitted during a run |
| `Message` | ai | LLM message: `UserMessage`, `AssistantMessage`, `ToolResultMessage` |
| `Context` | ai | LLM call context: `systemPrompt`, `messages`, `tools` |
| `AssistantMessageEvent` | ai | Streaming events from LLM providers |
| `EventStream<T, R>` | ai | Async iterable with push/consume semantics |
| `StreamFn` | agent | Signature for the LLM streaming function |

## Custom Message Types

The `AgentMessage` type is extensible via TypeScript declaration merging:

```typescript
declare module "@mariozechner/pi-agent-core" {
  interface CustomAgentMessages {
    artifact: ArtifactMessage;
    notification: NotificationMessage;
  }
}
```

Custom messages flow through the agent loop but are filtered out by `convertToLlm()` before the LLM sees them. They're useful for:

- Persisting application state alongside conversation history
- Emitting UI events that should be recorded in the session
- Adding metadata that extensions need across turns

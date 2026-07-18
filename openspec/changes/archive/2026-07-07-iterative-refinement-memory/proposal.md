## Why

The multi-agent orchestrator generates impressive React components in a single shot, but every conversation starts from a blank slate. Users see a result, want to tweak it ("make the sidebar wider", "change the color to emerald", "add a chart"), and have to re-prompt everything from scratch. This limits the system to one-and-done demos instead of a collaborative design tool you can iterate with.

## What Changes

- **Conversation Memory**: The orchestrator remembers the last generated code, design tokens, and execution plan across turns within a conversation session.
- **Iterative Refinement Loop**: Users can request modifications to the last generated component. The system treats the previous output as the starting state and generates a delta.
- **Refinement-Aware Supervisor Routing**: The LLM Supervisor recognizes refinement intents ("make it wider", "change the color") and routes to only the necessary agents (e.g., Coder only, skipping Planner + Designer).
- **Library-to-Refinement Pipeline**: Users can load a saved component from the Component Library as the starting point for a new refinement session.
- **Context Injection into Agent Prompts**: Previous code, design tokens, and conversation history are injected into agent system prompts so agents know what they're modifying.

## Capabilities

### New Capabilities
- `memory-context`: Persistent conversation memory for the orchestrator — stores the last code output, design tokens, execution plan, and conversation summary per session, and injects them as context into subsequent agent prompts.
- `refinement-loop`: Iterative refinement pipeline — detects refinement vs. greenfield intents, loads previous state as starting context, routes to minimal required agents, and returns a diff-style update rather than regenerating from scratch.

### Modified Capabilities
*(No existing spec requirements are changing — refinement adds new capabilities alongside the existing single-shot flow.)*

## Impact

- **Backend (`phase-2/orchestrator.py`)**: New stateful session manager; modified `execute()` to accept optional `previous_state` parameter; refinement-aware Supervisor prompt.
- **Backend (`phase-2/agents/coder.py`, `designer.py`)**: Agent prompts updated to receive "previous output" context and produce deltas.
- **Backend (`phase-2/app.py`)**: New request field `previous_state` in `OrchestrateRequest` model.
- **Frontend (`OrchestratorWorkspace.tsx`)**: Parse new SSE event types (`refinement-delta`, `context-loaded`); thread `previousState` into subsequent API calls; auto-detect refinement intent from user messages.
- **Frontend (`PreviewSandbox.tsx`)**: "Refine from Library" button to seed a refinement session from saved components.
- **Frontend SSE event types**: Add `refinement-delta`, `context-loaded` event types.
- **No new external dependencies**.

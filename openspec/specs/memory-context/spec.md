# Capability: memory-context

## Purpose
TBD - Persistent conversation memory context for multi-turn agent orchestration.

## Requirements

### Requirement: Session state tracking
The orchestrator backend SHALL maintain an in-memory session state store, keyed by `session_id`, that persists the last generated `code`, `design` tokens, `plan`, and a `conversation_summary` across turns within a conversation.

#### Scenario: Storing session state after generation
- **WHEN** the orchestrator finishes executing a prompt and emits an `artifact-ready` SSE event
- **THEN** the system stores the generated code, design tokens, and execution plan in the session state entry for the given `session_id`

#### Scenario: Session state isolation between conversations
- **WHEN** two different `session_id` values are active concurrently
- **THEN** each session's state is stored and retrieved independently with no cross-contamination

### Requirement: Session state expiration
The session state store SHALL expire entries after 30 minutes of inactivity, removing the entry on the next state access.

#### Scenario: Expired session cleanup
- **WHEN** a session has had no activity for more than 30 minutes
- **THEN** the next state lookup returns empty state (as if no session exists)

### Requirement: Previous state injection into agent prompts
When a request includes `previous_state`, the orchestrator SHALL inject the previous code, design tokens, and plan into the relevant agent prompts as context.

#### Scenario: Previous code injected into Coder prompt
- **WHEN** a refinement request includes `previous_state.code` containing React component code
- **THEN** the Coder agent system prompt includes the full previous code block with instructions to modify rather than rewrite from scratch

#### Scenario: Previous design injected into Designer prompt
- **WHEN** a refinement request includes `previous_state.design` containing design tokens
- **THEN** the Designer agent system prompt includes the previous design tokens with instructions to modify only what the user requested

### Requirement: API contract for session state
The `OrchestrateRequest` model SHALL accept optional `session_id`, `is_refinement`, and `previous_state` fields alongside the existing fields.

#### Scenario: Sending a refinement request
- **WHEN** the frontend sends a POST to `/query-orchestrate` with `session_id`, `is_refinement: true`, and `previous_state` containing code and design
- **THEN** the backend uses the provided `previous_state` as the starting context for agent execution

#### Scenario: Sending a greenfield request
- **WHEN** the frontend sends a POST to `/query-orchestrate` without `previous_state`
- **THEN** the backend executes the normal greenfield pipeline with no context injection

### Requirement: Context-loaded SSE event
The orchestrator SHALL emit a `context-loaded` SSE event at the start of a refinement turn, indicating that previous state was loaded.

#### Scenario: Emitting context-loaded event
- **WHEN** the orchestrator begins executing a refinement request with non-empty `previous_state`
- **THEN** the first SSE event in the stream is `{"type": "context-loaded", "refinement": true}`

### Requirement: Conversation summary generation
The orchestrator SHALL generate a short natural-language summary of each refinement turn and append it to the session state's `conversation_summary`.

#### Scenario: Summary updated after each turn
- **WHEN** a refinement turn completes and emits `artifact-ready`
- **THEN** the `conversation_summary` in the session state is updated with a brief summary of what changed in this turn

### Requirement: Code length capping
The system SHALL cap `previous_state.code` at 8000 characters, truncating from the end if exceeded, and cap `conversation_summary` at 500 characters.

#### Scenario: Code truncated at cap
- **WHEN** the previous state code exceeds 8000 characters
- **THEN** the system truncates the code to 8000 characters and emits a warning in the SSE stream

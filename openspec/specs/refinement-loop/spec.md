# Capability: refinement-loop

## Purpose
TBD - Iterative refinement loop pipeline allowing users to update generated components.

## Requirements

### Requirement: Frontend refinement intent detection
The OrchestratorWorkspace SHALL detect refinement intent by checking if the current `generatedCode` is non-empty AND the user's message matches a set of refinement trigger keywords.

#### Scenario: Refinement flag set for modification keywords
- **WHEN** generatedCode is non-empty and the user message starts with "make", "change", "update", "add", "remove", "modify", "tweak", "adjust", "widen", "narrow", "increase", "decrease", "redo", or "fix"
- **THEN** the frontend sets `is_refinement: true` and attaches `previous_state` to the API request

#### Scenario: Greenfield prompt when no prior code
- **WHEN** generatedCode is empty (no prior generation exists)
- **THEN** the frontend sends the request without `is_refinement` or `previous_state`

### Requirement: Supervisor refinement-aware routing
The Supervisor LLM prompt SHALL include instructions to recognize refinement requests and route to only the necessary agents when previous state is present.

#### Scenario: Cosmetic change routes to Designer only
- **WHEN** the request includes `previous_state` and the prompt is purely cosmetic ("change the accent color to emerald")
- **THEN** the Supervisor routes only to the Designer agent, skipping Planner and Coder

#### Scenario: Structural change routes to Coder only
- **WHEN** the request includes `previous_state` and the prompt is structural ("widen the sidebar to 80px")
- **THEN** the Supervisor routes only to the Coder agent, skipping Planner and Designer

#### Scenario: Complex refinement routes to full pipeline
- **WHEN** the request includes `previous_state` but the prompt describes a significant redesign ("turn this into a three-column dashboard with charts")
- **THEN** the Supervisor routes to Planner, Designer, and Coder as needed

### Requirement: Refinement-delta SSE event
The orchestrator SHALL emit a `refinement-delta` SSE event at the end of a refinement turn, containing a natural-language summary of what changed.

#### Scenario: Delta summary emitted
- **WHEN** a refinement turn completes successfully
- **THEN** the final SSE event before `artifact-ready` is `{"type": "refinement-delta", "summary": "Increased sidebar width from 64px to 80px, changed accent to emerald-500"}`

### Requirement: Library-to-refinement pipeline
The PreviewSandbox SHALL provide a "Refine from Library" button that loads a saved component's code and design tokens as the starting state for a new refinement session.

#### Scenario: Loading from library
- **WHEN** the user clicks "Refine from Library" on a saved component in the Component Library
- **THEN** the system loads the component's code and design tokens into the session state and opens a new refinement turn

### Requirement: Coder modification-preserving prompt
The Coder agent system prompt SHALL include explicit instructions to modify existing code rather than regenerate from scratch when previous code context is provided.

#### Scenario: Coder produces targeted modification
- **WHEN** the Coder receives previous code and a refinement request ("widen the sidebar")
- **THEN** the Coder modifies only the relevant sections of the code rather than producing an entirely new component

### Requirement: Artifact-ready event carries refinement metadata
The `artifact-ready` SSE event SHALL carry a `refinement` boolean field and `turn_count` when emitted during a refinement turn.

#### Scenario: Refinement metadata in artifact-ready
- **WHEN** a refinement turn completes and emits `artifact-ready`
- **THEN** the event includes `{"refinement": true, "turn_count": 3}` to indicate this was the third refinement of the session

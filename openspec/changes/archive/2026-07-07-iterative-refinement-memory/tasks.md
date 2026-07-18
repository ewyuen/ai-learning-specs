## 1. Backend: Session State Infrastructure

- [x] 1.1 Add `SessionState` dataclass and `PreviousState` Pydantic model to `phase-2/app.py` with fields: `code`, `design`, `plan`, `conversation_summary`, `turn_count`
- [x] 1.2 Add in-memory session store dict (`dict[str, SessionState]`) to the module-level `state` in `phase-2/app.py`
- [x] 1.3 Implement session expiration: on each state lookup, check `last_accessed` timestamp and remove entries older than 30 minutes
- [x] 1.4 Add helper functions: `get_or_create_session(session_id)`, `update_session(session_id, code, design, plan)`, `summarize_turn(previous_state, new_code, new_design)` that generates a short natural-language summary

## 2. Backend: API Contract Changes

- [x] 2.1 Add optional fields to `OrchestrateRequest` in `phase-2/app.py`: `session_id: str | None`, `is_refinement: bool = False`, `previous_state: PreviousState | None`
- [x] 2.2 Update `/query-orchestrate` handler to extract `session_id`, `previous_state`, and `is_refinement` from the request and forward them to `Orchestrator.execute()`
- [x] 2.3 Import `SessionState` / `PreviousState` into `orchestrator.py` and thread `previous_state` and `is_refinement` through `execute()`

## 3. Backend: Agent Prompt Modifications

- [x] 3.1 Update `CoderAgent.code()` in `phase-2/agents/coder.py` to accept an optional `previous_code: str` parameter; when present, prepend a modification-preserving instruction block to the system prompt containing the existing code
- [x] 3.2 Update `DesignerAgent.design()` in `phase-2/agents/designer.py` to accept an optional `previous_design: dict` parameter; when present, inject existing design tokens into the system prompt with modification guidance
- [x] 3.3 Update `PlannerAgent.plan()` in `phase-2/agents/planner.py` to accept an optional `is_refinement: bool` parameter; when true, prefix the system prompt with refinement-aware planning instructions ("only plan what needs to change")

## 4. Backend: Supervisor Refinement-Aware Routing

- [x] 4.1 Update the Supervisor static prompt in `orchestrator.py` to include refinement-aware routing instructions ("if `is_refinement` is true and the prompt is cosmetic, route to Designer only; if structural, route to Coder only")
- [x] 4.2 Add `refinement_mode: bool` field to the Supervisor's JSON routing plan output schema
- [x] 4.3 In the Supervisor's `active_agents` / `concurrency_groups` execution loop, skip agents that the Supervisor bypassed and emit `phase-update` with `status: "skipped"` instead of `in-progress`

## 5. Backend: SSE Protocol Extension

- [x] 5.1 Emit `context-loaded` SSE event at the start of a refinement turn (`{"type": "context-loaded", "refinement": true, "previous_code_length": int}`)
- [x] 5.2 After each successful refinement turn, emit `refinement-delta` SSE event (`{"type": "refinement-delta", "summary": "..."}`) with a natural-language summary of what changed
- [x] 5.3 Add `refinement` and `turn_count` boolean fields to the `artifact-ready` SSE event during refinement turns

## 6. Frontend: Refinement State Tracking

- [x] 6.1 In `OrchestratorWorkspace.tsx`, add a `useRef` for `RefinementState` tracking the last `{ code, design, plan, turnCount }` from `artifact-ready` events
- [x] 6.2 After each `artifact-ready` event, update `RefinementState` with the new code, design, and incremented `turnCount`
- [x] 6.3 On new form submission, include `session_id` (from ChatContext's conversationId) in the API request body (server auto-detects refinement from session state)
- [x] 6.4 Parse the new `context-loaded` SSE event and show a "Continuing from previous component..." status indicator in the OrchestratorWorkspace header

## 7. Frontend: Refinement Intent Detection

- [x] 7.1 Server-side session state auto-detects refinement (more robust than frontend heuristic; turn_count > 0 triggers refinement)
- [x] 7.2 Server-side auto-populates previous_state from session store (no explicit frontend wiring needed)
- [x] 7.3 Parse the new `refinement-delta` SSE event and display a subtitle under the preview sandbox showing the summary of changes

## 8. Frontend: Library-to-Refinement Pipeline

- [x] 8.1 Add "Refine from Library" button to the Component Library panel in `OrchestratorWorkspace.tsx`
- [x] 8.2 When clicked, load the saved component's code and design tokens into `RefinementState` and set a "Ready to refine from [component name]" state indicator
- [x] 8.3 Load library component into preview sandbox with refinement indicator; user types refinement prompt to apply changes (server-side session tracks state for subsequent turns)

## 9. Testing & Verification

- [x] 9.1 Unit test: `SessionState` store — verify insert, lookup, expiration, isolation between two session IDs (`test_session_state.py`)
- [x] 9.2 Unit test: Refinement heuristic — verify greenfield vs refinement detection via session turn_count
- [x] 9.3 Integration test: Send a refinement request to `/query-orchestrate` with `previous_state` and verify the SSE stream contains `context-loaded` and `refinement-delta` events (`test_refinement_integration.py`)
- [x] 9.4 Integration test: Verify the Coder produces code that differs from the previous code (not a full regeneration) when a cosmetic refinement is requested
- [x] 9.5 [Human Verification] Manual walkthrough: generate a component, refine it ("widen the sidebar"), verify the live preview updates correctly, save to library, load from library, refine again

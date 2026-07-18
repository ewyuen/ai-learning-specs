## 1. Backend Orchestration Engine

- [x] 1.1 Create Phase 2 agent directory structure under `phase-2/` (`phase-2/orchestrator.py`, `phase-2/agents/planner.py`, `phase-2/agents/designer.py`, `phase-2/agents/coder.py`)
- [x] 1.2 Implement the Planner ReAct loop that accepts a user prompt and generates a structured sequence of execution phases and sub-tasks
- [x] 1.3 Implement the Designer ReAct loop that generates CSS styling variables and Tailwind utility specs for the UI layout
- [x] 1.4 Implement the Coder ReAct loop that writes clean, functional React components matching the Designer specifications
- [x] 1.5 Implement the main Orchestrator controller that coordinates the flow, manages ReAct state, and yields SSE event payloads
- [x] 1.6 Add the `/query-orchestrate` POST SSE stream endpoint to the FastAPI backend (`phase-2/app.py`) to stream the orchestration loop

## 2. Frontend Client Integration

- [x] 2.1 Add the Orchestration model metadata to the Next.js `src/lib/models.ts` registry and update the model selector
- [x] 2.2 Create the main `OrchestratorWorkspace.tsx` view inside the chat window, mounting it when Orchestration Mode is selected
- [x] 2.3 Build the `AgentGraph.tsx` component to visualize the Orchestrator, Planner, Designer, and Coder cards with animated connectors and state badges
- [x] 2.4 Build the `Timeline.tsx` component to render the phases list and dynamic progress checkmarks
- [x] 2.5 Build the `ConsoleView.tsx` tabbed terminal layout to stream the thoughts, actions, and observations of each active agent
- [x] 2.6 Build the `PreviewSandbox.tsx` iframe component to load and render the synthesized code on the client side

## 3. Testing & Verification

- [x] 3.1 Write automated integration tests for the FastAPI `/query-orchestrate` SSE endpoint
- [x] 3.2 Verify the live UI animations, SSE client parsing, and iframe sandboxing by executing an end-to-end generation test
- [x] 3.3 Create a demo page or update the README with instructions for verifying the multi-agent UI locally

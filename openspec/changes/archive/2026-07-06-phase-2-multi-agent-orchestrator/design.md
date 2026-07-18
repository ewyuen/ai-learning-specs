## Context

The generic-ai-client currently operates as a single-turn chatbot or a Local RAG query client. In Phase 2, we are extending the system to support a programmatic multi-agent orchestration loop. This loop delegates complex developer tasks to specialist sub-agents (Planner, Designer, Coder, Orchestrator) and displays real-time execution steps and logs in a dedicated frontend dashboard.

## Goals / Non-Goals

**Goals:**
- Implement a FastAPI backend orchestrator that coordinates a multi-agent ReAct loop using specialist agents.
- Stream granular, real-time agent updates (thoughts, actions, tool executions, phase status, code changes) to the client using Server-Sent Events (SSE).
- Design and build the `OrchestratorWorkspace` React UI with four interactive components:
  1. **Agent Graph**: Animates active data streams and shows agent state.
  2. **Interactive Timeline**: Renders phases/tasks and checks them off as they complete.
  3. **Console View**: Shows tabbed terminal streams of agent reasoning logs.
  4. **Preview Sandbox**: Integrates an iframe displaying a live hot-reloaded rendering of the generated code.
- Successfully generate a responsive web component or page based on a user prompt.

**Non-Goals:**
- Designing or coding multi-file, full-stack backends.
- Persisting generated sandboxes in the cloud (rendering in-memory/in-browser is sufficient).

## Decisions

### 1. Communication Protocol: Server-Sent Events (SSE)
- **Alternatives Considered**: WebSockets, HTTP Polling.
- **Decision & Rationale**: We will use Server-Sent Events (SSE). SSE supports unidirectional text streaming, which matches the flow of thoughts and status events from the backend to the UI. It operates over standard HTTP/2, does not require custom socket handshakes, and handles connection dropouts gracefully.

### 2. Execution Model: Graph-Based Hybrid Execution
- **Alternatives Considered**: Strict Sequential Pipeline (Planner ➔ Designer ➔ Coder ➔ Synthesizer) vs. Fully Autonomous Multi-Agent Chat.
- **Decision & Rationale**: We will use a Graph-Based Hybrid Execution model. The Planner generates a structured task list divided into sequential phases. Within a phase, independent tasks (e.g. Designer generating style colors and Coder setting up boilerplate state hooks) can run in parallel using Python's `asyncio.gather` to reduce execution latency.

### 3. Client-Side Sandbox Compilation
- **Alternatives Considered**: Server-side React compilation/bundling vs. Client-side static preview.
- **Decision & Rationale**: We will compile and render the preview using an inline `<iframe>` with `srcDoc`. The iframe will load Tailwind CSS (via CDN) and use client-side Babel or dynamic ES modules to execute the generated React component code in isolation. This keeps the frontend fast, secure, and free from server-side compilation delays.

## Risks / Trade-offs

- **[Risk] Infinite agent loops / Runaway token usage** ➔ **[Mitigation]** Impose strict limits on ReAct steps (e.g., maximum 8 iterations per agent call) and implement a global timeout (e.g., 3 minutes) alongside a frontend "Stop" button that sends a cancellation signal to the backend.
- **[Risk] High latency during generation** ➔ **[Mitigation]** Parallelize independent sub-tasks and stream incremental logs/thoughts immediately so the user remains engaged and can see active progress in real time.
- **[Risk] Code execution safety in sandbox** ➔ **[Mitigation]** Apply standard `sandbox` attributes to the `<iframe>` (e.g., `allow-scripts`, but restrict `allow-same-origin` or form submission unless explicitly required) to isolate generated scripts from the parent app and local storage.

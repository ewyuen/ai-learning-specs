## Why

The generic-ai-client requires a robust mechanism for executing and monitoring complex, multi-step development goals. A multi-agent orchestration loop (integrating Orchestrator, Planner, Designer, and Coder skills) with a dedicated progress and coordination UI will provide users with a transparent, real-time visualization of agent thought processes, action phases, and generated outputs.

## What Changes

- **Orchestration Mode**: Introduce a toggle or model option in the Model Selector to activate the orchestrator workflow.
- **Agent Graph Component**: Implement a visual representation of the sub-agent network (Orchestrator, Planner, Designer, Coder) showing active communication and status (Pulsing halo for active, green check for complete, amber for tool execution).
- **Interactive Phase Timeline**: Provide a step-by-step checklist of sequential and parallel phases (Planning, Design, Implementation, Integration) with progress meters and elapsed execution time.
- **Agent Thought Stream Console**: Provide a tabbed terminal-like interface to view ReAct reasoning logs (Thoughts, Actions, Observations) for each active agent.
- **Code & Sandbox Preview**: Add tabs to inspect the generated code files and view a live iframe sandbox of the compiled landing page/component.
- **Backend SSE API Endpoint**: Create a `/api/orchestrate` streaming endpoint (using Server-Sent Events) to run the ReAct loops of the specialist agents in Python and stream events to the frontend.

## Capabilities

### New Capabilities
<!-- None -->

### Modified Capabilities
- `multi-agent-orchestrator`: Add requirements for the programmatic orchestration loop, sub-agent roles (Planner, Designer, Coder), and the corresponding progress/coordination UI.

## Impact

- **generic-ai-client (Next.js)**: Adds UI components (`OrchestratorWorkspace`, `AgentGraph`, `Timeline`, `ConsoleView`, `PreviewSandbox`), updates `ModelSelector` and `ChatInput`, and adds chat routing to the orchestrator endpoint.
- **phase-2 (Python Backend)**: Implement the agent orchestration engine (`orchestrator.py`), specialist ReAct loops (`planner.py`, `designer.py`, `coder.py`), and a FastAPI SSE streaming server.
- **Dependencies**: LangChain, OpenAI SDK, FastAPI, Server-Sent Events (SSE) support in Next.js/Python.

## ADDED Requirements

### Requirement: Interactive multi-agent orchestration loop
The Next.js application and backend FastAPI server SHALL support an interactive multi-agent orchestration loop that delegates complex tasks by calling a Planner agent to generate sequential or parallel execution phases, then executing them using Coder or Designer sub-agents.

#### Scenario: Running orchestrator workflow
- **WHEN** the user selects Orchestration mode and inputs a development prompt
- **THEN** the system generates an execution plan, lists the parallel and sequential phases, and executes tasks using Coder or Designer sub-agents.

### Requirement: Orchestration progress and coordination UI
The Next.js application SHALL provide an Orchestrator Workspace UI that visualizes the progress and coordination of the multi-agent system, containing an Agent Graph, an Interactive Timeline, a Console View, and a Preview Sandbox.

#### Scenario: Visualizing execution progress
- **WHEN** the orchestrator loop runs
- **THEN** the Agent Graph shows active sub-agents and communication flows, the timeline checks off completed tasks, the console streams live thought logs, and the preview sandbox displays the final synthesized page.

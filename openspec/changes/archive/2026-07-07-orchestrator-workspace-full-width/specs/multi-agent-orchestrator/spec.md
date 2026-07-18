## MODIFIED Requirements

### Requirement: Orchestration progress and coordination UI
The Next.js application SHALL provide an Orchestrator Workspace UI that visualizes the progress and coordination of the multi-agent system, contains an Agent Graph, an Interactive Timeline, a Console View, and a Preview Sandbox, and uses the full available width of the main content area on desktop.

#### Scenario: Visualizing execution progress
- **WHEN** the orchestrator loop runs
- **THEN** the Agent Graph shows active sub-agents and communication flows, the timeline checks off completed tasks, the console streams live thought logs, and the preview sandbox displays the final synthesized page.

#### Scenario: Filling the available workspace width
- **WHEN** the Orchestrator Workspace is rendered in the main chat area on a wide desktop viewport
- **THEN** the workspace stretches to the full available horizontal space and the timeline, console, and preview panels expand with the container instead of remaining capped by a centered fixed-width column.

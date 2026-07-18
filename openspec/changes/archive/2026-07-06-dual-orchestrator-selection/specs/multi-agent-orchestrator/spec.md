## ADDED Requirements

### Requirement: Model selector dropdown splitting
The Next.js client model selector SHALL display two separate options: "Multi-Agent Orchestrator (Programmatic)" and "Multi-Agent Orchestrator (Agentic / LLM)".

#### Scenario: Displaying options in the menu
- **WHEN** the user clicks the model selection dropdown in the sidebar
- **THEN** both the Programmatic and Agentic Multi-Agent Orchestrator options are visible and selectable.

### Requirement: Execution pathway toggling
The backend API server SHALL execute either the original linear sequential agent flow or the supervisor LLM routing flow depending on the requested `orchestrator_type` parameter.

#### Scenario: Programmatic pathway routing
- **WHEN** the API receives a request with `orchestrator_type` set to "programmatic"
- **THEN** the backend bypasses the supervisor analysis phase and executes Planner, Designer, and Coder in sequential order.

#### Scenario: Agentic pathway routing
- **WHEN** the API receives a request with `orchestrator_type` set to "agentic"
- **THEN** the backend executes the Supervisor Agent to dynamically analyze, schedule, and compile tasks.

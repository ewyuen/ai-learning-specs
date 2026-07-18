## ADDED Requirements

### Requirement: Supervisor routing logic
The system SHALL invoke the Orchestrator LLM with instructions from `.agents/skills/orchestrator/SKILL.md` to analyze the user prompt and dynamically schedule the required agent phases.

#### Scenario: Routing with agent bypass
- **WHEN** the user prompt asks to only modify styles and color coordinates
- **THEN** the supervisor bypasses the Planner and Coder phases and routes only to the Designer.

### Requirement: Parallel specialist invocation
The system SHALL execute multiple specialist agent instances concurrently when their assigned tasks target distinct, non-overlapping files.

#### Scenario: Executing parallel tasks
- **WHEN** the plan contains two tasks targeting separate files (e.g. a Header and a Sidebar component)
- **THEN** the orchestrator spawns and executes two Coder agent threads simultaneously.

### Requirement: Compilation-driven self-healing
The system SHALL test compile the synthesized code and automatically invoke the Coder to self-heal when compilation fails.

#### Scenario: Recovering from compiler failure
- **WHEN** the synthesized React component fails the Babel compiling gate
- **THEN** the orchestrator extracts the compiler error stack trace and automatically re-triggers the Coder agent to debug and repair the code.

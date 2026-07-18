## ADDED Requirements

### Requirement: Dynamic agent skill loader
The FastAPI server agent wrappers SHALL dynamically load system instructions and constraints from `.agents/skills/<agent-name>/SKILL.md` at runtime.

#### Scenario: Loading a skill configuration
- **WHEN** the Planner agent is initialized and runs a planning task
- **THEN** the backend reads `.agents/skills/planner/SKILL.md` and appends its behavioral constraints to the system prompt.

### Requirement: YAML frontmatter parsing
The FastAPI server agent wrappers SHALL parse and remove YAML metadata blocks from loaded skill configurations to cleanse system prompts before sending them to the LLM.

#### Scenario: Extracting markdown instructions
- **WHEN** the backend loads a `SKILL.md` file containing a YAML frontmatter header
- **THEN** the parser extracts only the raw markdown body and strips the metadata headers before querying the LLM.

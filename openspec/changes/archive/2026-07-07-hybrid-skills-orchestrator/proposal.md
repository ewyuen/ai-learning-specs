## Why

Currently, the system instructions and guidelines for our specialist agents (Planner, Designer, Coder) are hardcoded as text strings in the Python codebase. This makes modifications rigid and decoupled from the declarative agent skill registries. We will implement a Hybrid Declarative-backed Agent Architecture where the Python agent classes dynamically load, parse, and inject local Capestone-style `.agents/skills/` markdown files as system prompts at runtime.

## What Changes

- **Skill Parsing Engine**: Implement a Python utility to parse YAML frontmatter and extract system instructions from local `SKILL.md` files.
- **Dynamic Prompt Loading**: Update the agents ([planner.py](file:///C:/Users/ewyue/source/ai-learner/phase-2/agents/planner.py), [designer.py](file:///C:/Users/ewyue/source/ai-learner/phase-2/agents/designer.py), [coder.py](file:///C:/Users/ewyue/source/ai-learner/phase-2/agents/coder.py)) to load the local skill rules at runtime and prefix them to their LLM system prompts.
- **Unified Skill Registries**: Copy and locate Capestone-style agent skill directories (`planner`, `designer`, `coder`) inside the repository's `.agents/skills/` directory.

## Capabilities

### New Capabilities
<!-- None -->

### Modified Capabilities
- `multi-agent-orchestrator`: Add requirements to dynamically load system instructions from declarative `.agents/skills/` markdown files and inject them into specialist agent prompts at runtime.

## Impact

- **phase-2 (Python Backend)**:
  - Create `phase-2/agents/utils/skill_parser.py` to handle frontmatter and body parsing.
  - Update `phase-2/agents/planner.py`, `phase-2/agents/designer.py`, and `phase-2/agents/coder.py` to call the parser.
  - Add dependency `python-frontmatter` to `phase-1/pyproject.toml` (since phase-2 shares its environment).
- **.agents/skills/**:
  - Copy Capestone skills into `.agents/skills/` so they are stored in the repo.

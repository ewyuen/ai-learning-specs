## 1. Skill Parser & Directory Setup

- [x] 1.1 Create `phase-2/agents/utils/skill_parser.py` implementing the regex-based YAML frontmatter parser and file loader.
- [x] 1.2 Copy Capestone agent skill markdown directories (`planner`, `designer`, `coder`) from Capestone into the active workspace directory at `.agents/skills/`.

## 2. Agent Prompt Integration

- [x] 2.1 Refactor `phase-2/agents/planner.py` to dynamically load `SKILL.md` for `planner` and prepend it to the LLM system prompt.
- [x] 2.2 Refactor `phase-2/agents/designer.py` to dynamically load `SKILL.md` for `designer` and prepend it to the LLM system prompt.
- [x] 2.3 Refactor `phase-2/agents/coder.py` to dynamically load `SKILL.md` for `coder` and prepend it to the LLM system prompt.

## 3. Verification & Tests

- [x] 3.1 Write and run unit tests verifying the skill parsing utility against mock markdown files.
- [x] 3.2 Verify the end-to-end multi-agent orchestration loop with loaded skill files using the test suite.

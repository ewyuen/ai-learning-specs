## Context

The agent execution loops in the `phase-2` FastAPI server use static, hardcoded system prompts. To support the declarative capabilities of Capestone-style agent skills, the backend will dynamically load and parse instructions from the local `.agents/skills/` markdown files at runtime.

## Goals / Non-Goals

**Goals:**
- Implement a Python utility to parse and strip YAML frontmatter headers from markdown files.
- Refactor the Python agent classes (`PlannerAgent`, `DesignerAgent`, `CoderAgent`) to load these skill rules on demand.
- Build a graceful fallback system that reverts to the existing static prompts if any skill files are missing.
- Relocate Capestone skill directories into the repository `.agents/skills/`.

**Non-Goals:**
- Writing changes back to the skill files via the backend API.
- Creating file system watchers (we will read directly from the disk on each execution for instant reloading).

---

## Decisions

### 1. Regex-Based YAML Parser
Instead of adding third-party dependencies (like `python-frontmatter` or `PyYAML`), we will write a lightweight regex parser utility in `phase-2/agents/utils/skill_parser.py`:

```python
import re
import os

def load_skill_instructions(agent_name: str, fallback_prompt: str) -> str:
    path = os.path.join(".agents", "skills", agent_name, "SKILL.md")
    if not os.path.exists(path):
        return fallback_prompt
        
    try:
        with open(path, "r", encoding="utf-8") as f:
            content = f.read()
        
        # Match YAML frontmatter bounded by --- and ---
        match = re.match(r"^---\s*\n(.*?)\n---\s*\n(.*)$", content, re.DOTALL)
        if match:
            return match.group(2).strip()
        return content.strip()
    except Exception:
        return fallback_prompt
```

*Rationale*: Using a standard built-in library parser ensures that the environment is easily portable, requires no dependency synchronization, and is highly robust.

### 2. Prompt Prefixing
The parsed markdown instruction text will be prefixed to the existing system prompts, serving as foundational guidelines that govern the model's specialized style, structure, and constraints.

---

## Risks / Trade-offs

- **[Risk]** Missing Skill Files.
  - *Mitigation*: The `load_skill_instructions` function returns the hardcoded prompt as a fallback if the file is absent.

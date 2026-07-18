## Why

The previous vanilla CSS change focused on generated components but did not address the skill instructions used by the agentic orchestrator (Coder, Designer, and Planner agents). These skills can still suggest or encourage Tailwind CSS, Styled Components, or other CSS frameworks in their prompts and system instructions, even though the generated output should use vanilla CSS only. Updating the skills to explicitly require vanilla CSS ensures consistency throughout the entire generation pipeline and prevents the agents from recommending non-vanilla approaches.

## What Changes

- Update the Coder skill instructions to explicitly prohibit Tailwind, CSS-in-JS, and other CSS frameworks, requiring vanilla CSS only.
- Update the Designer skill instructions to define theme and styling tokens using vanilla CSS custom properties and HSL colors exclusively.
- Update the Planner skill instructions to include vanilla CSS styling tasks without referencing utility-class frameworks.
- Reinforce vanilla CSS constraints in the agent system prompts in `phase-2/agents/*.py` to ensure consistent LLM-guided output.

## Capabilities

### New Capabilities

- `vanilla-css-skill-enforcement`: Establish consistent vanilla CSS-only requirements across all agentic orchestrator skill instructions so agents do not suggest Tailwind, Bootstrap, CSS-in-JS, or other styling frameworks.

### Modified Capabilities

- `multi-agent-orchestrator`: Update the Planner, Designer, and Coder skill requirements to enforce vanilla CSS as the sole styling approach.

## Impact

- `phase-2/agents/coder.py`, `phase-2/agents/designer.py`, `phase-2/agents/planner.py`: System prompts and skill loader references.
- `.agents/skills/coder/SKILL.md`, `.agents/skills/designer/SKILL.md`, `.agents/skills/planner/SKILL.md`: Skill instruction documents.
- Generated components will consistently use vanilla CSS without any utility-class or CSS-in-JS dependencies.
- Consistency between the component generation pipeline (phase-1) and the multi-agent orchestrator (phase-2).

## Context

The agentic orchestrator in `phase-2/` uses three specialist agents (Planner, Designer, Coder) to generate React components with styling. Currently, the agents' system prompts in `phase-2/agents/*.py` include hardcoded text requiring vanilla CSS, but the centralized skill instructions in `.agents/skills/*/SKILL.md` do not reinforce this constraint. The skill loader (`load_skill_instructions()`) in `phase-2/agents/utils/skill_parser.py` augments the hardcoded prompts with skill-specific instructions; these should explicitly prohibit non-vanilla CSS approaches.

Additionally, the frontend (`generic-ai-client`) uses Tailwind CSS for the UI, but the generated component output must remain independent and use only vanilla CSS for portability and reliability in the Preview Sandbox.

## Goals / Non-Goals

**Goals:**
- Ensure the Designer agent only suggests HSL color variables and vanilla CSS custom properties, never Tailwind utility classes or CSS frameworks.
- Ensure the Coder agent only generates vanilla CSS files (`.css`) and never outputs Tailwind, CSS-in-JS (styled-components, emotion), or utility class frameworks.
- Ensure the Planner agent includes tasks that reflect vanilla CSS workflows without mentioning Tailwind or other frameworks.
- Make vanilla CSS the single source of truth in skill instructions so generated output is consistent and portable.

**Non-Goals:**
- Refactoring the `generic-ai-client` frontend itself (remains on Tailwind).
- Modifying the Preview Sandbox iframe rendering logic (rendering approach stays the same).
- Changing the Phase 1 backend or RAG implementation.

## Decisions

**Decision 1: Skill Instruction Updates vs. Prompt Hardcoding**
- **Choice**: Update both the centralized `.agents/skills/*/SKILL.md` files AND the hardcoded prompts in `phase-2/agents/*.py`.
- **Rationale**: The skill loader merges skill instructions with hardcoded prompts. Both layers must reinforce vanilla CSS to prevent any ambiguity. Skill files act as the canonical source of truth; hardcoded prompts remain the fallback.
- **Alternative Rejected**: Only updating SKILL.md files would leave hardcoded prompts inconsistent. Only updating hardcoded prompts would be fragile if skills are reused in other contexts.

**Decision 2: Explicit CSS Framework Prohibitions**
- **Choice**: List prohibited frameworks explicitly (Tailwind, Bootstrap, Styled Components, Emotion, CSS-in-JS, PostCSS utilities) in each skill file.
- **Rationale**: Explicit prohibition prevents LLMs from suggesting "equivalent" alternatives. Listing frameworks makes the constraint clear and testable.
- **Alternative Rejected**: A vague instruction like "use plain CSS" could be interpreted as allowing CSS-in-JS or utility libraries.

**Decision 3: Design Token Format**
- **Choice**: Designer skill will specify HSL colors and CSS custom properties (`--color-primary: hsl(...)`) as the standard token format.
- **Rationale**: HSL is explicit, language-agnostic, and compatible with vanilla CSS. Custom properties are native to CSS and require no build tooling.
- **Alternative Rejected**: SCSS or PostCSS variables would add build complexity and imply a preprocessing step.

## Risks / Trade-offs

**[Risk]** LLM agents may still occasionally suggest Tailwind or CSS-in-JS despite explicit skill instructions.
- **Mitigation**: Add eval tests to detect prohibited frameworks in generated code. Include examples of correct vanilla CSS in the skill prompts.

**[Risk]** The Designer agent may generate overly granular or verbose CSS custom properties without clear naming conventions.
- **Mitigation**: Provide a naming guide in the Designer skill (e.g., `--color-primary`, `--spacing-unit`, `--font-size-body`) and example color palettes.

**[Risk]** Updating skills requires coordination; if not all three agent skills are updated, consistency breaks.
- **Mitigation**: Update all three skills atomically in a single change. Document the full set of files that must be changed.

## Migration Plan

1. **Update Skill Files**: Modify `.agents/skills/coder/SKILL.md`, `.agents/skills/designer/SKILL.md`, and `.agents/skills/planner/SKILL.md` to include explicit vanilla CSS requirements.
2. **Update Agent Prompts**: Ensure hardcoded system prompts in `phase-2/agents/coder.py`, `phase-2/agents/designer.py`, and `phase-2/agents/planner.py` align with the updated skill instructions.
3. **Verify with Examples**: Test the agents with a sample prompt to ensure vanilla CSS output and no suggestions of prohibited frameworks.
4. **Update Specs**: Modify `openspec/specs/multi-agent-orchestrator/spec.md` to document the vanilla CSS requirement as a binding constraint on generated components.

Rollback: Revert the skill files and hardcoded prompts to their previous versions. No runtime or data changes required.

## Open Questions

- Should the Designer skill define a fixed set of semantic color names (e.g., `primary`, `secondary`, `accent`) or allow agents flexibility? → **Decision**: Provide a suggested naming scheme but allow flexibility based on design intent.
- Should the Coder skill validate that generated CSS does not import external stylesheets (e.g., Google Fonts)? → **Decision**: Allow external font imports but prohibit utility-class frameworks and CSS-in-JS libraries.

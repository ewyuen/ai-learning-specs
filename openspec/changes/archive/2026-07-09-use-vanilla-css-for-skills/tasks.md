## 1. Update Skill Instruction Files

- [x] 1.1 Update `.agents/skills/coder/SKILL.md` to add vanilla CSS requirements and CSS framework prohibitions
- [x] 1.2 Update `.agents/skills/designer/SKILL.md` to add vanilla CSS custom property and HSL color requirements
- [x] 1.3 Update `.agents/skills/planner/SKILL.md` to add vanilla CSS task naming and Tailwind prohibition requirements

## 2. Update Agent System Prompts

- [x] 2.1 Update `phase-2/agents/coder.py` hardcoded prompt to align with vanilla CSS skill instructions
- [x] 2.2 Update `phase-2/agents/designer.py` hardcoded prompt to align with vanilla CSS skill instructions
- [x] 2.3 Update `phase-2/agents/planner.py` hardcoded prompt to align with vanilla CSS skill instructions

## 3. Update Core Specifications

- [x] 3.1 Update `openspec/specs/multi-agent-orchestrator/spec.md` with new vanilla CSS enforcement requirements
- [x] 3.2 Sync the delta spec changes from `openspec/changes/use-vanilla-css-for-skills/specs/multi-agent-orchestrator/spec.md` into the main spec

## 4. Verify Implementation

- [x] 4.1 Run test: Generate a simple component and verify generated CSS contains no Tailwind classes or CSS frameworks
- [x] 4.2 Run test: Verify Designer agent output uses only HSL colors and CSS custom properties
- [x] 4.3 Run test: Verify Planner agent task descriptions reference "vanilla CSS" explicitly
- [x] 4.4 [Human Verification] Test multi-agent orchestrator workflow end-to-end with a sample prompt, inspect generated files for vanilla CSS compliance

## 5. Documentation Updates

- [x] 5.1 Update `README.md` to document that generated components use vanilla CSS exclusively
- [x] 5.2 Update `phase-2/README.md` (if exists) with vanilla CSS requirements and examples

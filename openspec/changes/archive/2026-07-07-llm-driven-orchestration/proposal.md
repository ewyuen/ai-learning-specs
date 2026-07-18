## Why

Currently, the orchestration sequence in Phase 2 is procedurally hardcoded to always run the Planner, Designer, and Coder sequentially. We will implement an LLM-driven Supervisor Orchestration model that dynamically determines which specialist agents are required, schedules independent tasks in parallel, and performs self-healing checks on generated code.

## What Changes

- **LLM Supervisor Loop**: Refactor the Python orchestrator ([orchestrator.py](file:///C:/Users/ewyue/source/ai-learner/phase-2/orchestrator.py)) to query the LLM at startup using instructions from `orchestrator/SKILL.md` to analyze requirements.
- **Dynamic Pipeline Bypassing**: Empower the supervisor to skip unnecessary agent phases (e.g., executing only the Designer for color modifications, or only the Coder for logic updates).
- **Parallel Sub-agent Execution**: Schedule sub-agent runs concurrently when they edit non-overlapping files.
- **Self-Healing Code compiler**: Run compilation checks on synthesized components and automatically feed stack traces back to the Coder for auto-debugging.

## Capabilities

### New Capabilities
<!-- None -->

### Modified Capabilities
- `multi-agent-orchestrator`: Add requirements for dynamic agent routing, parallel task scheduling, execution bypassing, and compilation feedback loops.

## Impact

- **phase-2 (Python Backend)**:
  - Refactor `phase-2/orchestrator.py` to run an LLM completion using the `orchestrator` skill.
  - Add task concurrency using Python's `asyncio` or `concurrent.futures`.
  - Integrate a sandboxed compiler hook in `orchestrator.py` to verify code syntaxes.
- **.agents/skills/**:
  - Copy and configure the Capestone `orchestrator` skill markdown inside `.agents/skills/orchestrator/SKILL.md`.

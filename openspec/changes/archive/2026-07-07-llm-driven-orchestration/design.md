## Context

We are shifting the Python backend orchestrator from a rigid procedural sequence to an LLM-driven Supervisor pattern. This design introduces dynamic task scheduling, concurrency planning, and compiler-driven self-healing loops.

## Goals / Non-Goals

**Goals:**
- Query the LLM with the `orchestrator` skill to get an execution plan containing active phases and target file paths.
- Schedule specialist agents concurrently using `asyncio` when files do not overlap.
- Implement a compilation gate that uses Node/Babel to test-build the generated components.
- Auto-feed compilation stack traces back to the Coder agent to perform code self-healing.

**Non-Goals:**
- Building a full dependency graph resolver (we will use simple file-path string checks for overlaps).
- Modifying the frontend workspace layout dynamically.

---

## Decisions

### 1. JSON Supervisor Routing
Before triggering agents, the orchestrator will load the `orchestrator` skill and query the LLM to obtain the active pipeline routing. It will expect the following structure:
```json
{
  "active_agents": ["planner", "designer", "coder"],
  "concurrency_groups": [
    ["planner"],
    ["designer"],
    ["coder"]
  ]
}
```
*Rationale*: This structure allows the Supervisor to dynamically toggle off agents (e.g. bypassing the Planner and Coder) by omitting them from `active_agents`.

### 2. Concurrency Scheduling via `asyncio`
When multiple specialists are assigned to independent components in the same execution group, the orchestrator will spin them up concurrently using `asyncio.gather()` to minimize token-to-token latency.

### 3. Node/Babel Compile Checker Gate
The orchestrator will run a fast shell command to test-compile the generated React code:
```bash
node -e "const babel = require('@babel/standalone'); babel.transform(code, { presets: ['react'] });"
```
*Rationale*: Since the frontend already uses `@babel/standalone` to render components inside the preview frame, running this check on the backend catches ES6/React syntax and import errors prior to UI delivery.

---

## Risks / Trade-offs

- **[Risk]** Dynamic bypass makes the SSE stream non-deterministic (frontend needs to handle missing steps).
  - *Mitigation*: The frontend SSE consumer will immediately transition completed states for skipped phases.
- **[Risk]** Self-healing loop could infinite-loop if the Coder cannot resolve the error.
  - *Mitigation*: Cap the self-healing attempts at a maximum of 2 retries, returning the final compilation error if the threshold is exceeded.

## 1. Setup and Skill Ingestion

- [x] 1.1 Copy Capestone's `orchestrator` skill markdown folder into the active workspace at `.agents/skills/orchestrator/`.
- [x] 1.2 Update the python skill parser utility to support loading the orchestrator skill correctly.

## 2. LLM Supervisor & Dynamic Routing

- [x] 2.1 Refactor `phase-2/orchestrator.py` to run an initial supervisor LLM call loading `orchestrator/SKILL.md` to output the pipeline execution plan.
- [x] 2.2 Implement dynamic bypassing inside the orchestrator loop, allowing skipping the Planner, Designer, or Coder based on the supervisor's routing plan.

## 3. Parallel Scheduling & Concurrency

- [x] 3.1 Refactor the orchestrator loop to execute specialist agents concurrently using `asyncio` when scheduled tasks target non-overlapping files.

## 4. Self-Healing Code Compiler

- [x] 4.1 Implement the backend Babel check logic using a Node.js process call to validate generated JSX code.
- [x] 4.2 Build the auto-debugging loop in the orchestrator to feed compilation errors back to the Coder agent for a maximum of two healing retries.

## 5. Verification & Tests

- [x] 5.1 Write and run unit tests for supervisor routing decisions and compile checkers.
- [x] 5.2 Verify the end-to-end self-healing and parallel scheduling behaviors in the browser.

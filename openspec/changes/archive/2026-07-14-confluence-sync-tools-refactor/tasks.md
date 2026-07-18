## 1. Refactor Tools Implementation

- [x] 1.1 Define a thread-safe and async-safe `contextvars.ContextVar` for storing Confluence credentials in `phase-3/app.py`.
- [x] 1.2 Implement the `sync_confluence_tool_fn` helper and wrap it as a LlamaIndex `FunctionTool` named `sync_confluence`.
- [x] 1.3 Implement the `sync_local_docs_tool_fn` helper and wrap it as a LlamaIndex `FunctionTool` named `sync_local_docs`.

## 2. ReAct Agent and Endpoint Integration

- [x] 2.1 Update the chat engine initialization logic in `phase-3/app.py` to instantiate the chat engine with `chat_mode="react"` and pass the two new tools.
- [x] 2.2 Remove the hardcoded `/sync` and `sync` prefix command interception block from the `POST /query` endpoint.
- [x] 2.3 Set the request-scoped Confluence credentials in the ContextVar at the beginning of the `POST /query` handler, ensuring it is reset in a `finally` block.
- [x] 2.4 Add `pytest-bdd` dependency to `pyproject.toml` using `uv` package manager.

## 3. BDD Test Suite Setup

- [x] 3.1 Create Gherkin feature file at `phase-3/tests/features/sync.feature` detailing sync scenarios.
- [x] 3.2 Implement BDD step definitions in `phase-3/tests/step_defs/test_sync.py` using `pytest-bdd` decorators.
- [x] 3.3 Configure any shared fixtures or mock data setups in `phase-3/tests/step_defs/conftest.py`.

## 4. Verification

- [x] 4.1 Run the BDD test suite using `uv run pytest phase-3/tests/` and verify all tests pass successfully.
- [x] 4.2 Start the FastAPI server locally and verify basic health check readiness.
- [x] 4.3 [Human Verification] Verify Confluence sync tool executes correctly with valid API credentials.

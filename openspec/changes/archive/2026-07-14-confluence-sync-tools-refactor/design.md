## Context

The current Phase 3 application exposes a FastAPI endpoint `POST /query` which uses LlamaIndex's `condense_plus_context` chat engine. Before running the query through the engine, it performs manual prefix-matching for `/sync` or `sync` to run synchronization tasks. This is fragile and limits the capability of the agent to decide when or how to sync documents based on user intent.

## Goals / Non-Goals

**Goals:**
- Decouple the query endpoint from the command parsing logic by implementing a ReAct agent loop.
- Convert `sync_confluence` and `sync_local_docs` into in-process LlamaIndex tools.
- Propagate Confluence credentials from FastAPI request context to the tools in a thread-safe/async-safe manner using `contextvars`.
- Retain the exact same sync logic under the hood without breaking incremental sync or purge reconciliation.

**Non-Goals:**
- Migrating to a standalone MCP server (we have chosen Option A: In-process tools).
- Changing LlamaCloudIndex indexing settings or document processors.

## Decisions

### 1. Agent Architecture
- **Choice**: Upgrade chat engine mode to `react` and declare two explicit tools: `sync_confluence` and `sync_local_docs`.
- **Rationale**: A ReAct agent can evaluate user intent, decide which tool is required to sync documents, pass structured arguments, and process the results.
- **Alternative considered**: `openai` chat mode. However, `react` mode is more portable, works well with the default `gpt-4o-mini` model, and matches the ReAct agent design patterns from Phase 1.

### 2. Request-level Credentials Management
- **Choice**: Use Python's standard `contextvars` library to store request-scoped credentials (`CONFLUENCE_BASE_URL`, `CONFLUENCE_USERNAME`, `CONFLUENCE_API_TOKEN`) at the start of `/query` processing.
- **Rationale**: When using `contextvars`, credentials do not need to be passed as LLM arguments, preventing API key exposure in agent prompt contexts, while maintaining full thread-safety and async safety in FastAPI.
- **Alternative considered**: Exposing credentials as arguments of the `sync_confluence` tool. This is rejected because it forces the agent to extract and output tokens/passwords, which is insecure and prompt-heavy.

### 3. Core Tools Implementation
- **Tool 1: `sync_confluence`**: Runs the confluence reader and upserts pages recursively or space-wide.
- **Tool 2: `sync_local_docs`**: Syncs PDF files from the local directory structure.

### 4. BDD Testing with `pytest-bdd`
- **Choice**: Set up BDD testing under `phase-3/tests/` using the `pytest-bdd` package.
- **Rationale**: Writing scenarios in Gherkin files (.feature) allows direct mapping from OpenSpec requirements to Python assertions, leveraging the existing `pytest` runner and fixtures.
- **Structure**:
  - `phase-3/tests/features/sync.feature`: Gherkin scenarios for Confluence and local document synchronization.
  - `phase-3/tests/step_defs/test_sync.py`: Python step definitions mapping Given/When/Then steps to test code.

## Risks / Trade-offs

- **[Risk]** Agent fails to choose the correct tool or gets stuck in a loop.
  - *Mitigation*: Provide clear, descriptive system instructions and explicit docstrings in the tool definitions to guide tool selection.
- **[Risk]** Request-scoped contextvars leak or are shared across threads.
  - *Mitigation*: Ensure `contextvars` are correctly set and reset using a `try...finally` block within the request handler.
- **[Risk]** BDD tests increase execution time.
  - *Mitigation*: Use mock responses or TestClient to simulate network requests where possible during automatic BDD runs, or run on demand.

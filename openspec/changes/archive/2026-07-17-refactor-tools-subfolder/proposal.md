## Why

Currently, all the LlamaIndex tools and their helper functions are defined directly within `phase-3/app.py`. This bloats the main application entry point and mixes routing, server initialization, lifespan hooks, and individual tool logic in a single file. Moving the tools into a dedicated `tools/` subfolder will improve code modularity, testability, and maintainability.

## What Changes

- Create a new directory `phase-3/tools/` to hold all agent tool logic.
- Extract request-level context variables (`confluence_credentials_context`, `retrieved_sources_context`) to `phase-3/tools/context.py`.
- Extract tool functions and FunctionTool definitions to specialized modules under `phase-3/tools/` (e.g. `confluence.py`, `local_docs.py`, `knowledge_base.py`, `datetime.py`).
- Consolidate and re-export the tools via `phase-3/tools/__init__.py`.
- Update `phase-3/app.py` to import the tools and context variables from the new `tools` package.
- Update tests under `phase-3/tests/` to import tool functions directly from `tools` rather than `app`.

## Capabilities

### New Capabilities

- `refactor-tools`: Organize agent tools into a modular subfolder to improve code maintainability and test isolation.

### Modified Capabilities

*(None. The functional requirements of existing capabilities remain unchanged.)*

## Impact

- **Affected Code**: `phase-3/app.py`, `phase-3/tests/step_defs/conftest.py`, and `phase-3/tests/step_defs/test_recent_changes.py`.
- **API Impact**: No public HTTP API changes.
- **Dependencies**: No new external dependencies. Internal imports within `phase-3` are refactored.

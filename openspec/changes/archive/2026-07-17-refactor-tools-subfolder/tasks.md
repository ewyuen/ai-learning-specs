## 1. Move Context and Tools into the tools Package

- [x] 1.1 Create the directory structure `phase-3/tools/` and `__init__.py`.
- [x] 1.2 Implement `phase-3/tools/context.py` containing `confluence_credentials_context` and `retrieved_sources_context`.
- [x] 1.3 Implement `phase-3/tools/confluence.py` containing confluence-related tools (`sync_confluence_tool_fn`, `sync_confluence_tool`, `get_recent_confluence_changes_tool_fn`, `get_recent_confluence_changes_tool`, and helper `parse_confluence_url`).
- [x] 1.4 Implement `phase-3/tools/local_docs.py` containing `sync_local_docs_tool_fn` and `sync_local_docs_tool`.
- [x] 1.5 Implement `phase-3/tools/knowledge_base.py` containing `query_knowledge_base_tool_fn` and `query_knowledge_base_tool`.
- [x] 1.6 Implement `phase-3/tools/datetime.py` containing `get_current_datetime_tool_fn` and `get_current_datetime_tool`.
- [x] 1.7 Implement `phase-3/tools/__init__.py` to import and export all tools and context variables.

## 2. Refactor app.py and Tests

- [x] 2.1 Update `phase-3/app.py` to remove the old inline tool definitions and instead import them from the `tools` package.
- [x] 2.2 Update `phase-3/tests/step_defs/conftest.py` to import tool functions from `tools` package instead of `app`.
- [x] 2.3 Update `phase-3/tests/step_defs/test_recent_changes.py` to import tool functions from `tools` package instead of `app`.

## 3. Verify Implementation

- [x] 3.1 Run the existing BDD test suite with `uv run --project phase-1/ pytest phase-3/tests` and ensure all tests pass.
- [x] 3.2 [Human Verification] Manually run the FastAPI server and perform a sample query to verify end-to-end functionality.

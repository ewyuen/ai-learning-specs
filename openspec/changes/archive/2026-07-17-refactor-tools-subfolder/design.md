## Context

The FastAPI application in `phase-3/app.py` currently mixes LlamaIndex tool definitions, helper functions, context variables, and routing/lifecycle logic. Moving these tools into a dedicated `tools/` subfolder will improve codebase modularity, readability, and testing.

## Goals / Non-Goals

**Goals:**
- Separate agent tool logic from server configuration and HTTP endpoints.
- Establish a clean, modular structure for current and future tools under `phase-3/tools/`.
- Maintain correct thread-safe/async-safe context for request-level Confluence credentials and retrieved source nodes.
- Maintain full test coverage and ensure all existing BDD scenarios continue to pass.

**Non-Goals:**
- Changing any functional requirements or adding new capabilities.
- Modifying how documents are ingested or how the agent logic handles queries.

## Decisions

### 1. Structure the `tools/` Package
We will structure the new subfolder as a Python package:
- `tools/context.py`: Defines context variables to be imported by both the tools and the main application.
- `tools/confluence.py`: Confluence sync and audit tools, including the URL parsing helper.
- `tools/local_docs.py`: Local document syncing tools.
- `tools/knowledge_base.py`: RAG query tools.
- `tools/datetime.py`: Date and time retrieval tools.
- `tools/__init__.py`: Consolidates and re-exports all tools.

*Alternative Considered*: Putting all tools into a single `tools.py` file.
*Reason for Rejection*: Separating tools by domain (Confluence vs. local filesystem vs. pure helper) makes it easier to navigate, scales better as more tools are added, and avoids a single massive file.

### 2. Resolve Circular Imports via Lazy Imports
Since tools need access to the global `state` dict in `app.py` (which houses the LlamaCloud index), and `app.py` needs to import the tools, a top-level import of `state` inside `tools/` would create a circular dependency.
We resolve this by importing `state` dynamically inside each tool function at call-time:
```python
def sync_confluence_tool_fn(...):
    from app import state
    # use state...
```
*Alternative Considered*: Moving `state` to a third-party module (e.g. `state.py`).
*Reason for Rejection*: `state` is tightly coupled to the FastAPI lifespan events and server lifecycle. A lazy import is standard Python practice for resolving circular dependency in callback/tool registries and requires minimal architectural disruption.

### 3. Update BDD Test Imports
The BDD test step definitions in `phase-3/tests/step_defs/conftest.py` and `phase-3/tests/step_defs/test_recent_changes.py` mock or call the tool functions directly. We will update these test files to import directly from `tools` rather than `app`.

## Risks / Trade-offs

- **[Risk]** Circular dependencies during server startup.
  - *Mitigation*: Ensure all tools only import `state` inside the execution scope of their functions, not at the module level.
- **[Risk]** Broken test harness.
  - *Mitigation*: Explicitly update both test files to load the tool functions from the new package, and verify by running the BDD test suite with `uv run --project phase-1/ pytest phase-3/tests`.

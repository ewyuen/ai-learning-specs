## Why

The current implementation of document synchronization is triggered via fragile, hardcoded string parsing that intercepts `/sync` commands in the API endpoint. Refactoring this into separate, structured agent tools will allow the LLM agent to naturally understand, schedule, or invoke document synchronization for both local PDFs and Confluence workspaces using natural language queries.

## What Changes

- **BREAKING**: Removed the hardcoded string-matching command interception (`/sync` / `sync` prefix commands) from the `/query` API endpoint.
- **NEW**: Upgraded the FastAPI chat engine from a simple `condense_plus_context` structure to an agentic ReAct loop.
- **NEW**: Created `sync_confluence` tool to incrementally sync pages from Confluence Cloud using thread-safe context variables for credentials.
- **NEW**: Created `sync_local_docs` tool to sync local PDFs from the configured directory.
- **NEW**: Introduced BDD testing using `pytest-bdd` to verify agent tool execution scenarios.

## Capabilities

### New Capabilities
<!-- None needed, we are refactoring existing sync triggering and RAG query flow -->

### Modified Capabilities
- `confluence-chat-sync`: Refactoring the hardcoded chat command parser into two distinct in-process agent tools (`sync_confluence` and `sync_local_docs`) integrated into a ReAct agent chat engine, verified using BDD tests.

## Impact

- `phase-3/app.py`: Major changes to replace the command parsing layer with a ReAct agent loop and declare the new tools.
- `phase-3/ingest_confluence.py`: Potentially minor adaptations to handle context-driven credentials or direct invocation.
- `phase-3/settings`: Environment variables or request payload inputs (`QueryRequest`) mapped through `contextvars` to isolate credentials from the LLM.
- `pyproject.toml`: Add `pytest-bdd` dependency to development/project configuration.
- `phase-3/tests/`: New directory containing `.feature` files and python step definitions for BDD testing.

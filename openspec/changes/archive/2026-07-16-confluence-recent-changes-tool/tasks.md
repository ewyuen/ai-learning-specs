## 1. Implement Confluence Change Fetcher and Diff Utilities

- [x] 1.1 Add helper function `get_recent_confluence_changes_data` in `phase-3/ingest_confluence.py` that queries Confluence via CQL for pages modified in the last N days.
- [x] 1.2 Fetch `version` payload for each modified page to extract update timestamp, editor displayName, editor email, and version number.
- [x] 1.3 Implement text diff extraction between version N and N-1 using `difflib.unified_diff` on cleaned HTML text contents, capped to 15 lines of changes per page.
- [x] 1.4 Implement inline index refresh in `get_recent_confluence_changes_data` using `index.refresh_ref_docs` to automatically sync recently modified pages.


## 2. Register Tool and Integrate with ReAct Agent

- [x] 2.1 Create the `get_recent_confluence_changes` tool function in `phase-3/app.py` wrapper, exposing it via `FunctionTool.from_defaults`.
- [x] 2.2 Register the new tool in the ReActAgent constructor within the `lifespan`/`query` routes.
- [x] 2.3 Update the agent's system prompt in `phase-3/app.py` to explain when and how to invoke the new tools for queries about recent document changes, modifications, or editors.
- [x] 2.4 Create the `get_current_datetime` tool function in `phase-3/app.py` wrapper that returns the current machine time in ISO format, and register it in the ReActAgent.


## 3. Implement BDD Integration Tests

- [x] 3.1 Create a Gherkin feature file `phase-3/tests/features/recent_changes.feature` containing scenarios verifying the agent uses the tool when asked about recent changes.
- [x] 3.2 Implement corresponding BDD step definitions in `phase-3/tests/step_defs/test_recent_changes.py` with mock Confluence API responses for page version comparison.
- [x] 3.3 Run pytest to verify all new BDD scenarios pass successfully.
- [x] 3.4 Add Gherkin scenario and step definitions to verify that the agent calls `get_current_datetime` when asked date-relative queries (e.g. "updated in the last 7 days").
- [x] 3.5 Add a Gherkin scenario and step definition to verify that unsynced pages are automatically synced to the index during recent changes tool execution.


## 4. Documentation and Verification

- [x] 4.1 Update `phase-3/README.md` to document the new `get_recent_confluence_changes` and `get_current_datetime` tools, the agent system prompt changes, and updated test verification commands.
- [x] 4.2 Run uvicorn server locally and manually verify agent outputs using curl queries about recent Confluence edits [Human Verification].




## Why

The current RAG system does not have visibility into the modification history of Confluence documents (who edited them and when), nor does it keep track of previous document content versions. Users cannot query the RAG to find out what Confluence documents were updated recently (e.g., in the last 7 days), who updated them, or what specific contents changed. Adding this capability allows real-time tracking of changes directly through the ReAct agent using a dynamic Confluence integration tool.

## What Changes

- Implement a new tool `get_recent_confluence_changes` that connects directly to the Confluence API at query time.
- Implement a new helper tool `get_current_datetime` that returns the current system date and time, allowing the agent to dynamically calculate date ranges (e.g. "last 7 days").
- The Confluence tool will perform a live query (using CQL) for pages modified in the last N days (defaulting to 7 days).
- For each modified page, the tool will retrieve its latest version metadata (update timestamp, author displayName, and author email), and fetch the differences/diff summary relative to the previous version.
- **Auto-Ingest Unsynced Documents:** The tool will automatically convert the recently modified pages to LlamaIndex `Document` structures and invoke `index.refresh_ref_docs` to ingest/upsert them to LlamaCloud Index in the background or inline if they are new or modified.
- Integrate both new tools into the FastAPI app's ReAct agent loop in `phase-3/app.py`.
- Update the agent's system prompt so it knows how and when to use these tools.
- Add BDD integration tests to verify that the agent correctly routes questions about recent updates and edits to the new tools.

## Capabilities

### New Capabilities
- `confluence-recent-changes-tool`: Expose dynamic query tools to the ReAct agent to fetch pages updated in the last N days along with who modified them and what changed, supported by a date/time helper tool.

### Modified Capabilities
<!-- None -->

## Impact

- **`phase-3/app.py`**: Instantiate, register, and expose `get_recent_confluence_changes` and `get_current_datetime` to the ReAct agent; update the agent's system prompt.
- **`phase-3/ingest_confluence.py`**: Add helper function to perform CQL query, fetch version metadata, and compute text differences between the latest version and the previous version.
- **`phase-3/tests/features/sync.feature` / New Feature file**: Define Gherkin scenarios for querying recent updates and time context.
- **`phase-3/tests/step_defs/`**: Implement step definitions for the new BDD scenarios.

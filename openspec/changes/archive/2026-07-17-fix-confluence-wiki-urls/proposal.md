## Why

When querying or syncing Confluence documents, the RAG backend generates page links that are returned to the user in the UI. Currently, the URL generation logic incorrectly strips the `/wiki` prefix from the Confluence base URL, resulting in broken links like `https://slm-mobile-team.atlassian.net/spaces/...` instead of the correct `https://slm-mobile-team.atlassian.net/wiki/spaces/...`. This change restores the `/wiki` path prefix to ensure all generated Confluence links are valid and clickable.

## What Changes

- Modify `get_recent_confluence_changes_data` in `phase-3/ingest_confluence.py` to construct page URLs without incorrectly stripping `/wiki` from the base URL.
- Implement robust prefix checking so `/wiki` is not duplicated if it is already present in the API's `webui` link.

## Capabilities

### New Capabilities
- None

### Modified Capabilities
- confluence-recent-changes-tool: Ensure the tool returns valid, working Confluence page URLs including the `/wiki` prefix.

## Impact

- **Affected code**: `phase-3/ingest_confluence.py` (`get_recent_confluence_changes_data` function)
- **APIs**: None (internal link generation fix)
- **Dependencies**: None
- **Systems**: Confluence integration links in the FastAPI backend response

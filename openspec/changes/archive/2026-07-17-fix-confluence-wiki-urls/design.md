## Context

When syncing or querying Confluence documents, the RAG backend generates and caches document URLs. In `phase-3/ingest_confluence.py`, the URL is calculated by taking `clean_url` (normalized base URL) and concatenating it with the page's `webui` link retrieved from Confluence API. 

However, the current code has a line that incorrectly strips `/wiki` from the base URL:
```python
full_page_url = clean_url.replace("/wiki", "") + webui_link
```
Since the `webui` link returned by Confluence Cloud API does not typically start with `/wiki`, this results in links that miss `/wiki`, making them invalid (e.g. returning 404 or redirecting incorrectly).

## Goals / Non-Goals

**Goals:**
- Correct the Confluence page URL construction logic so that `/wiki` is retained when appropriate.
- Ensure the URL generation is robust and handles cases where the Confluence API's `webui` link might or might not start with `/wiki` depending on the site configuration.

**Non-Goals:**
- Changing any other document ingestion or database schemas.
- Modifying how local files or local PDFs construct their links.

## Decisions

### Decision: Robust URL Construction with Prefix Guard
We will modify the URL formatting logic in `get_recent_confluence_changes_data` (and any other relevant functions if found) to:
1. Inspect if the API-returned `webui_link` starts with `/wiki`.
2. If it does, we strip `/wiki` from the base URL to prevent duplication.
3. If it does not, we preserve `/wiki` in the base URL.
4. Clean up any trailing/leading slashes to guarantee a single slash separator.

**Rationale:**
This is extremely safe and handles both legacy self-hosted or specific cloud sites where Confluence might return `/wiki` in the path, as well as the standard Confluence Cloud REST API behavior (where it returns paths starting with `/spaces/...`).

## Risks / Trade-offs

- **[Risk]**: Duplicate `/wiki` segments if the prefix logic is incorrect.
  - **Mitigation**: Add clean string checks (`webui_link.startswith("/wiki")`) and strip trailing/leading slashes appropriately.

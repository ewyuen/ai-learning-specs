## Why

Our RAG system currently only indexes static local PDF policy documents in Phase 3. However, critical and rapidly changing company policies and documents are updated daily on Confluence. We need a way to ingest and query these Confluence pages natively in the RAG pipeline. To optimize API embedding costs and keep the ingestion pipeline performant, we must fetch Confluence pages incrementally (only updating new or modified pages, and deleting purged pages) and trigger this sync directly through conversation within the chat workspace (without adding extra button controls to the UI).

## What Changes

- **Conversational Sync Command**: Expose a conversational query interceptor in the FastAPI backend that detects commands like `sync confluence` (and variations like `sync confluence parent=12345`) to trigger the ingestion and reconciliation process.
- **LlamaHub Confluence Ingest**: Introduce a Python module utilizing `ConfluenceReader` from LlamaHub to connect to Confluence Cloud API and fetch pages and hierarchies (folders) dynamically.
- **Incremental Indexing & Reconciliation**: Connect the Confluence crawler to LlamaCloudIndex's `refresh_ref_docs` to automatically upsert new/modified pages based on content hashes. Query and compare current index state to delete orphaned pages (deleted pages in Confluence).
- **Folder-level Scope**: Allow users to specify a particular parent page ID (acting as a folder) in the chat command to sync only that sub-hierarchy of pages.
- **Single Index Integration**: Co-locate both local PDF files and Confluence pages in the same single LlamaCloud Index, using metadata scoping to prevent cross-deleting during reconciliation.
- **Secure Server-side Credentials**: Retrieve Confluence Cloud base URL, username, Space key, and API Token safely from environment variables (`.env`) or fallback to request body settings.

## Capabilities

### New Capabilities
- `confluence-chat-sync`: Enables syncing, indexing, and purging of Confluence page hierarchies into the LlamaCloud RAG index triggered via chat commands.

### Modified Capabilities
*None*

## Impact

- **Backend (`phase-3/app.py`)**: Modified `/query` POST endpoint to intercept sync commands, run the crawler and index updates, and return markdown status reports.
- **Backend Dependencies (`phase-1/pyproject.toml`)**: Added `llama-index-readers-confluence` library.
- **Configuration (`phase-3/.env`)**: Added `CONFLUENCE_BASE_URL`, `CONFLUENCE_USERNAME`, `CONFLUENCE_API_TOKEN`, and `CONFLUENCE_SPACE_KEY`.
- **Frontend (`generic-ai-client/src/components/SettingsModal.tsx`)**: Extended API settings context to store Confluence credentials without adding any trigger buttons.

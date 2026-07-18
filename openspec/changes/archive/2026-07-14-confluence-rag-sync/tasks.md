## 1. Setup & Environment

- [x] 1.1 Add `llama-index-readers-confluence` to dependencies in `phase-1/pyproject.toml`
- [x] 1.2 Run `uv sync` from repository root to update the local environment dependencies
- [x] 1.3 Add Confluence configuration credentials (URL, space key, username, API token) to `phase-3/.env` for local testing

## 2. Core Ingestion & Sync Worker

- [x] 2.1 Implement the `sync_confluence` module in `phase-3` utilizing `ConfluenceReader` to fetch pages and hierarchies (folders)
- [x] 2.2 Add metadata tags (`source_type`, `confluence_parent_id`, `confluence_space_key`) to documents during crawling
- [x] 2.3 Implement scoped deletion reconciliation to query the pipeline's documents and purge only orphaned documents belonging to the active sync scope

## 3. Query Interception in FastAPI Backend

- [x] 3.1 Update the Pydantic `QueryRequest` model in `phase-3/app.py` to accept optional Confluence API configuration parameters
- [x] 3.2 Add a query interceptor at the beginning of the `/query` endpoint to match sync commands (e.g., `/sync confluence`, `sync confluence parent=12345`, `sync local`)
- [x] 3.3 Connect the interceptor to the sync module, run the synchronization synchronously, and return a detailed markdown execution report as the chat response

## 4. Frontend Integration

- [x] 4.1 Extend the Next.js `SettingsModal.tsx` to add fields for Confluence Base URL, Confluence Space Key, Confluence Username, and Confluence API Token
- [x] 4.2 Update the chat state context (`ChatContext.tsx`) and Next.js chat API route (`route.ts`) to forward Confluence parameters with query requests

## 5. Testing & Verification

- [x] 5.1 Run the FastAPI server locally and execute sync commands via curl/frontend to verify successful crawl and ingestion
- [x] 5.2 Verify that a Confluence sync run does not delete local PDFs or pages under other Confluence folders in LlamaCloud
- [x] 5.3 Run the RAG evaluation suite (`evaluate_rag.py`) to verify that the query engine performance remains high and has no regression issues [Human Verification]

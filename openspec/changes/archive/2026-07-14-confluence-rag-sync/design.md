## Context

Our Phase 3 codebase implements a conversational RAG backend in `phase-3/app.py` that queries a LlamaCloud index (`phase-3-index`). Documents are currently ingested as static local PDFs. We need to expand this system to support Confluence pages that are updated daily. Users must be able to trigger this synchronization directly through the chat input (e.g., `/sync confluence` or `/sync local`) and sync specific folders/hierarchies into a single shared index without cross-deleting files.

## Goals / Non-Goals

**Goals:**
- Provide conversational commands in chat to sync Confluence spaces/folders or local directory paths.
- Perform incremental updates (only embedding modified or new pages) to minimize API tokens and cloud costs.
- Support hierarchy-level filtering (syncing only documents under specific folders or Confluence parent pages).
- Manage deletes safely by reconciling orphaned documents strictly within the current sync scope.

**Non-Goals:**
- Setting up a background cron daemon (sync is triggered on-demand via chat command).
- Creating new UI sync buttons or setting up multiple LlamaCloud indices (everything is indexed in the single `phase-3-index`).

## Decisions

### Decision 1: Use LlamaHub ConfluenceReader for Document Retrieval
We will add `llama-index-readers-confluence` to the dependencies in `phase-1/pyproject.toml`.
- **Rationale**: `ConfluenceReader` is the standard LlamaIndex connector for Confluence and supports `include_children=True` to recursively fetch page hierarchies under a specific page ID.
- **Alternatives Considered**: Custom REST API client via `requests` module. Rejected because `ConfluenceReader` handles page metadata parsing, standard HTML decoding, and paging cleanly without writing boilerplate.

### Decision 2: Leverage LlamaCloud's Native Incremental Pipeline
We will use LlamaCloudIndex's built-in `refresh_ref_docs(documents)` method.
- **Rationale**: LlamaCloud maintains document content hashes on its servers. When `refresh_ref_docs` is called, LlamaCloud automatically identifies which documents have changed or are new, bypassing embedding and chunking steps for unchanged pages.
- **Alternatives Considered**: Local LlamaIndex `IngestionPipeline` with a local `Docstore` cache database (SQLite). Rejected because it introduces local database management overhead, duplicate storage, and requires local embedding execution.

### Decision 3: Scoped Metadata Partitioning for Reconciliation
We will tag all documents uploaded to LlamaCloud with scope metadata:
- Confluence: `source_type="confluence"`, `confluence_parent_id="<parent_id>"`, `confluence_space_key="<space>"`
- Local PDFs: `source_type="local"`, `local_folder="<folder>"`

During the delete reconciliation step, we query all document listings from LlamaCloud, filter by the current scope tags, and delete only the orphaned files belonging to the active sync scope.
- **Rationale**: This prevents a sync run in one folder or source from accidentally deleting files in another folder or source, since everything lives in a single index.
- **Alternatives Considered**: Single index wipe-and-reload. Rejected because it is expensive, slow, and deletes all other sources.

## Risks / Trade-offs

- **[Risk] Sync Timeout in Chat**: If a Confluence space has hundreds of pages, running a synchronous sync inline during a chat request could exceed HTTP gateway timeouts (typically 30s-60s on platforms like Render).
  - *Mitigation*: The user states they have a low document update volume. We will optimize the sync to run quickly. In addition, we will catch timeouts gracefully. For very large spaces, we will output warnings recommending folder-scoped syncs (`parent=ID`).
- **[Risk] Rate Limiting**: Fetching many pages from Confluence Cloud can trigger rate limits.
  - *Mitigation*: We will retrieve pages efficiently and support folder filtering to minimize API queries.

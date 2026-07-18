## Context

The RAG application exposes a FastAPI service that communicates with a managed LlamaCloud Index. A ReAct agent is configured with tools to query the knowledge base and sync Confluence/local documents. However, the vector store only contains the latest text representation of the documents, without version history, editors, or modification timestamps. To answer queries such as "who updated document X in the last 7 days?" and "what changed in document Y?", we must implement a dynamic tool that directly queries the Confluence Cloud API on demand.

## Goals / Non-Goals

**Goals:**
- Implement a new tool `get_recent_confluence_changes` in `phase-3/app.py`.
- Query Confluence live via CQL to fetch pages modified in a configurable timeframe (default 7 days).
- Retrieve the editor displayName/email, timestamp, and version number for each modified page.
- Fetch the previous version of each page (if version > 1) to compute and summarize a textual change diff.
- Automatically trigger incremental ingestion (refresh) of modified Confluence pages into the LlamaCloud Index during tool execution.
- Implement a helper tool `get_current_datetime` to expose the current system date and time to the agent.
- Verify the implementation using Behavior-Driven Development (BDD) tests.

**Non-Goals:**
- Storing full historical versions or page differences inside the LlamaCloud Vector Index.
- Providing a visual side-by-side diff UI in the chat frontend (the tool returns a text summary to the agent).

## Decisions

### Decision 1: Use Live Confluence API Queries (Approach C)
- **Rationale:** Trying to store all history in LlamaCloud would increase index clutter and costs. By querying Confluence's REST API dynamically at run-time, we get accurate, real-time edit histories.
- **Alternatives Considered:** 
  - *Approach A (Metadata Enrichment)*: Only stores metadata for the latest version. Cannot answer "what changed".
  - *Approach B (Index Change Diffs)*: Complex indexing overhead during sync.

### Decision 2: Local HTML Version Comparison
- **Rationale:** We will fetch version $N$ and version $N-1$ of each page via `get_page_by_id(..., version=...)`, clean the HTML content, and perform a fast text comparison. This is more robust and cleaner than calling Confluence's unstable native comparison REST endpoints.
- **Alternatives Considered:**
  - *Confluence Native Diff API*: High API variance and complicated JSON response schemas that differ between Server and Cloud.

### Decision 3: Dynamically Retrieve Current Time via a Tool
- **Rationale:** ReAct agents do not have access to a real-time clock. If a user asks "what changed in the last 7 days", the agent needs to know what day today is in order to compute the target date range. Exposing system time via a zero-argument tool is robust and dynamic.
- **Alternatives Considered:**
  - *Inlining the date in the system prompt*: However, system prompts are static and generated on server startup, which gets out of date in a long-running application.

### Decision 4: In-Tool Incremental Index Refresh
- **Rationale:** When querying Confluence for recent changes, we already retrieve the latest page data. By converting these to LlamaIndex `Document` structures and calling `index.refresh_ref_docs` on the subset of modified pages directly inside the tool, we guarantee that the vector index is automatically healed and updated. Since `refresh_ref_docs` relies on content hashing, unchanged files are skipped, making the inline ingestion fast and cost-effective.
- **Alternatives Considered:**
  - *Triggering a full space sync when a query runs*: This is too slow to execute inside the request-response loop because it traverses the entire space hierarchy.

## Risks / Trade-offs

- **[Risk] High API Latency:** Fetching multiple versions for many pages live during a user request can be slow.
  - **Mitigation:** Default `days` to 7 and cap the number of processed pages to the top 10 most recently modified.
- **[Risk] Large Context Overhead:** Verbose text diffs can consume excessive LLM context tokens.
  - **Mitigation:** We will extract only a unified diff summary (e.g. up to 10-15 changed lines per page) to keep the payload lightweight.

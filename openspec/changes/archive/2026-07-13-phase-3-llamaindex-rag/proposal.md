## Why

The current RAG implementation in Phase 1/2 is restricted to ingesting Markdown documents (`.md` format) using LangChain with a basic character-based splitter. In modern real-world enterprise applications, policy documents and knowledge assets are primarily distributed as PDFs, which contain complex structural layouts (e.g., tables, multiple columns, headers, footers). Standard plain-text parsing breaks these structures, leading to poor semantic retrieval and lower LLM response quality. Transitioning to a new pipeline using LlamaIndex and LlamaParse enables layout-aware parsing and advanced chunking strategies, optimizing both retrieval and generation accuracy.

## What Changes

*   **PDF Ingestion Support**: Add support for reading PDF documents from a dedicated directory and indexing them in LlamaCloud.
*   **LlamaIndex Transition**: Migrate the core RAG indexing and querying framework from LangChain to LlamaIndex (OSS).
*   **Structured Cloud Parsing**: Parse PDFs into clean markdown maintaining table grids and section hierarchies.
*   **LlamaCloud Managed Index Integration**: Utilize LlamaCloud's managed index service (`LlamaCloudIndex`) to store, persist, and retrieve vector index states in the cloud, avoiding local storage and Render ephemeral disk constraints.
*   **Evaluation Pipeline**: Add an automated evaluation script (`phase-3/evaluate_rag.py`) utilizing LlamaIndex evaluation modules (e.g., `FaithfulnessEvaluator`, `RelevancyEvaluator`) and traditional retrieval precision tracking.
*   **Frontend Dropdown Integration**: Add the "LlamaIndex PDF RAG" option in the UI model selector, routing requests from `/api/chat` to the Phase 3 backend.
*   **Render Web Service**: Create deployment specifications to host the Phase 3 RAG backend as a third distinct web service on Render.
*   **Pre-Deployment Local Verification**: Require manual verification of the pipeline CLI, FastAPI backend, local UI integration, and RAG evaluation suite locally before proceeding to Render cloud deployment.

## Capabilities

### New Capabilities
- `pdf-rag-pipeline`: A PDF ingestion and cloud-managed retrieval pipeline using LlamaIndex and LlamaCloud, delivering structure-preserving chunking, similarity search, and automated retrieval & response quality evaluation.

### Modified Capabilities
- `react-agent-ui`: Modify the Next.js frontend model selector list and `/api/chat` route to support and route queries to the new LlamaIndex RAG model.
- `render-deployment`: Define the third Render backend web service running Phase 3 (`uvicorn phase-3.app:app`) and its corresponding env vars.

## Impact

*   **Dependencies**: Installs `llama-index` and `llama-index-indices-managed-llama-cloud` as part of the project dependencies via `uv`.
*   **API Credentials**: Requires `LLAMA_CLOUD_API_KEY` (alongside `OPENAI_API_KEY`) for LlamaCloud managed indexing and querying.
*   **File Structure**: Introduction of `phase-3/` directory structure containing the new implementation files (`app.py`, `step1.py`, `evaluate_rag.py`) and source document folder `phase-3/ingest_docs/`. No local storage context directory is needed on disk.
*   **Frontend Changes**: Modifies `generic-ai-client` configurations to include the new option and proxy routing.
*   **Deployment Configuration**: Adds Render web service configuration for Phase 3, gated by successful local verification tests.

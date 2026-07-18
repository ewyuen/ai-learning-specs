## 1. Setup and Dependencies

- [x] 1.1 Add `llama-index` and `llama-index-indices-managed-llama-cloud` dependencies to the project using `uv`
- [x] 1.2 Create the `phase-3/` folder structure, including `phase-3/ingest_docs/` for source documents
- [x] 1.3 Add a sample multi-page PDF document containing tables and text to `phase-3/ingest_docs/` for testing
- [x] 1.4 Configure environment variables `LLAMA_CLOUD_API_KEY`, `LLAMA_CLOUD_INDEX_NAME`, and `LLAMA_CLOUD_PROJECT_NAME`

## 2. Ingestion and Indexing Pipeline

- [x] 2.1 Create the pipeline script `phase-3/step1.py` with global LLM and embedding configurations using LlamaIndex
- [x] 2.2 Configure `LlamaCloudIndex` initialization with credentials, index name, and project name
- [x] 2.3 Implement logic to check if the index exists on LlamaCloud; if it doesn't, read files from `phase-3/ingest_docs/` and upload them to LlamaCloud to create the index
- [x] 2.4 Implement logic to retrieve and load the remote `LlamaCloudIndex` directly if it already exists in the cloud, avoiding re-uploading documents

## 3. FastAPI Backend Web Service

- [x] 3.1 Create the FastAPI server `phase-3/app.py` exposing `/query` and `/health` endpoints
- [x] 3.2 Implement `LlamaCloudIndex` retrieval and query engine execution in `/query` mapping output to standard response schemas (answer, sources)
- [x] 3.3 Ensure the server binds to `0.0.0.0` and respects dynamic `$PORT` environment variable for deployment

## 4. UI Dropdown & Route Integration

- [x] 4.1 Register `llamaindex-pdf-rag` model ID inside `generic-ai-client/src/lib/models.ts`
- [x] 4.2 Add `llamacloud` property to the `ApiKeys` interface and local storage defaults inside `generic-ai-client/src/context/ChatContext.tsx`
- [x] 4.3 Add a secure password input field for the LlamaCloud API Key in `generic-ai-client/src/components/SettingsModal.tsx`
- [x] 4.4 Update configuration status checks in `generic-ai-client/src/components/ModelSelector.tsx` to require both `openai` and `llamacloud` keys for the LlamaIndex PDF RAG model
- [x] 4.5 Implement API proxy routing in `generic-ai-client/src/app/api/chat/route.ts` to intercept `llamaindex-pdf-rag` and forward queries to `PHASE3_RAG_API_URL` along with client-supplied API credentials
- [x] 4.6 Add `PHASE3_RAG_API_URL=http://127.0.0.1:8001/query` to the local Next.js client environment variables

## 5. Evaluation Suite

- [x] 5.1 Create evaluation script `phase-3/evaluate_rag.py` importing LlamaIndex's evaluation modules
- [x] 5.2 Define standard QA test cases with expected source PDF filenames and queries (similar to Phase 1)
- [x] 5.3 Implement retrieval precision calculation (checking if expected source PDF filenames exist in retrieved nodes)
- [x] 5.4 Configure `FaithfulnessEvaluator` and `RelevancyEvaluator` from LlamaIndex to run LLM-based quality audits on generated answers
- [x] 5.5 Output a clean summary table showing Question, Retrieval Status (PASS/FAIL), Faithfulness Score, and Relevancy Score

## 6. Manual Local Verification

- [x] 6.1 Verify that `step1.py` and `app.py` execute successfully locally using LlamaCloud [Human Verification]
- [x] 6.2 Verify that `evaluate_rag.py` runs successfully, prints passing evaluation scores, and records retrieval metrics [Human Verification]
- [x] 6.3 Verify that selecting "LlamaIndex PDF RAG" in the local UI dropdown retrieves and streams PDF answers correctly [Human Verification]

## 7. Render Deployment

- [x] 7.1 Create a new Render Web Service linked to the repository for the Phase 3 backend
- [x] 7.2 Configure the build command as `pip install uv && uv sync --frozen --project phase-1/`
- [x] 7.3 Configure the start command as `uv run --project phase-1/ uvicorn phase-3.app:app --host 0.0.0.0 --port $PORT`
- [x] 7.4 Set env vars: `OPENAI_API_KEY`, `LLAMA_CLOUD_API_KEY`, `LLAMA_CLOUD_INDEX_NAME`, `LLAMA_CLOUD_PROJECT_NAME`
- [x] 7.5 Add `PHASE3_RAG_API_URL` pointing to the Phase 3 backend service in the Next.js frontend environment variables on Render

## 8. Documentation

- [x] 8.1 Create `phase-3/README.md` containing clear setup, ingestion, query, and evaluation execution instructions

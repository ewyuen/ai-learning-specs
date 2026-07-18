# Render Deployment Spec

## Purpose
Deployment configuration and requirements for hosting the application on Render (frontend and backend services).
## Requirements
### Requirement: Frontend deployed as Render Web Service
The Next.js frontend SHALL be deployed as a Render Web Service with `generic-ai-client` as the root directory.

#### Scenario: Frontend builds and starts
- **WHEN** Render runs the build command
- **THEN** `npm install && npm run build` completes successfully

#### Scenario: Frontend proxies to backend
- **WHEN** the frontend receives a request for Local RAG, ReAct Agent, or Multi-Agent Orchestrator
- **THEN** it forwards the request to the backend URL configured in `ORCHESTRATE_API_URL`, `RAG_API_URL`, and `AGENT_API_URL` environment variables

### Requirement: Backend deployed as Render Web Service
The backend system SHALL be deployed as three separate Render Web Services:
1. **RAG & ReAct Agent Backend Service (Phase 1)**: Runs `uvicorn phase-1.app:app` with environment variables `DOCS_DIR=phase-1/ingest_docs`, `CHROMA_DIR=phase-1/chroma_db`, exposing `/query` and `/agent-query`.
2. **Multi-Agent Orchestrator Backend Service (Phase 2)**: Runs `uvicorn phase-2.app:app`, exposing `/query-orchestrate` and `/export-zip`.
3. **LlamaIndex PDF RAG Backend Service (Phase 3)**: Runs `uvicorn phase-3.app:app` with environment variables `DOCS_DIR=phase-3/ingest_docs`, `LLAMA_CLOUD_API_KEY`, `LLAMA_CLOUD_INDEX_NAME`, `LLAMA_CLOUD_PROJECT_NAME`, exposing `/query`.

All services run from the repository root (blank root directory) and use the build command `pip install uv && uv sync --frozen --project phase-1/`.

#### Scenario: LlamaIndex PDF RAG backend starts
- **WHEN** Render starts the Phase 3 backend service
- **THEN** it executes `uv run --project phase-1/ uvicorn phase-3.app:app --host 0.0.0.0 --port $PORT` and launches successfully.

#### Scenario: LlamaIndex PDF RAG backend connects to LlamaCloud managed index
- **WHEN** the Phase 3 backend starts
- **THEN** the app connects to the remote LlamaCloud index using the environment variables `LLAMA_CLOUD_INDEX_NAME` and `LLAMA_CLOUD_PROJECT_NAME`, bypassing any local vector database storage.


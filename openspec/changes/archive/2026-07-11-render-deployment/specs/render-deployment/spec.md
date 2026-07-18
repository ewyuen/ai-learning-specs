## ADDED Requirements

### Requirement: Frontend deployed as Render Web Service
The Next.js frontend SHALL be deployed as a Render Web Service with `generic-ai-client` as the root directory.

#### Scenario: Frontend builds and starts
- **WHEN** Render runs the build command
- **THEN** `npm install && npm run build` completes successfully

#### Scenario: Frontend proxies to backend
- **WHEN** the frontend receives a request for Local RAG, ReAct Agent, or Multi-Agent Orchestrator
- **THEN** it forwards the request to the backend URL configured in `ORCHESTRATE_API_URL`, `RAG_API_URL`, and `AGENT_API_URL` environment variables

### Requirement: Backend deployed as Render Web Service
The FastAPI backend SHALL be deployed as a Render Web Service with root directory set to repo root (blank), Build Command `pip install uv && uv sync --frozen --project phase-1/`, Start Command `uv run --project phase-1/ uvicorn phase-2.app:app --host 0.0.0.0 --port $PORT`, and environment variables `DOCS_DIR=ingest_docs`, `CHROMA_DIR=chroma_db`. Uses Render's ephemeral disk (no persistent disk).

#### Scenario: Backend starts with uvicorn
- **WHEN** Render starts the backend service
- **THEN** `uv run uvicorn phase-2.app:app --host 0.0.0.0 --port $PORT` launches successfully

#### Scenario: Chroma DB volatile across restarts
- **WHEN** the backend restarts after initial Chroma ingestion
- **THEN** the vector store is rebuilt from `ingest_docs/` because Chroma lives on ephemeral disk

#### Scenario: Backend cold-boot builds Chroma from documents
- **WHEN** the backend starts and the Chroma directory is empty
- **THEN** the app ingests documents from `phase-1/ingest_docs/` and persists the vector store
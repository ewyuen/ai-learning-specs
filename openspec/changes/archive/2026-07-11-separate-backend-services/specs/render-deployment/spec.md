## MODIFIED Requirements

### Requirement: Backend deployed as Render Web Service
The backend system SHALL be deployed as two separate Render Web Services:
1. **RAG & ReAct Agent Backend Service (Phase 1)**: Runs `uvicorn phase-1.app:app` with environment variables `DOCS_DIR=phase-1/ingest_docs`, `CHROMA_DIR=phase-1/chroma_db`, exposing `/query` and `/agent-query`.
2. **Multi-Agent Orchestrator Backend Service (Phase 2)**: Runs `uvicorn phase-2.app:app`, exposing `/query-orchestrate` and `/export-zip`.

Both services run from the repository root (blank root directory) and use the build command `pip install uv && uv sync --frozen --project phase-1/`.

#### Scenario: RAG & ReAct Agent backend starts
- **WHEN** Render starts the Phase 1 backend service
- **THEN** it executes `uv run --project phase-1/ uvicorn phase-1.app:app --host 0.0.0.0 --port $PORT` and launches successfully

#### Scenario: Multi-Agent Orchestrator backend starts
- **WHEN** Render starts the Phase 2 backend service
- **THEN** it executes `uv run --project phase-1/ uvicorn phase-2.app:app --host 0.0.0.0 --port $PORT` and launches successfully

#### Scenario: RAG backend cold-boot builds Chroma from documents
- **WHEN** the Phase 1 backend starts and the Chroma directory is empty
- **THEN** the app ingests documents from `phase-1/ingest_docs/` and builds the vector store at `phase-1/chroma_db/`

#### Scenario: Chroma DB volatile across restarts
- **WHEN** the Phase 1 backend service restarts
- **THEN** the vector store is rebuilt from `phase-1/ingest_docs/` because Chroma lives on ephemeral disk

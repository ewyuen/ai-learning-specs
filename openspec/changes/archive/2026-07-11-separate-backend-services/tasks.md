## 1. Deploy Phase 1 Backend Service (RAG & ReAct Agent)

- [x] 1.1 Create a new Render Web Service connected to the GitHub repository.
- [x] 1.2 Set the build command to `pip install uv && uv sync --frozen --project phase-1/`.
- [x] 1.3 Set the start command to `uv run --project phase-1/ uvicorn phase-1.app:app --host 0.0.0.0 --port $PORT`.
- [x] 1.4 Add the environment variable `DOCS_DIR=phase-1/ingest_docs`.
- [x] 1.5 Add the environment variable `CHROMA_DIR=phase-1/chroma_db`.
- [x] 1.6 Add the environment variable `OPENAI_API_KEY` (using your OpenAI key).
- [x] 1.7 Add the environment variable `PYTHON_VERSION=3.13`.

## 2. Deploy Phase 2 Backend Service (Multi-Agent Orchestrator)

- [x] 2.1 Create a second Render Web Service connected to the GitHub repository.
- [x] 2.2 Set the build command to `pip install uv && uv sync --frozen --project phase-1/`.
- [x] 2.3 Set the start command to `uv run --project phase-1/ uvicorn phase-2.app:app --host 0.0.0.0 --port $PORT`.
- [x] 2.4 Add the environment variable `OPENAI_API_KEY` (using your OpenAI key).
- [x] 2.5 Add the environment variable `PYTHON_VERSION=3.13`.

## 3. Update Frontend Next.js Service Configuration

- [x] 3.1 Go to the Next.js frontend service environment settings on Render.
- [x] 3.2 Add or update `RAG_API_URL` to point to the Phase 1 backend URL: `https://<phase-1-backend-url>/query`.
- [x] 3.3 Add or update `AGENT_API_URL` to point to the Phase 1 backend URL: `https://<phase-1-backend-url>/agent-query`.
- [x] 3.4 Add or update `ORCHESTRATE_API_URL` to point to the Phase 2 backend URL: `https://<phase-2-backend-url>/query-orchestrate`.
- [x] 3.5 Re-deploy the frontend service.

## 4. Verification

- [x] 4.1 Confirm that the RAG & ReAct Agent service (`ai-learner-phase1`) is live and responds to `/health` with status OK.
- [x] 4.2 Confirm that the Multi-Agent Orchestrator service (`ai-learner-phase2`) is live and responds to `/health` with status OK.
- [x] 4.3 [Human Verification] Access the frontend chat interface and verify that Local RAG correctly responds to queries.
- [x] 4.4 [Human Verification] Verify that Local ReAct Agent (MCP) correctly executes multi-turn queries involving employee profiles and reporting chains.
- [x] 4.5 [Human Verification] Verify that the Multi-Agent Orchestrator (programmatic and agentic) correctly executes and streams component creation events.
- [x] 4.6 [Human Verification] Verify that downloading a scaffolded zip project via the "Export ZIP" option works properly.

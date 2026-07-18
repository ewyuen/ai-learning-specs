## Context

The backend codebase has two distinct FastAPI server entry points:
1. `phase-1/app.py`: Exposes `/query` (Local RAG) and `/agent-query` (Local ReAct Agent with MCP subprocess).
2. `phase-2/app.py`: Exposes `/query-orchestrate` (SSE Multi-Agent Orchestrator) and `/export-zip` (Project zip export).

Currently, the Next.js frontend has separate environment variables to target these three different features: `RAG_API_URL`, `AGENT_API_URL`, and `ORCHESTRATE_API_URL`. This allows us to map them to different endpoints seamlessly.

Instead of writing complex python pathing and bridge code in `phase-2/app.py` to import and run the Phase 1 MCP agent, we deploy them as two separate Render Web Services.

## Goals / Non-Goals

**Goals:**
- Deploy RAG & ReAct Agent (`phase-1/app.py`) as a Render Web Service.
- Deploy Multi-Agent Orchestrator (`phase-2/app.py`) as a second Render Web Service.
- Ensure both services build and launch successfully using `uv` and run from the repository root.
- Keep Python codebase clean and unmodified by avoiding cross-phase import hacks.

**Non-Goals:**
- Merging Phase 1 and Phase 2 backend Python codebases.
- Setting up persistent disks (both use ephemeral disk storage).

## Decisions

### Decision 1: Two separate backend services vs. unified backend
- **Choice**: Two separate Render Web Services (`ai-learner-phase1` and `ai-learner-phase2`).
- **Rationale**: Avoids the complexity of importing and managing the MCP stdio subprocess client inside `phase-2/app.py`. It keeps the implementation boundaries between the two phases distinct.
- **Alternative Rejected**: Unifying both backends into `phase-2/app.py` requires using `sys.path.append` hackery to import from the hyphenated directory `phase-1/` and copying over lifecycle exit stacks.

### Decision 2: Build configuration
- **Choice**: Use the same build command `pip install uv && uv sync --frozen --project phase-1/` for both services.
- **Rationale**: Both services share dependencies that are defined in `phase-1/pyproject.toml`. Setting the root directory to repo root (blank) allows both services to access files globally.
- **Consequence**: CWD for both services is the repo root.

### Decision 3: Service Entry Points
- **RAG & ReAct Agent (Phase 1)**:
  - **Start Command**: `uv run --project phase-1/ uvicorn phase-1.app:app --host 0.0.0.0 --port $PORT`
  - **Env Vars**: `DOCS_DIR=phase-1/ingest_docs`, `CHROMA_DIR=phase-1/chroma_db` (resolves relative to repo root).
- **Multi-Agent Orchestrator (Phase 2)**:
  - **Start Command**: `uv run --project phase-1/ uvicorn phase-2.app:app --host 0.0.0.0 --port $PORT`
  - **Env Vars**: None (defaults to None, doesn't need docs).

## Risks / Trade-offs

- **[Free Hours Consumption]** → Mitigation: Render's free tier allows 750 free instance hours per month. Since services automatically spin down after 15 minutes of inactivity, they will easily stay under the monthly quota unless they are under continuous active traffic.
- **[Cold Start]** → Mitigation: First request to either service after 15 minutes of inactivity will trigger a ~30 second boot. This is acceptable for personal testing and evaluation.

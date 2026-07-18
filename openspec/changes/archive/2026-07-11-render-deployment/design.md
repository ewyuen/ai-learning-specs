## Context

The application has two runtime components: a Next.js frontend (`generic-ai-client`) and a FastAPI backend (`phase-2`). Both can run as separate web services on Render.

There's a path conflict: `phase-2/app.py` uses relative paths like `Path("phase-1/ingest_docs")` which resolve from the working directory. But `uv` needs to run from `phase-1/` to find `pyproject.toml`. If the working directory is `phase-1/`, the path `"phase-1/ingest_docs"` resolves to `phase-1/phase-1/ingest_docs` — wrong.

Solution: make the paths configurable via environment variables with the local paths as defaults.

```
Browser → https://frontend.onrender.com
            │
            ├── /api/chat (Next.js API route)
            │     ├── Direct LLM (GPT-4o, Claude, Gemini) → provider SDKs
            │     ├── Orchestrator → backend.onrender.com/query-orchestrate
            │     ├── RAG → backend.onrender.com/query
            │     └── ReAct → backend.onrender.com/agent-query
            │
            └── Static assets served by Next.js
```

## Goals / Non-Goals

**Goals:**
- Deploy both services to Render's hobby tier
- Persistent Chroma DB on backend disk
- Minimal code changes (2 lines) to make paths configurable

**Non-Goals:**
- Custom domain or SSL configuration (handled by Render)
- Performance optimization or scaling
- CI/CD pipeline beyond Render's GitHub auto-deploy

## Decisions

**Decision 1: Two services vs. single service**
- **Choice**: Two separate Render Web Services (frontend + backend).
- **Rationale**: The frontend already conditionally calls the backend via env vars. Single-service would require a static export losing API routes, or a reverse proxy.
- **Alternative Rejected**: Single service with nginx/Caddy adds operational complexity with no cost benefit.

**Decision 2: Render vs. Railway/Fly.io**
- **Choice**: Render for its simple hobby tier, persistent disk, and GitHub integration.
- **Rationale**: $0.25/mo disk is the only cost. Railway and Fly have similar pricing but require more config.

**Decision 3: Backend root directory on Render**
- **Choice**: Keep root directory as repo root (blank). Use `--project phase-1/` flag on all `uv` commands. Install `uv` via pip as part of the build.
- **Rationale**: `--project phase-1/` tells `uv` where `pyproject.toml` lives without changing CWD. CWD stays at repo root, so `phase-2.app` is importable. No `PYTHONPATH` needed.
- **Build command**: `pip install uv && uv sync --frozen --project phase-1/`
- **Start command**: `uv run --project phase-1/ uvicorn phase-2.app:app --host 0.0.0.0 --port $PORT`
- **Consequence**: The VIRTUAL_ENV warning is harmless — uv correctly ignores it and uses the venv at `phase-1/.venv/`.

**Decision 4: Env-var-ize DOCS_DIR and CHROMA_DIR**
- **Choice**: Change `phase-2/app.py` to read `DOCS_DIR` and `CHROMA_DIR` from environment variables, falling back to the current relative paths.
- **Rationale**: On Render, set `DOCS_DIR=ingest_docs` and `CHROMA_DIR=chroma_db` (relative to the `phase-1/` CWD). Local dev keeps defaults unchanged — no `.env` changes needed.
- **Code change**: 2 lines in `phase-2/app.py`

## Risks / Trade-offs

- **[Cold Start]** Hobby tier spins down after 15min idle. First request takes ~30s to boot + load Chroma. → Mitigation: Acceptable for personal use; a cron job can keep it warm.
- **[Empty Chroma on first deploy]** First cold start detects empty `chroma_db/` and re-ingests from `ingest_docs/`. This takes an extra ~30s. → Mitigation: The `build_or_load_vectorstore()` function already handles this.
- **[Open CORS]** Backend allows all origins (`allow_origins=["*"]`). → Mitigation: Acceptable for hobby tier; lock down if needed later.
# render-deployment - implementation tasks

## 1. Code Change: Env-var-ize DOCS_DIR and CHROMA_DIR

- [x] 1.1 In `phase-2/app.py`, change `DOCS_DIR` to read from env var: `DOCS_DIR = Path(os.environ.get("DOCS_DIR", "phase-1/ingest_docs"))`
- [x] 1.2 In `phase-2/app.py`, change `CHROMA_DIR` to read from env var: `CHROMA_DIR = Path(os.environ.get("CHROMA_DIR", "phase-1/chroma_db"))`

## 2. Push to GitHub

- [x] 2.1 GitHub repository already exists: https://github.com/ewyuen/ai-learner
- [x] 2.2 Repository already pushed and up to date

## 3. Backend Web Service Setup

- [x] 3.1 Web Service created and connected to GitHub repo
- [x] 3.2 Root directory blank (repo root), runtime Python 3
- [x] 3.3 Build command: `pip install uv && uv sync --frozen --project phase-1/`
- [x] 3.4 Start command: `uv run --project phase-1/ uvicorn phase-2.app:app --host 0.0.0.0 --port $PORT`
- [x] 3.5 Added env var: `OPENAI_API_KEY=<your-key>`
- [x] 3.6 Added env var: `PYTHON_VERSION=3.13`
- [x] 3.7 Added env var: `DOCS_DIR=ingest_docs`
- [x] 3.8 Added env var: `CHROMA_DIR=chroma_db`
- [x] 3.9 Skipped — using free ephemeral disk (Chroma DB will reset on restart)
- [x] 3.10 Deployed successfully — URL: https://ai-learner-hwsl.onrender.com

## 4. Frontend Web Service Setup

- [x] 4.1 Second Web Service created from the same GitHub repo
- [x] 4.2 Root directory set to `generic-ai-client`, runtime Node
- [x] 4.3 Build command set to `npm install && npm run build`
- [x] 4.4 Start command set to `npm start`
- [x] 4.5 Added env var: `ORCHESTRATE_API_URL=https://ai-learner-hwsl.onrender.com/query-orchestrate`
- [x] 4.6 Added env var: `RAG_API_URL=https://ai-learner-hwsl.onrender.com/query`
- [x] 4.7 Added env var: `AGENT_API_URL=https://ai-learner-hwsl.onrender.com/agent-query`
- [x] 4.8 Deploy the frontend service

## 5. Verify

- [x] 5.1 Visit the frontend URL and confirm the app loads
- [x] 5.2 Test Multi-Agent Orchestrator with a sample prompt
- [x] 5.3 Test direct LLM chat (GPT-4o, Claude, Gemini)
- [x] 5.4 [Human Verification] Confirm Chroma DB persists after a service restart
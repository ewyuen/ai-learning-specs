## Why

The app currently runs only on localhost. Deploying it to Render makes it accessible on the web for demo, personal use, and sharing with others.

## What Changes

- Create two Render Web Services: a Node.js frontend (generic-ai-client) and a Python backend (FastAPI)
- Configure environment variables so the frontend proxies API calls to the backend
- Attach persistent disk to the backend for Chroma DB
- No application code changes required — the codebase already uses environment variables for backend URLs and port

## Capabilities

### New Capabilities

- `render-deployment`: Configuration and documentation for running the app on Render's platform as two hobby-tier web services.

### Modified Capabilities

_(No spec-level requirement changes — deployment is operational, not behavioral.)_

## Impact

- Two Render Web Services created (no code changes)
- `ORCHESTRATE_API_URL`, `RAG_API_URL`, `AGENT_API_URL` environment variables set on the frontend service
- `OPENAI_API_KEY` set on the backend service
- Persistent disk attached to backend for Chroma vector store
- Cold starts on hobby tier (~30s after 15min idle)
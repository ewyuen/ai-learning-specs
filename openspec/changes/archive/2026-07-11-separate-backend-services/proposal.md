## Why

Deploying all backend features under a single combined Phase 2 backend service (`phase-2/app.py`) introduces unnecessary complexity: it requires writing bridge code to run the Phase 1 subprocess-based MCP agent in the Phase 2 runtime environment. 

Separating them into two distinct Render backend services resolves this issue cleanly: Phase 1 backend handles the RAG search and ReAct (MCP) agent, while Phase 2 backend runs the Multi-Agent Orchestrator. The Next.js frontend already natively supports separate environment variable URLs for these three endpoints, meaning zero code changes are required on both frontend and backend.

## What Changes

- **Backend Deployment**: Instead of deploying a single unified FastAPI backend service, we deploy two separate services:
  - **RAG & ReAct Agent Service**: Runs the Phase 1 backend (`phase-1.app:app`) and exposes `/query` and `/agent-query`.
  - **Multi-Agent Orchestrator Service**: Runs the Phase 2 backend (`phase-2.app:app`) and exposes `/query-orchestrate` and `/export-zip`.
- **Frontend Configuration**: Update the frontend Next.js environment variables to direct requests to the respective service endpoints.

## Capabilities

### New Capabilities

*(None)*

### Modified Capabilities

- `render-deployment`: Update the backend deployment requirements to describe two separate Render Web Services and their respective start commands and env vars.

## Impact

- **Deployment Configuration**: Requires configuring one additional Render Web Service for the RAG/ReAct backend.
- **Environment Variables**: The Next.js service needs updated variables (`RAG_API_URL`, `AGENT_API_URL`, and `ORCHESTRATE_API_URL`) pointing to the respective backends.
- **Codebase**: Zero code changes are required in python backend scripts or React frontend components.

## Context

The Multi-Agent Orchestrator in Phase 2 has been refactored to be LLM-driven. To allow users to select between the original hardcoded procedural pipeline and this new supervisor-driven pipeline, we will introduce a model selection split on the frontend and parameterize routing on the backend.

## Goals / Non-Goals

**Goals:**
- Add two discrete model definitions in the frontend registry list.
- Intercept and pass the execution mode type parameter through Next.js API chat route.
- Refactor the Python orchestrator `execute()` to execute either the sequential pipeline or the supervisor agent depending on the mode parameter.
- Maintain backward compatibility by defaulting to the programmatic pipeline if the mode parameter is omitted.

**Non-Goals:**
- Modifying client-side WebSocket streams.

---

## Decisions

### 1. Model Selector Splitting
We will split the legacy ID `multi-agent-orchestrate` in `generic-ai-client/src/lib/models.ts` into:
- `multi-agent-orchestrate-programmatic`: Maps to type `programmatic`
- `multi-agent-orchestrate-agentic`: Maps to type `agentic`

### 2. Backend API Endpoint Schema
We will update `OrchestrateRequest` in `phase-2/app.py` to accept `orchestrator_type`:
```python
class OrchestrateRequest(BaseModel):
    prompt: Annotated[str, Field(min_length=1, max_length=1000)]
    openai_api_key: str | None = None
    orchestrator_type: str = "programmatic"
```

### 3. Orchestrator Pathway Routing
In `phase-2/orchestrator.py`, the `execute` method will be updated:
```python
def execute(self, prompt: str, orchestrator_type: str = "programmatic"):
    if orchestrator_type == "programmatic":
        # Execute original linear Planning -> Design -> Coder pipeline
        ...
    else:
        # Execute Supervisor, Concurrency, and Self-Healing pipeline
        ...
```

---

## Risks / Trade-offs

- **[Risk]** Front-end timeline layout anomalies if skipped states are not handled cleanly.
  - *Mitigation*: The frontend SSE consumer already handles bypassed events by moving skipped phases directly to completed status.

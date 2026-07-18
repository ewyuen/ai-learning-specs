## 1. Frontend Model Configuration

- [x] 1.1 Update `generic-ai-client/src/lib/models.ts` to register both the Programmatic and Agentic Multi-Agent Orchestrator options.
- [x] 1.2 Update `generic-ai-client/src/app/api/chat/route.ts` to forward `orchestrator_type` inside the backend request payload.

## 2. Backend Selection Routing

- [x] 2.1 Update `phase-2/app.py` request schema to accept `orchestrator_type` and pass it to the Orchestrator execute method.
- [x] 2.2 Refactor `phase-2/orchestrator.py` to route execution conditionally, running either the legacy sequential generator or the supervisor routing pipeline.

## 3. Verification & Testing

- [x] 3.1 Write and run unit tests to verify both programmatic and agentic routing executions.
- [x] 3.2 Verify the model selector dropdown in the browser UI, confirming that selecting both models executes their respective pipelines successfully.

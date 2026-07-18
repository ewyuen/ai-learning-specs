## Why

The system currently supports only the newly added Supervisor-driven agentic orchestrator loop. We want to provide both the original sequential programmatic orchestrator and the supervisor LLM orchestrator as selectable options inside the model dropdown menu.

## What Changes

- **Dropdown Menu Splitting**: Split the single orchestrator item inside the model selector into two options: `Multi-Agent Orchestrator (Programmatic)` and `Multi-Agent Orchestrator (Agentic / LLM)`.
- **Payload Interception**: Update the Next.js API route to parse the selected model and forward `orchestrator_type` (`programmatic` vs `agentic`) to the FastAPI server.
- **Backend Selection Routing**: Update the FastAPI endpoint and the `Orchestrator` execution loop to execute either the sequential programmatic steps or the agentic routing system depending on the `orchestrator_type` toggle.

## Capabilities

### New Capabilities
<!-- None -->

### Modified Capabilities
- `multi-agent-orchestrator`: Add requirements for model selection selection toggles and dual-path loop routing.

## Impact

- **generic-ai-client (Frontend)**:
  - Update `generic-ai-client/src/lib/models.ts` to register both model items.
  - Update `generic-ai-client/src/app/api/chat/route.ts` to intercept the new IDs and forward `orchestrator_type`.
- **phase-2 (Backend)**:
  - Update `phase-2/app.py` to accept `orchestrator_type` and pass it to `Orchestrator`.
  - Refactor `phase-2/orchestrator.py` to route execution conditionally based on the toggle.

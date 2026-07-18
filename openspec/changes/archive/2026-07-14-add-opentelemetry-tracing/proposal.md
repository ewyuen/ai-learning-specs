## Why

Debugging conversational agent flows, tool calls, and LlamaCloud API synchronization issues can be difficult without clear visibility into the agent's turn-by-turn execution. Integrating OpenTelemetry tracing into the Phase 3 implementation provides visual execution traces of agent steps, tool calls, and external LLM/LlamaCloud API requests, significantly reducing debugging time for complex failures.

## What Changes

- Add OpenTelemetry SDK and LlamaIndex instrumentation dependencies to the project.
- Configure OpenTelemetry tracer provider and exporter (e.g., using Arize Phoenix or OpenTelemetry Console Exporter) in `phase-3/app.py` startup.
- Instrument the FastAPI backend to trace each `/query` request, capturing ReAct Agent workflow transitions, tool calls, and outbound requests.
- Document how to view traces locally in the Phase 3 README.

## Capabilities

### New Capabilities
- `opentelemetry-tracing`: Track and export turn-by-turn LLM agent execution, tool calls, and LlamaCloud API responses.

### Modified Capabilities
<!-- None -->

## Impact

- **FastAPI Backend (`phase-3/app.py`)**: Initialize OpenTelemetry tracer and instrument LlamaIndex dispatcher on startup.
- **Project Dependencies (`phase-1/pyproject.toml`)**: Add packages for OpenTelemetry and LlamaIndex instrumentation.
- **Developer Workflow**: Developers can run a local trace UI to debug and inspect agent execution traces in real-time.

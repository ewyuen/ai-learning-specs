## 1. Setup & Dependencies

- [x] 1.1 Install `arize-phoenix` and `llama-index-observability-otel` packages in the virtual environment.
- [x] 1.2 Document the added dependencies in `phase-1/pyproject.toml`.

## 2. Tracing Instrumentation

- [x] 2.1 Configure Arize Phoenix and OpenTelemetry tracer provider in `phase-3/app.py` startup lifespan.
- [x] 2.2 Register LlamaIndex OpenTelemetry instrumentation to trace the `ReActAgent` workflow steps and tool executions.

## 3. Verification

- [x] 3.1 Verify that BDD test suite executes successfully with OpenTelemetry configured.
- [x] 3.2 [Human Verification] Start the FastAPI backend and Arize Phoenix UI, execute a sync request, and verify the spans appear correctly in the trace dashboard.

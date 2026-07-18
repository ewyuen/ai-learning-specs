## Context

The Phase 3 FastAPI backend integrates a LlamaIndex ReAct agent workflow using dynamic synchronization tools (`sync_confluence` and `sync_local_docs`). Currently, when queries fail or sync execution behaves unexpectedly, developers must rely on sparse console logs, making detailed tracking of agent thoughts, tool inputs/outputs, and external API requests difficult. Adding OpenTelemetry (OTel) instrumentation will allow visual, structured tracing of all these operations.

## Goals / Non-Goals

**Goals:**
- Add Python OpenTelemetry SDK and LlamaIndex instrumentation to the project.
- Automatically instrument LlamaIndex dispatchers to trace ReAct Agent workflow steps, tool executions, and LLM queries.
- Export traces to a local Arize Phoenix collector/UI instance for real-time visualization and debugging.

**Non-Goals:**
- Configuring production cloud-based tracing providers (e.g., Datadog, Honeycomb).
- Instrumenting Next.js frontend application code.

## Decisions

### 1. Instrumentation Framework
- **Choice**: Use `llama-index-instrumentation-opentelemetry` package to automatically instrument the LlamaIndex dispatcher.
- **Rationale**: It captures agent execution steps, tool call parameters, LLM prompt templates, and raw completions natively without requiring manual spans to be wrapped around every class or function.

### 2. Trace Exporter and Local UI
- **Choice**: Use `arize-phoenix` as the local collector and visualization dashboard.
- **Alternatives**:
  - *ConsoleExporter*: Simplest but hard to read complex multi-turn nested agent spans.
  - *Jaeger / Zipkin*: Requires running Docker containers, introducing heavy environment dependencies.
- **Rationale**: `arize-phoenix` is Python-native, launches a sleek local web UI on port 6006, integrates seamlessly with LlamaIndex OTel instrumentation, and requires zero external database setup.

## Risks / Trade-offs

- **[Risk]** Port 6006 (Phoenix default) might be in use on the developer's machine.
  - *Mitigation*: Fall back gracefully if the Phoenix collector cannot be initialized, printing a warning but allowing the FastAPI app to continue serving queries.
- **[Risk]** API Keys or credentials could be leaked into span metadata.
  - *Mitigation*: Ensure Confluence API tokens and OpenAI/LlamaCloud keys are not explicitly logged in span attributes.

## Why

Currently, the Phase 3 backend server uses the default chat engine settings for stateful query sessions. The default session memory is implicit and does not have explicitly defined limits or configuration settings, which can lead to context window overflow errors when long conversations are held or when the LLM token budget is exceeded. Explicitly configuring the `ChatMemoryBuffer` with defined token thresholds guarantees prompt size predictability and robustness against API errors under long-context execution.

## What Changes

*   **Explicit Session Memory Configuration**: Integrate LlamaIndex's `ChatMemoryBuffer` class explicitly into the session chat engine creation process inside the FastAPI server.
*   **Token-Limited Buffering**: Configure the memory buffer with an explicit token budget (e.g., `token_limit=3900`) to automatically prune and rotate historical messages, protecting the prompt context window.

## Capabilities

### New Capabilities

*(None)*

### Modified Capabilities
- `pdf-rag-pipeline`: Extend the grounded querying requirements to explicitly mandate token-bounded chat history buffers for session state management.

## Impact

*   **FastAPI Backend (`phase-3/app.py`)**: Modifies session instantiation logic inside the `/query` endpoint to construct and bind `ChatMemoryBuffer`.
*   **LlamaIndex API**: Imports `ChatMemoryBuffer` from `llama_index.core.memory`.

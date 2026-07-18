## Context

The Phase 3 backend FastAPI server exposes a POST `/query` endpoint that routes requests through a stateful LlamaIndex chat engine to retain context. Currently, the chat engine is created using default settings (`index.as_chat_engine(chat_mode="condense_question")`). This implicitly creates a rolling chat history buffer without explicit token limits. In long conversations, this can lead to context window inflation, increased latency, and potential API errors. 

## Goals / Non-Goals

**Goals:**
*   Explicitly configure the `ChatMemoryBuffer` class for each session.
*   Enforce a token limit (e.g., `token_limit=3900`) on the conversational memory buffer to bound context size.
*   Ensure thread-safe memory buffer creation per session ID in the FastAPI backend state store.

**Non-Goals:**
*   Implementing database-backed persistent session memory (e.g., Redis or SQL-based chat stores).
*   Modifying frontend settings or UI components.

## Decisions

### Decision 1: Explicit ChatMemoryBuffer with Token Limits
*   **Rationale**: Using `ChatMemoryBuffer.from_defaults(token_limit=3900)` ensures that if a conversation grows, the engine automatically discards the oldest messages once the threshold is exceeded. This keeps the prompt size predictable, maintains prompt budget safety, and prevents token window overflow errors on OpenAI's completion endpoint.
*   **Alternatives considered**:
    1.  *Default Implicit Memory*: Easiest, but doesn't allow explicit token capping, which is risky for long conversations.
    2.  *VectorMemory*: Stores past messages in a vector store for semantic recall. Rejected because it introduces unnecessary query latency and complexity for simple rolling chat scenarios.

## Risks / Trade-offs

*   **[Risk] Truncation of Deep History** → Under long chat sessions, users may lose context for messages sent very early in the conversation.
    *   *Mitigation*: Setting the limit to 3,900 tokens (approx. 3,000 words) provides a substantial history buffer for standard Q&A workflows while keeping context sizes safe.
*   **[Risk] In-Memory Wipes on Restart** → Since memory is stored in a dictionary in FastAPI app state, any redeployment or server sleep/restart resets active sessions.
    *   *Mitigation*: Acceptable trade-off for current scope as database persistence was deferred by the user.

## Why

Currently, both the Local RAG (`/query`) and Local Agentic RAG (`/agent-query`) systems are stateless. They only process the last user query in isolation, meaning the assistant has no awareness of previous turns in the same chat session. Introducing conversation memory enables users to ask follow-up questions and conduct natural, contextual multi-turn conversations.

## What Changes

- **FastAPI Backend (`phase-1/app.py` & `phase-1/step5.py`)**:
  - Update `POST /query` (Local RAG) to accept an optional `session_id` and load/update history using LangChain's `RunnableWithMessageHistory` and an in-memory dictionary.
  - Update `POST /agent-query` (Local Agentic RAG) to accept an optional `session_id` and execute a compiled LangGraph agent using `MemorySaver` as the state checkpointer.
- **Frontend Client Router (`generic-ai-client/src/app/api/chat/route.ts`)**:
  - Update the Next.js API chat route to extract the conversation ID (`chatId`) as the `session_id` and forward it in the request payload to the backend endpoints rather than discarding conversation history.

## Capabilities

### New Capabilities

*None*

### Modified Capabilities

- `rag-backend`: Expose a `session_id` parameter to store and retrieve past message context in-memory using LangChain's conversational retrieval abstractions.
- `react-agent-api`: Expose a `session_id` parameter and replace the custom Python ReAct loop with a checkpointed LangGraph agent (`MemorySaver`).
- `react-agent-ui`: Pass the frontend session/chat ID through the Next.js API route to the backend `/query` and `/agent-query` endpoints.

## Impact

- **Affected Code**: `phase-1/app.py`, `phase-1/step5.py`, `generic-ai-client/src/app/api/chat/route.ts`.
- **Dependencies**: LangChain and LangGraph dependencies are already installed in the virtual environment.
- **APIs**: Payload contracts for `/query` and `/agent-query` are extended with `session_id`.

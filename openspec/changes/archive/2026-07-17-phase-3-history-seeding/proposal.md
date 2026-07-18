## Why

When a user retrieves a conversation from local storage and sends a message, the server-side LlamaIndex PDF RAG session is typically uninitialized or expired on the FastAPI server. Because the frontend Next.js API route currently only forwards the latest query (`lastQuestion`) without the history retrieved from the browser, the backend agent loses the conversational context. 

Passing the retrieved query history during the first message of a session allows the backend to seed its memory buffer. For subsequent messages, the frontend can stop passing history and rely on the server-side session memory to optimize token usage and request sizes.

## What Changes

- **Frontend Client (`ChatWindow.tsx`)**: Implement client-side tracking of seeded sessions using a state mapping `sessionId` to `boolean`. Modify the transport layer to include the full `messages` array on the first message sent in a session (if history is present) and only send the last message on subsequent turns.
- **Next.js API Router (`route.ts`)**: Update the `llamaindex-pdf-rag` handler to extract conversational history from the `messages` list and pass it as a new `history` field to the Phase 3 backend.
- **Phase 3 Backend (`phase-3/app.py`)**: Update `QueryRequest` model to accept an optional `history` field (list of messages). If a session is being initialized for the first time and `history` is provided, pre-populate the `ChatMemoryBuffer` with the retrieved messages.

## Capabilities

### Modified Capabilities

- `react-agent-ui`: Update UI API transport routing to conditionally pass retrieved message history for the Phase 3 model.
- `pdf-rag-pipeline`: Update the Phase 3 API endpoint and chat engine initialization to accept and seed retrieved conversation history in the token-bounded session memory.

## Impact

- **Next.js Client**: `generic-ai-client/src/components/ChatWindow.tsx`
- **Next.js API Route**: `generic-ai-client/src/app/api/chat/route.ts`
- **FastAPI Backend**: `phase-3/app.py`

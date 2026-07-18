## Context

The Phase 3 PDF RAG pipeline relies on a stateful FastAPI server (`phase-3/app.py`) that maintains conversational context in-memory using LlamaIndex's `ChatMemoryBuffer`. When a user resumes a conversation retrieved from the browser's `localStorage` (via the React client `ChatWindow`), the server has no record of the previous chat session. Since the frontend Next.js API route (`/api/chat/route.ts`) currently only forwards the final user query (`lastQuestion`) to the FastAPI `/query` endpoint, the agent starts a blank session and loses all historical context.

## Goals / Non-Goals

**Goals:**
- Add a `history` field to the FastAPI `QueryRequest` model in Phase 3.
- Seed the `ChatMemoryBuffer` with retrieved history when creating a new session.
- Track seeded sessions in the React client and conditionally pass message history only on the first turn of a resumed conversation.
- Map and forward retrieved messages through `/api/chat/route.ts`.

**Non-Goals:**
- Seeding or modifying phase-1/2 RAG/Agent endpoints (`/agent-query` or `/query-orchestrate`).
- Persistent database storage of FastAPI sessions (keeping them in-memory as exists).

## Decisions

### 1. Client-Side Seeding State Tracking
- **Option A**: Send the full history in every request and let the server handle deduplication.
- **Option B (Chosen)**: Track seeded session IDs on the client using React state `Record<string, boolean>`. Modify the transport layer to clear history and only send the last user query if `isSeeded` is true.
- **Rationale**: Option B significantly reduces payload sizes, network latency, and token consumption for all turns after the initial connection.

### 2. FastAPI Session Initialization Check
- **Implementation**: The backend will only parse `history` and load it into the `ChatMemoryBuffer` when the `session_id` is first created in the `chat_sessions` dictionary.
- **Rationale**: Prevents accidental duplication of messages if the frontend client re-sends history.

## Risks / Trade-offs

- **[Risk]** Server restarts or session TTL expires while client remains open.
  - **Mitigation**: The client will send only the latest message, resulting in a lost context turn. However, a manual page refresh resets the client's React state and triggers a full seed on the next message. This is an acceptable trade-off for a local developer environment.

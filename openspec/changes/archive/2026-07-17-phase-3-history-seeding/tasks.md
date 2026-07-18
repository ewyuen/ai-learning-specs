## 1. Backend Implementation

- [x] 1.1 Update `QueryRequest` model in `phase-3/app.py` to accept an optional `history` field as `list[dict] | None = None`.
- [x] 1.2 Update the `/query` endpoint handler in `phase-3/app.py` to seed `ChatMemoryBuffer` with the provided `history` (mapped to `ChatMessage` objects) when a new chat session is created.

## 2. API Route Implementation

- [x] 2.1 Update `generic-ai-client/src/app/api/chat/route.ts` to convert `messages` to a structured list of role/content pairs and forward it to the Phase 3 backend `/query` endpoint when the model is `llamaindex-pdf-rag`.

## 3. Frontend Client Implementation

- [x] 3.1 Implement client-side `seededSessions` tracking in `generic-ai-client/src/components/ChatWindow.tsx` using a React state dictionary.
- [x] 3.2 Update `customFetch` in `ChatWindow.tsx` to conditionally truncate the `messages` array in the request body to just the last message if the session has already been seeded, and mark the session as seeded on the first message.

## 4. Testing & Documentation

- [x] 4.1 Create BDD feature file `phase-3/tests/features/history_seeding.feature` specifying scenarios for history seeding.
- [x] 4.2 Create BDD step definitions in `phase-3/tests/step_defs/test_history_seeding.py` to verify backend memory initialization.
- [x] 4.3 Run `pytest` on the newly created BDD tests to verify correctness.
- [x] 4.4 Verify and update `phase-3/README.md` if any setup, execution, or test instructions have changed.
- [x] 4.5 Perform manual verification of the Next.js frontend with `LlamaIndex PDF RAG` selected, verifying that history is sent only on the first turn of a resumed conversation and omitted subsequently `[Human Verification]`.

## MODIFIED Requirements

### Requirement: Streamed ReAct Agent Routing
The Next.js API route `/api/chat` SHALL intercept chat requests where the model is `local-react-agent`, `local-rag`, or `llamaindex-pdf-rag`, extract the unique conversation ID (`chatId`) as the `session_id`, forward the question, `session_id`, and conditionally the retrieved chat history to the respective FastAPI backend endpoints (`/agent-query`, `/query`, or the Phase 3 `/query` endpoint), and stream the response back to the UI.

#### Scenario: Sending query to LlamaIndex PDF RAG
- **WHEN** the user submits a message with the "LlamaIndex PDF RAG" model selected
- **THEN** the API router forwards the query to the Phase 3 backend endpoint along with client-supplied API credentials and streams the response text chunk-by-chunk along with source document references.

#### Scenario: Sending query to LlamaIndex PDF RAG with session initialization history
- **WHEN** the user submits a message to start or resume a conversation with the "LlamaIndex PDF RAG" model selected, and it is the first turn in the current UI session
- **THEN** the API router forwards the retrieved query history alongside the new question to the backend to seed the session's conversational memory.

## MODIFIED Requirements

### Requirement: Streamed ReAct Agent Routing
The Next.js API route `/api/chat` SHALL intercept chat requests where the model is `local-react-agent` or `local-rag`, extract the unique conversation ID (`chatId`) as the `session_id`, forward the question and `session_id` to the respective FastAPI backend endpoints (`/agent-query` or `/query`), and stream the response back to the UI.

#### Scenario: Sending query to the agent with session ID
- **WHEN** the user submits a message with the "Local ReAct Agent (MCP)" or "Local RAG" model selected in a chat session
- **THEN** the API router forwards the question along with the `session_id` to the FastAPI backend and streams the response back to the UI.

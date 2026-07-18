## MODIFIED Requirements

### Requirement: UI Model Option for ReAct Agent
The Next.js user interface SHALL display a model option named "Local ReAct Agent (MCP)" in the model selector dropdown to let users switch to the ReAct agent, and an option named "LlamaIndex PDF RAG" to let users switch to the Phase 3 PDF RAG.

#### Scenario: Selector lists ReAct agent and LlamaIndex PDF RAG
- **WHEN** the user opens the model selector dropdown
- **THEN** it displays "Local ReAct Agent (MCP)" and "LlamaIndex PDF RAG" as options.

### Requirement: Model Configuration Check
The UI SHALL validate that the OpenAI API key is configured (either on the server or in the client settings) before marking the "Local ReAct Agent (MCP)" option as configured, and that BOTH the OpenAI API key and LlamaCloud API key are configured (either on the server or in the client settings) before marking the "LlamaIndex PDF RAG" option as configured.

#### Scenario: Key missing indicator for ReAct Agent
- **WHEN** the OpenAI API key is not configured in settings and the server does not have it set
- **THEN** the model option indicator for "Local ReAct Agent (MCP)" displays that the key is missing.

#### Scenario: Key missing indicator for LlamaIndex PDF RAG
- **WHEN** either the OpenAI API key or the LlamaCloud API key is not configured in settings and the server does not have it set
- **THEN** the model option indicator for "LlamaIndex PDF RAG" displays that the key is missing.

### Requirement: Streamed ReAct Agent Routing
The Next.js API route `/api/chat` SHALL intercept chat requests where the model is `local-react-agent`, `local-rag`, or `llamaindex-pdf-rag`, extract the unique conversation ID (`chatId`) as the `session_id`, forward the question and `session_id` to the respective FastAPI backend endpoints (`/agent-query`, `/query`, or the Phase 3 `/query` endpoint), and stream the response back to the UI.

#### Scenario: Sending query to LlamaIndex PDF RAG
- **WHEN** the user submits a message with the "LlamaIndex PDF RAG" model selected
- **THEN** the API router forwards the query to the Phase 3 backend endpoint along with client-supplied API credentials and streams the response text chunk-by-chunk along with source document references.

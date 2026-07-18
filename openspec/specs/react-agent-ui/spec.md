# react-agent-ui Specification

## Purpose
The purpose of the ReAct agent UI is to integrate the React agent option in the client model selector and stream responses from the API backend router with conversation session tracking.
## Requirements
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
The Next.js API route `/api/chat` SHALL intercept chat requests where the model is `local-react-agent`, `local-rag`, or `llamaindex-pdf-rag`, extract the unique conversation ID (`chatId`) as the `session_id`, forward the question, `session_id`, and conditionally the retrieved chat history to the respective FastAPI backend endpoints (`/agent-query`, `/query`, or the Phase 3 `/query` endpoint), and stream the response back to the UI.

#### Scenario: Sending query to LlamaIndex PDF RAG
- **WHEN** the user submits a message with the "LlamaIndex PDF RAG" model selected
- **THEN** the API router forwards the query to the Phase 3 backend endpoint along with client-supplied API credentials and streams the response text chunk-by-chunk along with source document references.

#### Scenario: Sending query to LlamaIndex PDF RAG with session initialization history
- **WHEN** the user submits a message to start or resume a conversation with the "LlamaIndex PDF RAG" model selected, and it is the first turn in the current UI session
- **THEN** the API router forwards the retrieved query history alongside the new question to the backend to seed the session's conversational memory.


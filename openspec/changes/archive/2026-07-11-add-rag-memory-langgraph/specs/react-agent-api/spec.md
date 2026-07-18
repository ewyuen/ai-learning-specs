## MODIFIED Requirements

### Requirement: FastAPI `/agent-query` Endpoint
The FastAPI system SHALL expose a `POST /agent-query` endpoint that accepts a JSON payload with a question, an optional `session_id` (thread ID), and an optional OpenAI API key, executes a checkpointed LangGraph ReAct reasoning agent loop with access to both RAG policies and MCP organization tools, and returns the final response.

#### Scenario: Submitting a cross-domain query with LangGraph memory
- **WHEN** a client POSTs a query to `/agent-query` with a question and `session_id`
- **THEN** the server runs a checkpointed LangGraph agent, fetches/saves state checkpoint via `MemorySaver` using `session_id`, executes required tool calls (RAG/MCP), and returns `{"answer": "<the correct response>"}`.

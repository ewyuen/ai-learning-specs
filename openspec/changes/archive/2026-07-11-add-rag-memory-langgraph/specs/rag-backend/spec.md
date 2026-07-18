## MODIFIED Requirements

### Requirement: FastAPI query endpoint
The system SHALL expose a FastAPI endpoint at `POST /query` that performs similarity search over the vector database and generates a grounded response. The request model SHALL accept an optional `session_id` to store and retrieve conversation history in-memory using LangChain's `RunnableWithMessageHistory`.

#### Scenario: Successful grounded query with session memory
- **WHEN** a client POSTs a query to `/query` with a question and a unique `session_id`
- **THEN** the system retrieves matching chunks based on history-aware query reformulation, invokes the LLM using the retrieved context and history, updates the session's history, and returns the grounded answer and sources.

## MODIFIED Requirements

### Requirement: Grounded similarity querying
The system SHALL retrieve relevant PDF chunks for a user query and invoke the LLM to generate an answer grounded strictly in the retrieved context, using a token-bounded session memory buffer to maintain stateful chat histories.

#### Scenario: Submitting a search query
- **WHEN** a client submits a question to the pipeline
- **THEN** the system retrieves the top-K relevant chunks from LlamaCloud, constructs a grounded prompt, and returns the response with source references.

#### Scenario: Submitting a query with session state and token-bounded buffer
- **WHEN** a client submits a message in an existing session ID
- **THEN** the system retrieves or instantiates a stateful chat engine configured with an explicit token-bounded `ChatMemoryBuffer` to limit rolling conversational context and generates the answer grounded in retrieved chunks.

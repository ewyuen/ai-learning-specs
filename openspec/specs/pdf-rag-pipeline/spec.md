# pdf-rag-pipeline Specification

## Purpose
TBD - created by archiving change phase-3-llamaindex-rag. Update Purpose after archive.
## Requirements
### Requirement: PDF document ingestion via LlamaCloud
The system SHALL support parsing and indexing PDF documents using LlamaCloud, sending them to the cloud index service, and generating remote nodes and embeddings.

#### Scenario: Ingesting a PDF file to LlamaCloud
- **WHEN** the ingestion pipeline is executed and a new PDF file is present in the document directory
- **THEN** the system uploads the document to LlamaCloud, which parses, chunks, and adds the document nodes to the remote vector index.

### Requirement: Layout-aware text chunking
The system SHALL split the ingested markdown text using a structure-preserving node parser that respects section boundaries, lists, and tables.

#### Scenario: Chunking documents with tables and headers
- **WHEN** a markdown representation containing tables and headers is parsed in LlamaCloud
- **THEN** the parser produces text chunks (Nodes) that maintain the complete structure of tables and do not split them across arbitrary character boundaries.

### Requirement: Cloud-managed index retrieval
The system SHALL connect to a managed vector index in LlamaCloud. On subsequent runs, it SHALL connect to the pre-indexed data directly from LlamaCloud to save parsing time and API costs.

#### Scenario: Connecting to existing cloud index
- **WHEN** the system is initialized and the LlamaCloud index exists in LlamaCloud under the configured project and index name
- **THEN** it retrieves the index remotely and bypasses the local PDF parsing and cloud upload steps.

### Requirement: Grounded similarity querying
The system SHALL retrieve relevant PDF chunks for a user query and invoke the LLM to generate an answer grounded strictly in the retrieved context, using a token-bounded session memory buffer to maintain stateful chat histories.

#### Scenario: Submitting a search query
- **WHEN** a client submits a question to the pipeline
- **THEN** the system retrieves the top-K relevant chunks from LlamaCloud, constructs a grounded prompt, and returns the response with source references.

#### Scenario: Submitting a query with session state and token-bounded buffer
- **WHEN** a client submits a message in an existing session ID
- **THEN** the system retrieves or instantiates a stateful chat engine configured with an explicit token-bounded `ChatMemoryBuffer` to limit rolling conversational context and generates the answer grounded in retrieved chunks.

#### Scenario: Submitting a query with session initialization history
- **WHEN** a client submits a query with a session ID and non-empty history of past messages, and the session is being initialized on the server
- **THEN** the system pre-populates the `ChatMemoryBuffer` with the past messages before executing the query.

### Requirement: Automated RAG evaluation
The system SHALL support run-time evaluation of RAG results using both document-source retrieval matching and LLM-based faithfulness and relevancy scoring.

#### Scenario: Running retrieval evaluation
- **WHEN** the user runs the evaluation pipeline
- **THEN** the system executes queries against the vector database, compares the retrieved nodes' source file names against expected file names, and outputs the retrieval precision percentage.

#### Scenario: Running response quality evaluation
- **WHEN** the user runs the evaluation pipeline
- **THEN** the system runs the query engine, evaluates the generated answers using LlamaIndex's FaithfulnessEvaluator and RelevancyEvaluator, and prints passing scores for accuracy validation.


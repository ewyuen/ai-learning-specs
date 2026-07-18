# confluence-chat-sync Specification

## Purpose
TBD - created by archiving change confluence-sync-tools-refactor. Update Purpose after archive.
## Requirements
### Requirement: Agentic Confluence Sync Tool
The system SHALL expose an in-process tool named `sync_confluence` to the agent. This tool SHALL accept optional arguments `space_key` and `parent_id`, retrieve credentials securely via thread-safe/async-safe request context, and trigger Confluence document synchronization to the managed LlamaCloud Index.

#### Scenario: Agent calls Confluence sync tool for a space
- **WHEN** the agent invokes the `sync_confluence` tool with a `space_key`
- **THEN** the system runs the sync process for that space and returns the sync report

#### Scenario: Agent calls Confluence sync tool for a page sub-tree
- **WHEN** the agent invokes the `sync_confluence` tool with a `parent_id`
- **THEN** the system runs the sync process recursively for that page and its children and returns the sync report

### Requirement: Agentic Local Sync Tool
The system SHALL expose an in-process tool named `sync_local_docs` to the agent. This tool SHALL accept an optional `folder` argument and trigger local PDF synchronization to the managed LlamaCloud Index.

#### Scenario: Agent calls local sync tool
- **WHEN** the agent invokes the `sync_local_docs` tool
- **THEN** the system runs the local PDF sync process and returns the sync report

### Requirement: ReAct Agent Integration
The system SHALL replace the simple `condense_plus_context` chat engine with a ReAct agent loop that includes the sync tools, executing reasoning turns to fulfill user requests.

#### Scenario: Natural language request to sync Confluence
- **WHEN** a user asks to sync Confluence
- **THEN** the ReAct agent executes a tool call to `sync_confluence` and returns the sync report

### Requirement: Behavior-Driven Development Verification
The system SHALL define and execute BDD test scenarios using Gherkin feature files and `pytest-bdd` to verify that the agent correctly parses queries and executes sync tools.

#### Scenario: Executing BDD tests for sync functionality
- **WHEN** the developer runs pytest on the BDD test folder
- **THEN** the test suite parses the Gherkin feature definitions, matches them to step functions, and reports successful validations

### Requirement: Chat Command Ingestion Trigger
The system SHALL parse user chat inputs to detect synchronization command directives for Confluence (`sync confluence` or `/sync confluence`) and local documents. When a command is matched, the system SHALL bypass the standard LLM conversational query path and execute the sync worker inline, returning the synchronization report in the chat response.

#### Scenario: Triggering space-wide Confluence sync in chat
- **WHEN** the user sends a query matching "sync confluence" or "/sync confluence"
- **THEN** the system fetches all pages from the configured Space, syncs them to LlamaCloud, and returns a markdown sync report

#### Scenario: Triggering folder-scoped Confluence sync in chat
- **WHEN** the user sends a query matching "sync confluence parent=12345"
- **THEN** the system fetches only page 12345 and its descendant pages, syncs them to LlamaCloud, and returns a markdown sync report

### Requirement: Incremental Confluence Ingestion
The system SHALL pull pages from Confluence Cloud and sync them to the single LlamaCloud Index utilizing LlamaCloud's native content-hash matching to prevent re-embedding unchanged documents.

#### Scenario: Ingesting new and modified Confluence documents
- **WHEN** the sync is executed and new or updated pages exist in the space or folder hierarchy
- **THEN** the system updates or inserts only the modified/new documents, while unchanged documents are skipped

### Requirement: Clean Purge Reconciliation
The system SHALL identify and delete documents from the LlamaCloud index that have been removed from Confluence within the active sync scope, without affecting documents belonging to other sync scopes or local sources.

#### Scenario: Deleting a page in Confluence
- **WHEN** a folder-scoped sync is run and a document previously indexed in that folder no longer exists in Confluence
- **THEN** the system deletes the document from LlamaCloud, leaving documents from other parent folders and local PDF files untouched


## ADDED Requirements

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

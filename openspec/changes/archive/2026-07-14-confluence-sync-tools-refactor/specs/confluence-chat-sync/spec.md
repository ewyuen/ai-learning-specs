## ADDED Requirements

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

## REMOVED Requirements

### Requirement: Chat Command Ingestion Trigger
**Reason**: The hardcoded command interceptor is replaced by a ReAct agent with explicit tools.
**Migration**: Query the ReAct agent using natural language, and it will invoke the `sync_confluence` or `sync_local_docs` tools as needed.

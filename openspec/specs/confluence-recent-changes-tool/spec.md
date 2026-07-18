# confluence-recent-changes-tool Specification

## Purpose
TBD - created by archiving change confluence-recent-changes-tool. Update Purpose after archive.
## Requirements
### Requirement: Recent Confluence Changes Tool
The system SHALL expose an in-process tool named `get_recent_confluence_changes` to the agent. This tool SHALL accept an optional `days` argument (defaulting to 7) and query the Confluence API (using request-level credentials from context) to identify pages modified in that period. For each page, the tool SHALL return the page title, page URL (formatted correctly as a clickable link with the `/wiki` prefix), editor displayName, editor email, last modification timestamp, version number, and a textual difference/change summary comparison.

#### Scenario: Agent calls recent changes tool
- **WHEN** the agent invokes the `get_recent_confluence_changes` tool with `days` set to 7
- **THEN** the system executes a live CQL query and returns a markdown summary report of recent page modifications with valid page URLs including the `/wiki` prefix

### Requirement: Agentic Confluence Diff Capability
The system SHALL support retrieving historical versions of pages to compute a text diff/summary of what was changed when requested by the agent.

#### Scenario: Fetching and summarizing diff between two page versions
- **WHEN** the system identifies that a page has been modified
- **THEN** it fetches the current page HTML and the previous version's HTML, computes a textual difference/diff report, and includes this diff summary in the tool output

### Requirement: ReAct Agent Query Integration
The system SHALL integrate the `get_recent_confluence_changes` tool into the agent loop and prompt the agent to use this tool when answering queries about recent updates, edits, or editors.

#### Scenario: Natural language request to list recent changes
- **WHEN** a user asks "what documents have been updated in the last 7 days and by whom?"
- **THEN** the ReAct agent executes a tool call to `get_recent_confluence_changes` and summarizes the results for the user

### Requirement: Date and Time Context Tool
The system SHALL expose an in-process tool named `get_current_datetime` to the agent. This tool SHALL take no arguments and return the current ISO-formatted date and time on the host machine.

#### Scenario: Agent requests current date and time
- **WHEN** the agent invokes the `get_current_datetime` tool
- **THEN** the system returns a string containing the current date and time

### Requirement: Auto-Ingestion of Unsynced Pages
The system SHALL automatically upsert/refresh any recently modified or newly created Confluence pages retrieved during the tool execution into the managed LlamaCloud Index if their content hash has changed or they are not yet present in the index.

#### Scenario: Auto-ingesting unsynced pages on recent changes query
- **WHEN** the recent changes tool identifies newly modified pages
- **THEN** it triggers LlamaCloud Index document refresh for these pages and logs the count of successfully updated pages in the report


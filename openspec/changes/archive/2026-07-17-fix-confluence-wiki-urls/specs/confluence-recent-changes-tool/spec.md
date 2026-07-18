## MODIFIED Requirements

### Requirement: Recent Confluence Changes Tool
The system SHALL expose an in-process tool named `get_recent_confluence_changes` to the agent. This tool SHALL accept an optional `days` argument (defaulting to 7) and query the Confluence API (using request-level credentials from context) to identify pages modified in that period. For each page, the tool SHALL return the page title, page URL (formatted correctly as a clickable link with the `/wiki` prefix), editor displayName, editor email, last modification timestamp, version number, and a textual difference/change summary comparison.

#### Scenario: Agent calls recent changes tool
- **WHEN** the agent invokes the `get_recent_confluence_changes` tool with `days` set to 7
- **THEN** the system executes a live CQL query and returns a markdown summary report of recent page modifications with valid page URLs including the `/wiki` prefix

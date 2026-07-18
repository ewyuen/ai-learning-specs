## ADDED Requirements

### Requirement: Multi-file output execution
The Multi-Agent Orchestrator SHALL support planning and generating multiple files during execution, returning a filename-to-code mapping and streaming progress for individual files via SSE.

#### Scenario: Orchestration execution with multiple files
- **WHEN** the supervisor plans and coder generates multiple files (e.g. `App.tsx` and `types.ts`)
- **THEN** the system streams `file-written` events for each file and includes the full file manifest mapping in the final `artifact-ready` SSE event.

### Requirement: File tree explorer UI
The Next.js application SHALL display a file tree explorer panel in the workspace to allow users to navigate and inspect all generated files.

#### Scenario: Navigating generated files
- **WHEN** a multi-file project is generated or selected
- **THEN** the sidebar displays a file hierarchy, and clicking a file opens its contents with read-only syntax highlighting in the viewer.

### Requirement: Component library import/export
The Next.js application SHALL support importing and exporting the saved component library to and from JSON files.

#### Scenario: Exporting the component library
- **WHEN** the user clicks the "Export Library" button
- **THEN** the system serializes all library components and triggers a browser download for a JSON file.

#### Scenario: Importing a valid component library
- **WHEN** the user selects a valid JSON file via the "Import Library" dialog
- **THEN** the system parses, validates, and merges the components into local storage, avoiding duplicates.

## MODIFIED Requirements

### Requirement: Sandbox component saving
The Next.js application SHALL provide a "Save to Library" interface in the Preview Sandbox header that allows saving the active generated React code and HSL design style tokens.

#### Scenario: Saving a generated component
- **WHEN** the user clicks the "Save to Library" button in the Sandbox header, enters a name, and confirms
- **THEN** the system stores the generated files manifest (filename-to-code mapping) and HSL design style tokens securely in browser local storage and updates the component library list.

### Requirement: Loading saved component into sandbox preview
The Next.js application SHALL load the React code and HSL design style variables of a saved component into the active Preview Sandbox when a user clicks on it.

#### Scenario: Selecting a component from the library
- **WHEN** the user selects a component from the library drawer list
- **THEN** the system loads the saved files manifest and custom HSL styling tokens, rendering the primary file in the sandbox preview iframe.

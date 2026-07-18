## ADDED Requirements

### Requirement: Sandbox component saving
The Next.js application SHALL provide a "Save to Library" interface in the Preview Sandbox header that allows saving the active generated React code and HSL design style tokens.

#### Scenario: Saving a generated component
- **WHEN** the user clicks the "Save to Library" button in the Sandbox header, enters a name, and confirms
- **THEN** the system stores the React code and HSL design style tokens securely in browser local storage and updates the component library list.

### Requirement: Component library management drawer
The Next.js application SHALL provide a library management drawer or panel in the Orchestrator Workspace showing all saved components, allowing the user to search, rename, and delete them.

#### Scenario: Renaming a saved component
- **WHEN** the user edits the name of a saved component inside the library drawer and confirms
- **THEN** the system updates the component name in local storage and refreshes the list.

#### Scenario: Deleting a saved component
- **WHEN** the user clicks the delete button on a saved component and confirms
- **THEN** the system removes the component from local storage and updates the list.

### Requirement: Loading saved component into sandbox preview
The Next.js application SHALL load the React code and HSL design style variables of a saved component into the active Preview Sandbox when a user clicks on it.

#### Scenario: Selecting a component from the library
- **WHEN** the user selects a component from the library drawer list
- **THEN** the system loads the React component and applies its custom HSL styling tokens directly to the sandbox preview iframe.

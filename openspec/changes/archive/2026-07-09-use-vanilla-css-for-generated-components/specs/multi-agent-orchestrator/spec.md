## MODIFIED Requirements

### Requirement: Sandbox component saving
The Next.js application SHALL provide a "Save to Library" interface in the Preview Sandbox header that allows saving the active generated React code and vanilla CSS style assets.

#### Scenario: Saving a generated component
- **WHEN** the user clicks the "Save to Library" button in the Sandbox header, enters a name, and confirms
- **THEN** the system stores the generated files manifest, including the component code and CSS files, securely in browser local storage and updates the component library list.

### Requirement: Loading saved component into sandbox preview
The Next.js application SHALL load the React code and vanilla CSS style assets of a saved component into the active Preview Sandbox when a user clicks on it.

#### Scenario: Selecting a component from the library
- **WHEN** the user selects a component from the library drawer list
- **THEN** the system loads the saved files manifest and associated CSS assets, rendering the primary file in the sandbox preview iframe.
# project-templates Specification

## Purpose
TBD - created by archiving change frontier2-multi-file-projects. Update Purpose after archive.
## Requirements
### Requirement: Project template selection
The Next.js client application SHALL provide a project template selector dropdown in the generation prompt area allowing the user to select the target project scaffold.

#### Scenario: Displaying templates
- **WHEN** the user focuses the template selector dropdown
- **THEN** the system displays templates: "Single Component (Default)", "Next.js Page", "Vite React", and "Vanilla HTML".

### Requirement: Project template generation
The backend FastAPI server SHALL utilize the selected template to scaffold the plan and configure the Coder agent's instructions and system prompts to produce files matching the template structure.

#### Scenario: Generating Vite React scaffold
- **WHEN** the user selects the "Vite React" template and submits a prompt
- **THEN** the backend instructs the Coder agent to generate files like `src/App.tsx`, `src/components/*.tsx`, and `src/index.css` and includes relevant vite/react dependencies.


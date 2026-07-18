## MODIFIED Requirements

### Requirement: Template definitions limited to supported render targets
The `phase-2/templates.py` TEMPLATES dict SHALL contain only the `single-component` and `vanilla-html` entries. The `vite-react` and `nextjs-page` template definitions SHALL be removed.

#### Scenario: Single Component template remains
- **WHEN** the `TEMPLATES` dict is loaded
- **THEN** the `single-component` entry exists with `uses_tailwind: false` and coder instructions requiring vanilla CSS

#### Scenario: Vanilla HTML template remains
- **WHEN** the `TEMPLATES` dict is loaded
- **THEN** the `vanilla-html` entry exists

#### Scenario: Vite React template is removed
- **WHEN** the `TEMPLATES` dict is loaded
- **THEN** there is no `vite-react` key in the dict

#### Scenario: Next.js Page template is removed
- **WHEN** the `TEMPLATES` dict is loaded
- **THEN** there is no `nextjs-page` key in the dict

### Requirement: Template selector UI reflects available options
The `generic-ai-client` template selector SHALL display only `single-component` and `vanilla-html` as options.

#### Scenario: Template dropdown shows limited options
- **WHEN** a user opens the template selector in the chat input
- **THEN** only "Single Component" and "Vanilla HTML/CSS/JS" options are visible
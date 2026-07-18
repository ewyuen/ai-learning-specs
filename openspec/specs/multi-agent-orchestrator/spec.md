# multi-agent-orchestrator Specification

## Purpose
TBD - created by archiving change five-day-rag-orchestration. Update Purpose after archive.
## Requirements
### Requirement: Model selector and client keys
The Next.js application (generic-ai-client) SHALL provide a model selector dropdown (supporting OpenAI, Anthropic, and Google Gemini models) and a Settings UI to manage API keys, storing credentials securely in browser local storage.

#### Scenario: Selecting a model provider
- **WHEN** the user selects a model from the selector dropdown
- **THEN** the system updates the chat context and utilizes the corresponding model and credentials for streaming chat completions.

### Requirement: Model selector dropdown splitting
The Next.js client model selector SHALL display two separate options: "Multi-Agent Orchestrator (Programmatic)" and "Multi-Agent Orchestrator (Agentic / LLM)".

#### Scenario: Displaying options in the menu
- **WHEN** the user clicks the model selection dropdown in the sidebar
- **THEN** both the Programmatic and Agentic Multi-Agent Orchestrator options are visible and selectable.

### Requirement: Local RAG query routing
The Next.js chat API router SHALL intercept messages intended for the `local-rag` model and forward them to the FastAPI server at `/query`, displaying the results with a rendered list of sources.

#### Scenario: Querying local corpus
- **WHEN** the user selects the Local RAG model and asks a policy question
- **THEN** the application queries the FastAPI server and displays the answer with a formatted "Sources" block showing document names and previews.

### Requirement: Execution pathway toggling
The backend API server SHALL execute either the original linear sequential agent flow or the supervisor LLM routing flow depending on the requested `orchestrator_type` parameter.

#### Scenario: Programmatic pathway routing
- **WHEN** the API receives a request with `orchestrator_type` set to "programmatic"
- **THEN** the backend bypasses the supervisor analysis phase and executes Planner, Designer, and Coder in sequential order.

#### Scenario: Agentic pathway routing
- **WHEN** the API receives a request with `orchestrator_type` set to "agentic"
- **THEN** the backend executes the Supervisor Agent to dynamically analyze, schedule, and compile tasks.

### Requirement: Interactive multi-agent orchestration loop
The Next.js application and backend FastAPI server SHALL support an interactive multi-agent orchestration loop that delegates complex tasks by calling a Planner agent to generate sequential or parallel execution phases, then executing them using Coder or Designer sub-agents.

#### Scenario: Running orchestrator workflow
- **WHEN** the user selects Orchestration mode and inputs a development prompt
- **THEN** the system generates an execution plan, lists the parallel and sequential phases, and executes tasks using Coder or Designer sub-agents.

### Requirement: Orchestration progress and coordination UI
The Next.js application SHALL provide an Orchestrator Workspace UI that visualizes the progress and coordination of the multi-agent system, contains an Agent Graph, an Interactive Timeline, a Console View, and a Preview Sandbox, and uses the full available width of the main content area on desktop.

#### Scenario: Visualizing execution progress
- **WHEN** the orchestrator loop runs
- **THEN** the Agent Graph shows active sub-agents and communication flows, the timeline checks off completed tasks, the console streams live thought logs, and the preview sandbox displays the final synthesized page.

#### Scenario: Filling the available workspace width
- **WHEN** the Orchestrator Workspace is rendered in the main chat area on a wide desktop viewport
- **THEN** the workspace stretches to the full available horizontal space and the timeline, console, and preview panels expand with the container instead of remaining capped by a centered fixed-width column.

### Requirement: Sandbox component saving
The Next.js application SHALL provide a "Save to Library" interface in the Preview Sandbox header that allows saving the active generated React code and vanilla CSS style assets.

#### Scenario: Saving a generated component
- **WHEN** the user clicks the "Save to Library" button in the Sandbox header, enters a name, and confirms
- **THEN** the system stores the generated files manifest, including the component code and vanilla CSS-only style files, securely in browser local storage and updates the component library list.

### Requirement: Component library management drawer
The Next.js application SHALL provide a library management drawer or panel in the Orchestrator Workspace showing all saved components, allowing the user to search, rename, and delete them.

#### Scenario: Renaming a saved component
- **WHEN** the user edits the name of a saved component inside the library drawer and confirms
- **THEN** the system updates the component name in local storage and refreshes the list.

#### Scenario: Deleting a saved component
- **WHEN** the user clicks the delete button on a saved component and confirms
- **THEN** the system removes the component from local storage and updates the list.

### Requirement: Loading saved component into sandbox preview
The Next.js application SHALL load the React code and vanilla CSS style assets of a saved component into the active Preview Sandbox when a user clicks on it.

#### Scenario: Selecting a component from the library
- **WHEN** the user selects a component from the library drawer list
- **THEN** the system loads the saved files manifest and associated vanilla CSS style assets, rendering the primary file in the sandbox preview iframe.

### Requirement: Dynamic agent skill loader
The FastAPI server agent wrappers SHALL dynamically load system instructions and constraints from `.agents/skills/<agent-name>/SKILL.md` at runtime.

#### Scenario: Loading a skill configuration
- **WHEN** the Planner agent is initialized and runs a planning task
- **THEN** the backend reads `.agents/skills/planner/SKILL.md` and appends its behavioral constraints to the system prompt.

### Requirement: YAML frontmatter parsing
The FastAPI server agent wrappers SHALL parse and remove YAML metadata blocks from loaded skill configurations to cleanse system prompts before sending them to the LLM.

#### Scenario: Extracting markdown instructions
- **WHEN** the backend loads a `SKILL.md` file containing a YAML frontmatter header
- **THEN** the parser extracts only the raw markdown body and strips the metadata headers before querying the LLM.

### Requirement: Supervisor routing logic
The system SHALL invoke the Orchestrator LLM with instructions from `.agents/skills/orchestrator/SKILL.md` to analyze the user prompt and dynamically schedule the required agent phases.

#### Scenario: Routing with agent bypass
- **WHEN** the user prompt asks to only modify styles and color coordinates
- **THEN** the supervisor bypasses the Planner and Coder phases and routes only to the Designer.

### Requirement: Parallel specialist invocation
The system SHALL execute multiple specialist agent instances concurrently when their assigned tasks target distinct, non-overlapping files.

#### Scenario: Executing parallel tasks
- **WHEN** the plan contains two tasks targeting separate files (e.g. a Header and a Sidebar component)
- **THEN** the orchestrator spawns and executes two Coder agent threads simultaneously.

### Requirement: Agent skill instructions enforce vanilla CSS only
The FastAPI server agent wrappers (Planner, Designer, Coder) SHALL load skill instructions that explicitly require vanilla CSS output and prohibit Tailwind, Bootstrap, styled-components, Emotion, and other CSS frameworks.

#### Scenario: Loading vanilla CSS skill instruction
- **WHEN** a Coder agent is initialized and loads its skill instruction from `.agents/skills/coder/SKILL.md`
- **THEN** the loaded instructions include explicit text prohibiting non-vanilla CSS frameworks (e.g., "Do NOT use Tailwind, Bootstrap, styled-components, Emotion, or any CSS utility library")

#### Scenario: Designer token generation follows vanilla CSS rules
- **WHEN** the Designer agent loads skill instructions from `.agents/skills/designer/SKILL.md`
- **THEN** the instructions specify that design tokens must use only vanilla CSS custom properties and HSL colors

#### Scenario: Planner task generation includes vanilla CSS language
- **WHEN** the Planner agent loads skill instructions from `.agents/skills/planner/SKILL.md`
- **THEN** the task descriptions explicitly reference "vanilla CSS" or "plain CSS" and do not suggest utility-class frameworks

### Requirement: Generated component styling uses vanilla CSS exclusively
All components generated by the Multi-Agent Orchestrator (whether through Programmatic or Agentic pathways) SHALL produce CSS files containing only vanilla CSS selectors, properties, and custom property references. No Tailwind classes, styled-components, Emotion, or other CSS frameworks SHALL appear in generated output.

#### Scenario: Coder generates vanilla CSS only
- **WHEN** the Coder agent produces a component file and its associated stylesheet
- **THEN** the generated `.css` file contains only vanilla CSS (no utility class names, CSS-in-JS syntax, or framework-specific imports)

#### Scenario: Designer-provided tokens are CSS custom properties
- **WHEN** the Designer agent provides styling tokens to the Coder
- **THEN** all colors, spacing, and typography values are formatted as CSS custom properties (e.g., `--color-primary: hsl(...)`) for the Coder to consume

#### Scenario: Sandbox preview renders vanilla CSS components
- **WHEN** a multi-agent-generated component is loaded into the Preview Sandbox iframe
- **THEN** it renders correctly using only vanilla CSS and no external CSS framework dependencies (CDNs, imports, class name utilities)

### Requirement: Compilation-driven self-healing
The system SHALL test compile the synthesized code and automatically invoke the Coder to self-heal when compilation fails.

#### Scenario: Recovering from compiler failure
- **WHEN** the synthesized React component fails the Babel compiling gate
- **THEN** the orchestrator extracts the compiler error stack trace and automatically re-triggers the Coder agent to debug and repair the code.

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

### Requirement: Template definitions limited to supported render targets
The `phase-2/templates.py` TEMPLATES dict SHALL contain only the `single-component` and `vanilla-html` entries. The `vite-react` and `nextjs-page` template definitions SHALL be removed.

#### Scenario: Single Component template remains
- **WHEN** the `TEMPLATES` dict is loaded
- **THEN** the `single-component` entry exists with coder instructions requiring vanilla CSS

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


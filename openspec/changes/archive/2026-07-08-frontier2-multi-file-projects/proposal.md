## Why

The orchestrator currently generates a single React component in one file. Real-world applications are composed of multiple files (components, CSS modules, type definitions, utility functions). Users cannot build beyond a demo without multi-file support. Additionally, there is no way to export generated work, limiting the system to an in-browser toy. This change transforms the orchestrator into a project generator capable of producing real, downloadable codebases.

## What Changes

- **Multi-File Code Generation**: The Coder agent produces a dictionary of filename to content instead of a single string. Supervisor's routing plan and session state track multiple files. SSE events (`artifact-ready`) carry file manifests, and a new `file-written` SSE event is emitted per file.
- **File Tree Explorer**: A new sidebar panel in the OrchestratorWorkspace displays the project's file structure. Users can click files to view their content and copy them to the clipboard.
- **ZIP Export / Download**: A new backend endpoint `POST /export-zip` packages the generated files into an in-memory ZIP archive including scaffold configuration files (`package.json`, `tailwind.config.js`, etc.). A "Download Project" button is added to the UI header.
- **Import / Export Component Library**: The localStorage-based Component Library gains serializing JSON import/export buttons. Saved component entries are updated to support multi-file arrays/dictionaries.
- **Project Templates**: Users can choose a project template (`single-component`, `nextjs-page`, `vite-react`, `vanilla-html`) when starting a new generation. This affects the Coder agent's system prompt and output structure.

## Capabilities

### New Capabilities
- `zip-export`: Backend endpoint and frontend UI action to package and download the generated file structure as a ZIP archive.
- `project-templates`: Multi-file scaffolding selector and generation logic targeting specific frameworks (Vite, Next.js, Vanilla HTML).

### Modified Capabilities
- `multi-agent-orchestrator`: Coder output schema and Supervisor routing plan updated to manage multi-file structures; SSE stream expanded to carry file manifests; Component Library updated to store multi-file components and support JSON import/export.

## Impact

- **Backend (`phase-2/`)**:
  - `app.py`: New `/export-zip` endpoint, updated `OrchestrateRequest` and `SessionState` schemas.
  - `orchestrator.py`: Multi-file output execution and Supervisor planning updates.
  - `agents/coder.py`: Structured outputs schema and system prompt template injection.
  - `agents/planner.py`: Multi-file planning and templates support.
- **Frontend (`generic-ai-client/`)**:
  - `OrchestratorWorkspace.tsx`: Sidebar file tree layout, templates selector dropdown, download button.
  - `PreviewSandbox.tsx`: Single file renderer with fallback/default entrypoint, file switcher.
  - `ChatWindow.tsx` & `route.ts`: Send and stream multi-file metadata.
  - New `FileExplorer.tsx`: Tree explorer view component.
  - New `lib/libraryIO.ts`: Serialization / Deserialization logic for Component Library.

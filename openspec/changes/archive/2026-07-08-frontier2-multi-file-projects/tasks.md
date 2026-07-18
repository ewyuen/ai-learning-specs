## 1. Backend Multi-File Core & Templates

- [x] 1.1 Update Coder output schemas and Parser to handle `dict[str, str]` instead of a single code block.
- [x] 1.2 Update Supervisor planning schemas to support a list of files and select/identify the `primary_file`.
- [x] 1.3 Update SSE streaming in FastAPI to emit a `file-written` event per file.
- [x] 1.4 Expand the final `artifact-ready` SSE payload to include the full `files` manifest dictionary.
- [x] 1.5 Update backend `SessionState` to store the generated files manifest in memory and in the session store.
- [x] 1.6 Implement static project templates (`single-component`, `nextjs-page`, `vite-react`, `vanilla-html`) in `phase-2/templates.py`.
- [x] 1.7 Modify Coder agent system instructions to inject the chosen project template scaffold rules.

## 2. Backend ZIP Export

- [x] 2.1 Implement `POST /export-zip` endpoint in the backend FastAPI router.
- [x] 2.2 Add generator logic for dynamic boilerplate config files (`package.json`, `tsconfig.json`, `tailwind.config.js`) based on dependencies and Tailwind class detection.
- [x] 2.3 Package generated project files and boilerplate config files into an in-memory ZIP archive using standard `zipfile` library.

## 3. Frontend Multi-File Explorer & Templates Selection

- [x] 3.1 Implement template selector dropdown component in the prompt input area.
- [x] 3.2 Add the selected `template` parameter to the `OrchestrateRequest` payload sent to the backend.
- [x] 3.3 Create the `FileExplorer` component in the frontend displaying a tree view of generated files.
- [x] 3.4 Implement a read-only code viewer panel with copy-to-clipboard functionality when a file is selected.
- [x] 3.5 Update SSE event listeners in `route.ts` and React state to update the file tree upon receiving `file-written` or `artifact-ready` events.
- [x] 3.6 Integrate the file tree explorer as a sidebar in the `OrchestratorWorkspace`.
- [x] 3.7 Update `PreviewSandbox` to render the defined `primary_file` and handle relative imports.

## 4. Frontend Component Library Import/Export & Multi-File Save

- [x] 4.1 Update local storage schema for saved components to store multi-file dictionary assets.
- [x] 4.2 Update "Save to Library" action to save the complete generated files manifest.
- [x] 4.3 Add "Export Library" button in the library drawer to serialize saved components to JSON and trigger a browser download.
- [x] 4.4 Add "Import Library" button to open a file picker, validate JSON structure, and merge imports.

## 5. Verification & Testing

- [x] 5.1 Run backend tests for `POST /export-zip` endpoint and template prompt generation.
- [x] 5.2 Validate file rendering and selection across all template options in sandbox.
- [x] 5.3 Verify library export and subsequent import on another session context.
- [ ] 5.4 [Human Verification] Verify that downloading a generated "Vite React" project packages a fully bootable ZIP folder with dependencies.

## Context

Currently, the Phase 2 multi-agent orchestrator generates a single-file component (`App.tsx`-style blob) and stores HSL style variables. While this is sufficient for basic visual demos, developers want to build full projects. Additionally, there is no way to export the generated code except by copying and pasting. We want to expand the system to support multi-file output generation, standard framework templates, interactive browsing of generated file trees, and downloading the entire project as a ZIP archive.

## Goals / Non-Goals

**Goals:**
- Implement multi-file code generation and tracking in the backend orchestrator and session state.
- Add a file tree explorer panel in the client UI with code syntax highlighting and file-copying capability.
- Add an in-memory ZIP export backend endpoint and frontend download button.
- Add JSON import/export capability for the localStorage component library.
- Allow users to select project templates (Next.js, Vite React, Vanilla HTML, Single Component) prior to generation.

**Non-Goals:**
- Support runtime editing of files inside the web client (the explorer is read-only).
- Build a full-blown multi-file code sandbox execution runtime (the preview sandbox will render the primary file only).
- Support custom user-uploaded templates (templates are predefined by the system).

## Decisions

- **Primary file resolution for Sandbox**: The Supervisor plan and `SessionState` will include a `primary_file` field identifying the entrypoint (e.g. `App.tsx` or `index.html`). The PreviewSandbox will read this file to execute the preview. Fallback heuristic: `App.tsx` -> `index.tsx` -> `index.html` -> largest `.tsx`/`.html` file.
- **Server-side ZIP packaging**: Use FastAPI backend endpoint `POST /export-zip` to construct the ZIP archive. Why? Client-side zip packaging requires transporting large JS zip libraries or using browser compression APIs that might have compatibility issues, while server-side generation allows easily synthesizing configuration files like `package.json` and `tsconfig.json` using Python libraries, and keeping the frontend lightweight.
- **SSE Manifest Streaming**: Introduce a new SSE event type `file-written` carrying `{ "type": "file-written", "filename": "...", "size": ... }` to give users live visual feedback as individual files are written, rather than waiting for the entire artifact to compile. The final `artifact-ready` event will carry the complete manifest (`Record<string, string>`).
- **Templates Definition**: Templates will be defined statically in the backend in a file `phase-2/templates.py`. Each template defines the initial folder structure, dependencies to inject into `package.json`, and Coder agent system instructions.

## Risks / Trade-offs

- **[Risk]**: Larger context tokens when generating multiple files.
  - **Mitigation**: The Planner/Supervisor should restrict generation to relevant files and avoid generating boilerplate that can be statically constructed during ZIP export.
- **[Risk]**: Non-compiling imports in multi-file projects breaking the Preview Sandbox.
  - **Mitigation**: The Preview Sandbox will resolve relative imports pointing to generated files by injecting them mock-style if possible, or fall back to displaying the main entrypoint and let compilation-driven self-healing handle issues.

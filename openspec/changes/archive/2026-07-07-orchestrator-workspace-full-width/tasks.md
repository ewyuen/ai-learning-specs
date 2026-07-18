## 1. Layout Width Update

- [x] 1.1 Remove the remaining fixed-width wrapper from the orchestrator workspace path so the main dashboard can expand to the full content column.
- [x] 1.2 Update the orchestrator workspace containers to use full-width flex/grid behavior and `min-w-0` so nested panels can stretch without overflow.
- [x] 1.3 Confirm the sidebar and non-orchestrator chat views keep their existing width behavior.

## 2. Verification

- [x] 2.1 Verify in the browser that the Orchestrator Workspace fills the available desktop width instead of centering in a narrow column.
- [x] 2.2 Verify the layout still behaves correctly on a narrow viewport and does not clip the sidebar or preview panel.
- [x] 2.3 Run the frontend lint or targeted type check for the touched layout files.

## Why

The Orchestrator Workspace is rendering correctly, but the main content column is still constrained by fixed-width layout classes, so the multi-agent dashboard does not fully use the space available in the app shell. This makes the timeline, preview sandbox, and supporting panels feel cramped on wide displays and reduces the value of the orchestrator view.

## What Changes

- Remove the remaining fixed-width cap from the orchestrator workspace container so the dashboard stretches to the available chat area width.
- Ensure the timeline, library panel, preview sandbox, and related workspace sections expand with the parent container instead of inheriting narrow content widths.
- Preserve the existing sidebar layout and header controls while allowing the orchestrator workspace to behave like a full-width main panel.
- Keep the change responsive so the workspace still behaves well on smaller screens and within the existing shell.

## Capabilities

### New Capabilities
<!-- None -->

### Modified Capabilities
- `multi-agent-orchestrator`: Update the workspace layout requirement so the Orchestrator Workspace uses the full available main-panel width and presents the dashboard as a wide, immersive orchestration surface.

## Impact

- **generic-ai-client**: Adjust the Orchestrator Workspace and its parent chat layout classes so the multi-agent UI fills the content region more naturally.
- **openspec/specs/multi-agent-orchestrator**: Add a delta spec describing the full-width workspace behavior.
- **User experience**: Improve legibility and spatial balance for the timeline, console, and live preview on desktop screens.

## Context

The Orchestrator Workspace is already mounted in the chat surface, but the right-hand workspace layout still feels visually constrained on wide screens. The issue is confined to the frontend shell and workspace containers; no backend execution changes or data model changes are required.

## Goals / Non-Goals

**Goals:**
- Make the Orchestrator Workspace use the full available width of the main content column on desktop.
- Ensure the major workspace panels expand naturally instead of inheriting a centered max-width cap.
- Preserve the existing sidebar, header controls, and responsive behavior on smaller screens.

**Non-Goals:**
- Redesigning the workspace visual theme or interaction model.
- Changing orchestrator routing, model selection, or backend streaming behavior.
- Adding new workspace panels or removing existing ones.

## Decisions

- Apply the width fix at the top-level chat/workspace container rather than scattering width overrides across individual panels. This keeps the layout contract in one place and avoids competing width caps.
- Use full-width flex/grid behavior with `w-full` and `min-w-0` so the timeline, console, and preview regions can stretch without forcing overflow.
- Keep the sidebar width and overall shell structure unchanged so the fix only affects the main content region.

Alternatives considered:
- Updating only the preview sandbox width. Rejected because it would leave the timeline and console cramped.
- Leaving the current shell in place and widening individual child panels. Rejected because it would be harder to maintain and more likely to reintroduce conflicting caps.

## Risks / Trade-offs

- [Risk] Making the workspace fully fluid could expose overflow issues in panels with long logs or large previews. Mitigation: keep the main container responsive and use local scrolling where needed.
- [Risk] A wider workspace may change wrapping and spacing in ways that affect perceived density. Mitigation: verify the layout at desktop and narrow viewport sizes before merging.

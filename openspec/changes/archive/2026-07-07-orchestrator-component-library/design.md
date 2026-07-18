## Context

The Multi-Agent Orchestrator workspace renders compiled React components in a sandbox iframe. Currently, this generated content is ephemeral. This design establishes a client-side Component Library to save, manage, and reload these components securely using browser local storage.

## Goals / Non-Goals

**Goals:**
- Provide a UI trigger in the sandbox header to name and save the current generated code and HSL style variables.
- Display a list of saved components in a tabbed panel within the Orchestrator Workspace.
- Instantly load a selected saved component's code and styling tokens into the sandbox iframe on click.
- Implement rename and delete management functions directly within the library sidebar.
- Persist library data in browser `localStorage`.

**Non-Goals:**
- Multi-user authentication or cloud database syncing (relying solely on local client storage).
- Multi-file component exports (each saved item is a single-file React component).

## Decisions

### 1. Storage Scheme
We will use a JSON-serialized array stored in `localStorage` under the key `orchestrator_component_library`.

**Data Model:**
```typescript
interface SavedComponent {
  id: string;
  name: string;
  code: string;
  design: {
    theme: string;
    palette: {
      background: string;
      foreground: string;
      primary: string;
      secondary: string;
      accent: string;
    };
    layout?: string;
  } | null;
  savedAt: string;
}
```

*Rationale*: Local storage is instantaneous, requires no backend changes, and is completely private.

### 2. Workspace UI Integration
We will add a new sidebar panel or drawer in [OrchestratorWorkspace.tsx](file:///C:/Users/ewyue/source/ai-learner/generic-ai-client/src/components/OrchestratorWorkspace.tsx) next to the Preview Sandbox. 

*Rationale*: A dedicated sidebar panel keeps the interface clean while allowing side-by-side management of the library and the live preview.

---

## Risks / Trade-offs

- **[Risk]** Browser Local Storage Limit (5MB size restriction).
  - *Mitigation*: TSX and CSS metadata are lightweight (approx. 5-10KB per component). A 5MB limit easily supports 500+ components. We will add a warning indicator if storage usage nears limits.
- **[Risk]** Name Collision in Library.
  - *Mitigation*: Ensure uniqueness of saved names; prompt user to overwrite or choose a new name if a component with that name already exists.

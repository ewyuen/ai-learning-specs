## Context

The Multi-Agent Orchestrator backend (`phase-2/templates.py`) defines four templates: `single-component`, `vite-react`, `nextjs-page`, and `vanilla-html`. The frontend (`generic-ai-client`) exposes these in a template selector dropdown. The `vite-react` and `nextjs-page` templates are unused — they rely on Tailwind CSS (which conflicts with the vanilla CSS mandate) and require complex scaffolding that the preview sandbox cannot render. Removing them simplifies both the backend and frontend code.

## Goals / Non-Goals

**Goals:**
- Remove `vite-react` and `nextjs-page` entries from `phase-2/templates.py`
- Remove their template options from the frontend `ChatInput.tsx` selector
- Keep `single-component` and `vanilla-html` templates fully functional
- Ensure the coder agent instructions in the `single-component` template explicitly require vanilla CSS

**Non-Goals:**
- Refactoring the template system architecture
- Adding new templates
- Changing the preview sandbox rendering logic
- Removing the `generate_scaffold_files` function (it will simplify naturally)

## Decisions

**Decision 1: Remove vs. Comment Out**
- **Choice**: Remove the template dict entries and `uses_tailwind` logic entirely.
- **Rationale**: Dead code should be deleted, not commented. The `uses_tailwind` flag will have no references after removal, so the `has_tailwind` variable in `generate_scaffold_files` and the conditional tailwind config generation can be removed too.
- **Alternative Rejected**: Commenting preserves clutter and requires future readers to understand why code exists.

**Decision 2: Single Removal Point in Frontend**
- **Choice**: Edit `ChatInput.tsx` to remove the two template options from the dropdown.
- **Rationale**: The frontend selector is the only place templates are exposed to users. Removing options there is sufficient.
- **Alternative Rejected**: A backend-driven approach (reading available templates from an API) would add unnecessary complexity for this simple change.

## Risks / Trade-offs

- **[Low Risk]** A user who previously selected Vite React or Next.js Page and has a saved session may see unexpected behavior. Since the templates are unused in practice, this is negligible.
- **[Low Risk]** The `generate_scaffold_files` function has branching on `has_tailwind`. If a future template needs Tailwind, the scaffolding code would need to be re-added. This is mitigated by keeping the template architecture extensible.
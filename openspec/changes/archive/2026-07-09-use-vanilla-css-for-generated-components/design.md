## Context

The current orchestrator workflow saves and reloads generated components in the Preview Sandbox, but the saved output is easier to display when styling is explicit and portable. This change narrows the generated styling model to vanilla CSS so the preview can render consistently without relying on framework-specific utility classes or complex styling conventions.

The main stakeholders are the component-generation flow, the Preview Sandbox iframe renderer, and the localStorage-backed component library. The change stays inside the Next.js client and does not introduce a new runtime service.

## Goals / Non-Goals

**Goals:**
- Generate UI components with plain CSS assets that can render predictably in the sandbox.
- Preserve the save/load component library workflow while storing CSS assets alongside component code.
- Keep the implementation local to the client app and avoid new dependencies.
- Maintain compatibility with previously saved library entries where possible.

**Non-Goals:**
- Reworking the orchestration pipeline or the planner/designer/coder agent flow.
- Introducing a CSS framework, build plugin, or codegen dependency.
- Redesigning the broader application theme or chat UI.

## Decisions

1. Use plain CSS files as the generated style artifact.
   Plain CSS keeps the output portable, inspectable, and easy to render inside the sandbox iframe. CSS-in-JS and utility-class output were rejected because they add runtime coupling and make the preview more dependent on specific component conventions.

2. Treat the generated file manifest as the source of truth for preview and persistence.
   The manifest should include the main component file plus any CSS files required for rendering. This avoids splitting logic across component state and style state, and it allows the library to save and restore the exact previewable package.

3. Load styles into the sandbox explicitly rather than inferring them from the component tree.
   The preview should attach stylesheet assets from the manifest so the iframe reflects the generated output exactly. This is more predictable than relying on global app styles or post-processing the code after generation.

4. Keep existing library entries readable through a compatibility layer.
   Older entries may still contain HSL token data or styling metadata. The loader should recognize those records and either translate them into the new CSS asset shape or continue rendering them without breaking the library UI.

## Risks / Trade-offs

- [Risk] Generated CSS may become verbose or inconsistent across components. → Mitigation: constrain the generator to a small set of layout primitives and require deterministic class naming.
- [Risk] Legacy saved components may not match the new manifest shape. → Mitigation: add a compatibility path in the loader and preserve old entries until the user resaves them.
- [Risk] Preview sandbox styling could drift from what is stored in the library if assets are reconstructed on load. → Mitigation: persist the full file manifest and render directly from the stored files.
- [Risk] Some generated layouts may still be hard to display if the markup itself is invalid or overly complex. → Mitigation: keep the implementation focused on styling portability only and leave component quality improvements to the generation prompt and validation flow.

## Migration Plan

1. Update the component-generation prompt or transformation step to emit a TSX component plus plain CSS assets.
2. Extend the Preview Sandbox loader to accept the new manifest shape and attach CSS assets in the iframe.
3. Update the library storage format to persist the full manifest and keep a compatibility reader for older entries.
4. Verify that existing saved entries still appear in the library and can be loaded, then resave them in the new format when edited.

## Open Questions

- Should the generator emit one CSS file per component or one CSS file per generated screen?
- Do we want to normalize class naming conventions in the generator, or only require that the output be valid plain CSS?
- Should the migration eagerly rewrite old localStorage entries, or only migrate them when they are opened or resaved?
## Why

Generated UI components can be difficult to render reliably when they depend on framework-specific styling patterns or assume a complex runtime setup. Standardizing generated components on vanilla CSS reduces display issues, makes previews more predictable, and keeps the output easier to inspect and reuse.

## What Changes

- Update the component generation flow so generated UI output uses vanilla CSS rather than framework-specific styling utilities.
- Keep the Preview Sandbox and saved-component workflow working with the simplified styling approach.
- Reduce preview rendering failures caused by styling assumptions that do not hold across components or browsers.

## Capabilities

### New Capabilities

- `vanilla-css-component-generation`: Generate components and associated styles using plain CSS so the preview and saved output remain portable and easy to display.

### Modified Capabilities

- `multi-agent-orchestrator`: Adjust the requirements for generated sandbox components so they rely on vanilla CSS styling and render more consistently in the Preview Sandbox.

## Impact

- `generic-ai-client`: Component generation, preview rendering, and any code that saves or reloads generated component files.
- `openspec/specs/multi-agent-orchestrator/spec.md`: Needs a requirement update for the styling model used by generated components.
- Preview reliability and the shape of generated file manifests, since style rules may move from utility classes to standalone CSS files.
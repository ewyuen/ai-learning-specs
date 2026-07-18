## 1. Generation output

- [x] 1.1 Update the component-generation flow to emit plain CSS assets alongside the generated component code.
- [x] 1.2 Define the file manifest shape for generated components so CSS assets are included consistently.

## 2. Preview Sandbox and library storage

- [x] 2.1 Update the Preview Sandbox to load CSS assets from the generated manifest before rendering the component.
- [x] 2.2 Update the save-to-library path so localStorage persists the full file manifest, including CSS files.
- [x] 2.3 Add compatibility handling for older saved entries that still contain HSL styling metadata.

## 3. Verification and rollout

- [x] 3.1 Add or update automated checks for manifest serialization, preview loading, and legacy-entry compatibility.
- [x] 3.2 [Human Verification] Open a generated component in the sandbox, save it to the library, reload it, and confirm it renders correctly with vanilla CSS only.
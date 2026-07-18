## Why

The Multi-Agent Orchestrator currently offers four template options: Single Component, Vite React, Next.js Page, and Vanilla HTML. The Vite React and Next.js Page templates are unused and add unnecessary complexity to the template selection UI and backend code. Removing them simplifies the user experience and reduces maintenance burden.

## What Changes

- Remove `vite-react` and `nextjs-page` templates from `phase-2/templates.py`
- Remove corresponding template options from the frontend template selector in `generic-ai-client`
- Keep `single-component` and `vanilla-html` templates unchanged

## Capabilities

### New Capabilities

- `simplified-template-options`: Reduce the component generation templates to only Single Component and Vanilla HTML options.

### Modified Capabilities

- `multi-agent-orchestrator`: Remove the Vite React and Next.js Page template definitions; update REACT_REQUIREMENTS coder instructions to reflect the removal of tailwind-reliant templates.

## Impact

- `phase-2/templates.py`: Remove `vite-react` and `nextjs-page` entries from `TEMPLATES` dict
- `generic-ai-client/src/components/ChatInput.tsx`: Remove corresponding template selector options
- No runtime impact — unused code paths are being eliminated
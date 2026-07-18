## 1. Backend: Remove Templates from phase-2/templates.py

- [x] 1.1 Remove `vite-react` and `nextjs-page` entries from the `TEMPLATES` dict
- [x] 1.2 Remove `uses_tailwind` references and tailwind scaffolding logic from `generate_scaffold_files`

## 2. Frontend: Remove Template Options from ChatInput.tsx

- [x] 2.1 Remove `nextjs-page` and `vite-react` `<option>` elements from the template selector dropdown

## 3. Verify

- [x] 3.1 Run frontend typecheck (`npx tsc --noEmit`) to ensure no TypeScript errors
- [x] 3.2 Verify the template selector only shows "Single Component" and "Vanilla HTML" options
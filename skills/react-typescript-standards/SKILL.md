---
name: react-typescript-standards
description: Enforce consistent React + TypeScript component and state standards. Use when writing or reviewing React components, hooks, or state management code.
---

# React + TypeScript Standards

Write and review React code to a single, boring, predictable standard. Boring is the goal.

## Components

- Function components only. No classes.
- Props get an explicit interface named `<Component>Props`; no inline object types in the signature.
- Default export is forbidden; named exports keep refactors searchable.
- A component file exports one component. Sub-components used only there stay unexported in the same file.
- Keep components under roughly 150 lines. Beyond that, extract either logic into a hook or UI into children.

## TypeScript discipline

- `strict: true` in tsconfig is the baseline; never loosen it to silence an error.
- No `any`. Use `unknown` plus narrowing when the shape is genuinely unknown.
- API responses get types generated or declared at the boundary; do not sprinkle types through the component tree.
- Prefer `type` unions for state machines (`status: 'idle' | 'loading' | 'success' | 'error'`) over booleans.

## Hooks and state

- Server state belongs in TanStack Query or the project's existing data layer, not in `useEffect` + `useState`.
- `useEffect` is for synchronization with external systems, not derived values. If a value can be computed during render, compute it during render.
- Every effect dependency array is complete; fix the code, not the lint rule.
- Custom hooks start with `use` and live next to the feature that uses them until a second feature needs them.

## Rendering

- Keys come from stable IDs, never array indexes on lists that reorder.
- Memoization (`useMemo`, `useCallback`, `memo`) is a measured optimization, not a default. Add it with a comment naming the measured problem.
- Accessibility: interactive elements are buttons or links, every input has a label, and modals trap focus.

When reviewing, flag violations with the file, the rule, and the corrected snippet. When writing, follow the standard silently and mention only the judgment calls.

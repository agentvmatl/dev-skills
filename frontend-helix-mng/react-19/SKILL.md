---
name: react-19
description: Use in helix-terminal-fe for React 19 components, refs, Effects, Compiler-compatible rendering, and client-side async UI. Exclude framework-specific server rendering and unrelated modernization.
license: Apache-2.0
metadata:
  author: MNG-FE
  version: '1.1'
  target_project: helix-terminal-fe
---

# React 19 in Helix

All source paths below are relative to the target codebase. Read its `AGENTS.md` and inspect the affected component before applying these rules.

## Runtime and component boundary

- This is a Vite SPA. `build/vite/plugin/index.ts` enables React Compiler with target `19`. Keep render pure; correctness must not depend on the Compiler optimizing a component.
- Keep business UI in its existing `src/modules/` owner. Shared primitives live in `src/design/shadcn`; preserve upstream-compatible props and ref behavior when modifying them.
- Use named React imports and explicit props for new application components. Use type-only imports for React types. Do not mechanically rewrite existing primitives or introduce cross-module internal imports.
- Use `ReactNode` for ordinary children. Use `ComponentPropsWithRef` when exposing the underlying DOM ref, and `ComponentPropsWithoutRef` when deliberately not exposing it.
- New function components can receive ref as a prop. Existing `forwardRef` components are not migration targets. Initialize DOM refs with `null`; use callback-ref cleanup or `useImperativeHandle` only for the actual integration contract.

## Rendering and Effects

Write ordinary render calculations and handlers directly. Do not add `useMemo` or `useCallback` unless a third-party API explicitly requires a stable reference; explain that requirement and include complete dependencies. Performance measurements alone do not override this project rule. Avoid speculative `React.memo` wrappers.

- Derive filtered lists and display state during render rather than synchronizing duplicate state through Effects.
- Copy arrays before sorting: `[...items].sort(compare)`. Check the target compiler libraries before using newer built-ins.
- Use stable entity IDs for keys; do not mutate props or Store-owned values.
- Use Effects for external synchronization, and pair listeners, subscriptions and timers with cleanup. Keep request cancellation and stale-response protection with the operation owner.
- Fix dependencies and lifecycle problems instead of using memoization or disabling lint rules to hide them.

## Async UI

Reuse the existing API, Hook and Controller flow. Stores perform synchronous updates only. Preserve loading, failure, duplicate-submit protection and scope changes; aborting a request does not prove the server cancelled its operation.

- Use `use()` for a Promise only when the feature already owns a stable Promise and Suspense/Error Boundary flow. Do not create request Promises on each render or migrate working query Hooks merely to use this API.
- Client form actions and `useActionState` are available where they fit the form's ownership. They do not justify Server Actions or a change to the API boundary.
- Use optimistic state only for reversible UI, and reconcile it with the real result. Transitions schedule non-urgent rendering; they do not replace loading/error state or control text input updates.
- Check the installed React version before adopting minor-version APIs. Do not introduce RSC directives or framework-specific server APIs into this SPA.

## Delivery

Use `src/shared/locales` for product copy and semantic accessible labels. For UI work, follow the approved PRD and use `DESIGN.md` to identify the fixed design source, adopted frontend scope and engineering mappings. Read the relevant canonical Storybook with its recorded adoption status; frozen examples or accepted color changes do not establish whole-design alignment or permission to adopt the latest upstream design. React examples do not authorize hardcoded copy or page-local design systems.

Run the checks required by the target `AGENTS.md` once for the affected change. Share existing test/type/lint evidence with other applicable Skills instead of rerunning it merely because another Skill was loaded.

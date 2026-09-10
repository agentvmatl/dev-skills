---
name: react-router
description: Use in helix-terminal-fe for React Router 7 route definitions, route metadata, URL contracts, guards, and cross-module navigation. Preserve existing identity and authentication contracts.
license: Apache-2.0
metadata:
  author: m2
  version: '1.0'
  target_project: helix-terminal-fe
---

# React Router in Helix

All paths are relative to the target codebase. Read the affected files under `src/app/routes` and the target `AGENTS.md` before changing routing.

## Existing route owner

`src/app/routes/AppRouter.tsx` creates a `createHashRouter` outside render and mounts it through `RouterProvider`. `routes.tsx` composes pages via module public exports. Preserve this Data Router architecture; do not introduce a second router or the former `HashRouter + useRoutes` entry pattern.

Read the actual implementation when a document describes a migration as pending. Do not treat a historical status sentence as permission to reverse the current router.

## Metadata and guards

- Route metadata is in `handle`, typed by `src/app/routes/routeTypes.ts`.
- `routeMeta.ts` validates handles and resolves matching metadata. Names/titles/auth flags inherit the last defined value; permission codes accumulate without duplicates.
- `AppRouter.tsx` obtains matched handles through `useMatches`, then delegates to `routeGuard.tsx` for the existing guard and title behavior.
- Preserve title keys/namespaces and reuse `src/shared/locales` for route titles and error boundaries.
- A `requiresAuth` field is not proof that authentication is enforced. Inspect the current guard and session behavior; do not silently finalize anonymous access, logout or authentication rules that AGENTS leaves undecided.
- Do not import another project's menu, SSO, iframe or responsive-rem metadata contracts.

## URLs and module composition

Use `src/app/routes/paths.ts`, `navigation.ts`, and the relevant module's public route contract. Validate required identities before constructing a path. Encode each path segment once and use `URLSearchParams` for query values.

Keep identity in the route; do not create a second independently mutable selected workspace/resource in a Store. Preserve existing tenant/workspace segments and query contracts. Their current implementation does not authorize redesigning the unresolved Tenant URL policy.

Cross-module navigation is composed in `src/app/routes`. Pass navigation callbacks or use an approved module public contract; do not have one module import a sibling's private files or invent its route strings.

On a route identity change, verify that draft/cache ownership and outstanding requests still apply to the new scope. Missing or invalid IDs need the contract's explicit fallback, not an empty-string placeholder.

## Verification

Use the existing `navigation.test.ts`, `routes.test.ts` and `routeMeta.test.ts` as relevant starting points. Cover URL encoding, missing identities, metadata inheritance, permission combinations or navigation callbacks when changed.

For component tests needing Data Router hooks, use a memory data router with `RouterProvider` after the component-test infrastructure exists. A plain `MemoryRouter` does not supply the Data Router context for `useMatches`.

Routing changes require the app/node type checks, lint, applicable tests and `pnpm build:prod` specified by AGENTS. Inspect build/ZIP effects first. Reuse completed equivalent verification for the same diff.

---
name: react-router
description: Use in helix-terminal-fe for React Router 7 route definitions, route metadata, URL contracts, guards, and cross-module navigation. Preserve existing identity and authentication contracts.
license: Apache-2.0
metadata:
  author: m2
  version: '1.1'
  target_project: helix-terminal-fe
---

# React Router in Helix

All paths are relative to the target codebase. Read the affected files under `src/app/routes` and the target `AGENTS.md` before changing routing.

## Existing route owner

`src/app/routes/AppRouter.tsx` owns the Data Router and its error boundary. Its root `RouteRuntime` mounts `SessionInitializer` around Suspense, the guard and Outlet; do not delay mounting the Router until Session is ready. `routes.tsx` composes pages through module public exports. Preserve the `createHashRouter` + `RouterProvider` entry and the separate bootstrap, Session and Router failure owners defined in AGENTS.

Read the actual implementation when a document describes a migration as pending. Do not treat a historical status sentence as permission to reverse the current router.

## Metadata and guards

- Route metadata is in `handle`, typed by `src/app/routes/routeTypes.ts`.
- `routeMeta.ts` validates handles and resolves matching metadata. Names/titles/auth flags inherit the last defined value; permission codes accumulate without duplicates.
- `AppRouter.tsx` obtains matched handles through `useMatches`, then delegates to `routeGuard.tsx` for the existing guard and title behavior.
- Preserve title keys/namespaces and reuse `src/shared/locales` for route titles and error boundaries.
- Follow AGENTS section 6 and the current Session/guard code for the approved authentication contract. Preserve independent `/login`, validated history-state-only anonymous return, and target/scope revalidation after login. Return intent must not enter URL query or cross-tab persistence. Active or cross-tab logout enters `/login` and clears that intent; late recovery must not override a newer login or navigation. Keep genuinely undecided extensions separate from these approved rules.
- Do not import another project's menu, SSO, iframe or responsive-rem metadata contracts.

## URLs and module composition

Use `src/app/routes/paths.ts`, `navigation.ts`, and the relevant module's public route contract. Validate required identities before constructing a path. Encode each path segment once and use `URLSearchParams` for query values.

Route parameters own the page/resource identities they encode. Internal page URLs (path, query and hash) contain no tenant identifier; Workspace routes retain an opaque `workspaceId`. Resolve the tenant from this tab's validated context and use `(tenantCode, workspaceId)` for Workspace scope, requests and caches. Without valid tenant context, select a tenant before validating its Workspace; never infer the tenant from `workspaceId` alone. Follow AGENTS section 6 without adding legacy tenant-URL/storage/history-state fallbacks or a second mutable selected identity.

Use `src/app/routes/routeTenantContext.ts`, `loginReturnTarget.ts` and `resolveLoginReturn.ts` for the existing contracts rather than copying URL allowlists or storage structures into a second implementation.

Cross-module navigation is composed in `src/app/routes`. Pass navigation callbacks or use an approved module public contract; do not have one module import a sibling's private files or invent its route strings.

On a route identity change, verify that draft/cache ownership and outstanding requests still apply to the new scope. Missing or invalid IDs need the contract's explicit fallback, not an empty-string placeholder.

## Verification

Start with relevant tests under `test/app/routes/`, including navigation, route metadata, tenant context, authentication guards and login-return validation. Follow `test/README.md`; keep tests and test-only helpers outside `src`. Cover URL encoding, missing identities, metadata inheritance, permission combinations, navigation callbacks, cross-tab scope isolation or stale login-return rejection when affected.

For component tests needing Data Router hooks, use a memory data router with `RouterProvider` after the component-test infrastructure exists. A plain `MemoryRouter` does not supply the Data Router context for `useMatches`.

Routing changes require the app/node type checks, lint, applicable tests and `pnpm build:prod` specified by AGENTS. Inspect build/ZIP effects first. Reuse completed equivalent verification for the same diff.

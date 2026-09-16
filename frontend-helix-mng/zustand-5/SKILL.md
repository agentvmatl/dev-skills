---
name: zustand-5
description: Use in helix-terminal-fe for Zustand 5 state ownership, synchronous Store actions, selectors, scope isolation, and persistence. Keep async business operations in Hooks or Controllers.
license: Apache-2.0
metadata:
  author: m2
  version: '1.1'
  target_project: helix-terminal-fe
---

# Zustand 5 in Helix

Paths refer to the target codebase. Use the module's existing Store and `AGENTS.md` to determine ownership before adding state.

## State and actions

- Session state belongs to `src/app/providers/session`. Module data/cache belongs to the owning `src/modules/<module>/model`.
- Keep transient component UI local and derive computable values. Route parameters own the page/resource identities they encode; tenant scope comes from the validated tab context under AGENTS, not from a tenant URL or shared mutable current tenant.
- Stores perform synchronous state updates only. They may import API types, but do not call API functions or manage SSE connections.
- Business validation, API calls and coordinated updates live in the owning Hook/Controller. Reuse `src/api` domain functions and `src/api/execution-runtime` where applicable.
- Existing Stores use Zustand's `create` and immutable updates. Do not require or introduce immer merely because a nested update is needed.

## Selectors and scope safety

Subscribe to the needed field or use `useShallow` for a small grouped selection. Avoid whole-Store subscriptions and derived selector results that create a fresh reference on every read without an appropriate strategy.

Keep state/actions/selectors explicit. Preserve immutable references when unchanged; never mutate objects returned by `getState()` or props.

For Workspace data, preserve `(tenantCode, workspaceId)` scope and the existing session/cache owner when committing results; `workspaceId` alone is insufficient. `src/modules/workbench/model/workbench.store.ts` and `src/modules/shell/model/workspaceContext.store.ts` illustrate scoped writes; inspect their callers before extending them.

A tenant/workspace key alone cannot distinguish two overlapping requests for the same scope. When that race exists, the Hook/Controller needs cancellation or request identity too. An older response must not replace a newer request's data or erase concurrent updates to other fields.

Do not choose cross-module invalidation or background-upload lifetimes that the project has left undecided. Preserve current behavior and surface the decision when a requested change depends on it.

## Persistence

Persist only selected, recoverable, non-sensitive values when the feature actually requires it. Choose storage lifetime deliberately; exclude transient loading/errors, connections and functions. Do not copy unrelated authentication-storage examples.

Validate selected persisted fields and handle absent or invalid data under the approved storage contract. Do not introduce version migrations, legacy tenant keys or login-return fallbacks where AGENTS forbids compatibility. Any new persistence migration requires an explicitly approved contract.

## Tests

Place Store tests under root `test/`, following `test/modules/workbench/model/workbench.store.test.ts` and `test/README.md`. Keep test-only helpers/fixtures there; production code must not import them. Test public actions and selected state, reset relevant state/storage/mocks, and cover scope switching and rejected stale writes where relevant.

Test cancellation and overlapping requests at the Hook/Controller boundary. Do not move async code into the Store merely to make it easier to test. Reuse applicable verification already completed for the same diff.

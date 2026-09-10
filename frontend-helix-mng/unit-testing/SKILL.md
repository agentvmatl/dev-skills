---
name: unit-testing
description: Use in helix-terminal-fe for Vitest unit, Store, Hook, and component-interaction tests. Inspect available test infrastructure first; exclude browser visual QA and end-to-end workflow ownership.
license: Apache-2.0
metadata:
  author: m2
  version: '1.0'
  target_project: helix-terminal-fe
---

# Unit and component tests in Helix

Paths refer to the target codebase. Read `AGENTS.md`, `package.json`, test configuration and nearby tests before choosing the test environment.

## Existing baseline and component prerequisites

The recorded baseline uses Vitest 4 and `pnpm test` runs `vitest run`, not watch mode. Existing tests are colocated under `src`. Recheck these facts as the project evolves.

React Testing Library, user-event and jsdom are planned for component coverage, but were not declared at adaptation time. No shared component-test setup was present. Do not write as though installation of this Skill installed those dependencies or configuration.

For the first component-test infrastructure task, read [component-testing.md](references/component-testing.md). Establish the approved prerequisites before claiming component execution works. Missing DOM infrastructure does not prevent running existing pure logic/Store tests; report which component checks remain unavailable.

## Placement and environment

Put new `.test.ts` / `.test.tsx` files beside the source they cover, consistent with existing route, locale and Store tests. Do not migrate these files to a mirrored `test/` tree. A future shared setup/helper may live under `test/` without moving test cases there.

Keep pure logic and Store tests in Node. After jsdom is available, select it for components and Hooks requiring a DOM; do not switch every test to a browser-like environment just to satisfy one component.

## Test the public behavior

- Functions: valid/invalid input and meaningful output or failure contracts.
- Stores: public actions/state, scope changes and stale writes. Reset relevant state/storage between cases.
- Hooks/controllers: API results, cancellation, overlapping requests and side effects; verify obsolete work cannot overwrite the active scope.
- Components: accessible content, user actions, pending/disabled states, errors and recovery. Use awaited user-event interactions; use `user.upload` for file inputs and low-level events only where needed.
- Query portal content through `screen`. Use asynchronous queries/waits for actual state changes rather than arbitrary sleeps.

Wrap only required providers. Data Router hooks such as `useMatches` need a memory data router and `RouterProvider`; a simple router wrapper can serve components that need only ordinary navigation context. Use controlled locale resources or a focused translation mock appropriate to the claim.

Choose mocks at the tested boundary: a domain API module mock for isolated logic, or MSW for HTTP integration. Reuse relevant handlers without bootstrapping the production browser worker in Node. Restore mocks, timers, global stubs and storage; shared setup must unmount rendered components after each case.

Do not assert implementation-only state or replace the behavior being tested with a mock. Browser layout and full workflow correctness are outside this Skill's test evidence.

## Commands and evidence

```bash
pnpm test src/modules/workbench/model/workbench.store.test.ts
pnpm test src/app/routes/routeMeta.test.ts
pnpm test
```

Run the narrowest relevant test first. Inspect current scripts before using watch, coverage or UI commands; do not invent missing scripts. Use the app/node type and lint checks required by AGENTS for the change.

Reusing a passing run requires unchanged relevant state and matching scope. If the test-first workflow already proved RED/GREEN for the same behavior, reuse that evidence rather than enforcing a second cycle.

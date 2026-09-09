---
name: unit-testing
description: Vitest and React Testing Library conventions for unit and component tests in this project. Use when adding or changing test files under test.
license: Apache-2.0
metadata:
  author: m2
  version: '1.1'
---

# Unit testing

Use Vitest 3, jsdom, React Testing Library, and user-event for unit and component
tests. Test configuration and shared setup live in vite.config.ts and test/setup.ts.
This skill covers unit tests only; browser visual comparison and end-to-end work are
outside its scope.

## Test file location

All new unit and component tests live under test/. Mirror the path below src, but
do not add src as an extra directory level.

| Source file | Required test path |
| --- | --- | --- |
| src/components/UserCard.tsx | test/components/UserCard.test.tsx |
| src/views/IntvMng/List/hooks/useList.ts | test/views/IntvMng/List/hooks/useList.test.ts |
| src/router/pageGuard.ts | test/router/pageGuard.test.ts |
| src/store/authStore.ts | test/store/authStore.test.ts |
| src/views/IntvMng/Workbench/components/chart/chartProtocol.ts | test/views/IntvMng/Workbench/components/chart/chartProtocol.test.ts |

Do not create new .test files under src and do not create a third test layout. A
test filename must end in .test.ts or .test.tsx so Vitest discovers it.

The current repository has no colocated source tests. If a future branch introduces
one, move it to the mirrored test/ path as part of the relevant test-only change;
do not create a new colocated test beside it.

## Test behavior, not implementation details

- Components: assert accessible content, user-visible states, validation feedback,
  navigation, and loading or failure transitions.
- Functions, stores, and hooks: assert their public input/output or state contract.
- Do not inspect private component instances or rely on implementation-only state.
- Use user-event for normal click, typing, selection, and keyboard interactions.
  Use `await user.upload(input, file)` for file selection. Use fireEvent only for
  low-level events user-event cannot model, such as drag/drop or custom document events.

## Test setup and isolation

- Add only the providers required by the subject: MemoryRouter for routing, a test
  locale or useTranslation mock for translations, and focused context providers.
- Reset Zustand state, storage, mocks, and timers between tests.
- For Dialog, Select, Popover, and other Portal components, open them through the
  user path and query the portal content with screen.
- Mock at the existing src/api or named-client boundary with vi.mock. Use vi.hoisted
  when a configurable module mock is necessary, and restore mocks in teardown.
- Await user interactions and use findBy, waitFor, or waitForElementToBeRemoved for
  asynchronous UI. Cover a failure path and stale-response protection when the
  behavior can race.

## Commands

~~~bash
pnpm test --run
pnpm test --run test/views/IntvMng/Workbench/components/chart/chartProtocol.test.ts
pnpm test --run test/router/pageGuard.test.ts
~~~

pnpm test is watch mode. Run the narrowest affected test first. There is no
project coverage command to invoke by default.

`pnpm test:ui` is optional and requires `@vitest/ui` matching the installed Vitest
version. The project does not currently declare that dependency; use this command
only after its installation has been authorized and completed.

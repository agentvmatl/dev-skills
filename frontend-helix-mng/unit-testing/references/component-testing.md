# Component-test infrastructure plan

Read this only when introducing or repairing component-test infrastructure in the target Helix codebase. These are planned changes, not files or packages installed by this Skill. Recheck the project before implementing; reuse any equivalent infrastructure added in another task.

## Dependencies

The baseline has Vitest 4, React 19 and Vite 6. The planned development dependencies are `@testing-library/react`, its `@testing-library/dom` peer, `@testing-library/user-event` and `jsdom`. `@testing-library/jest-dom` is optional if its DOM matchers improve the tests.

Select compatible versions against the installed React/Vitest and actual supported Node runtime, not just the newest package versions. Do not upgrade production dependencies to satisfy this plan. Follow the user's authorized infrastructure scope before editing dependencies or the lockfile; approval to install a Skill alone is not approval to install these packages.

## Configuration approach

Inspect the existing `vitest.config.ts`, which merges the Vite configuration and discovers tests under `test/`. Extend that setup for the approved component-test scope rather than creating a competing test entry. Preserve the `@` alias, required TSX/React transforms and existing test discovery. Assess build-plugin side effects when changing the merge; do not remove required transforms simply to make tests run.

Keep Node as the default for logic/Store tests. DOM-dependent tests can use the per-file `// @vitest-environment jsdom` directive. A `.test.tsx` suffix alone does not select jsdom. Separate projects are optional only if the suite later needs distinct setup at scale.

Keep test cases and test-only helpers/fixtures under root `test/`, following `test/README.md`. Proposed DOM helpers such as `test/setup.ts` or `test/render.tsx` still require checking for existing equivalents. Production source must not import them. Use `pnpm type-check:test` for test TypeScript/helpers and verify that any changed test configuration is covered by an effective type-check boundary; do not weaken app checks.

## Setup and boundaries

- Prefer explicit imports from Vitest, as existing tests do.
- Register React Testing Library cleanup after DOM tests; do not rely on global `afterEach` discovery when Vitest globals are disabled. Keep DOM-specific setup from executing as if a document exists in Node tests.
- Add jest-dom matchers only if that package was installed, using its Vitest integration.
- Add required router, i18n and theme providers per test. Do not mount the production session/bootstrap for every isolated component test.
- Data Router consumers need a memory data router plus `RouterProvider`.
- Use API-module mocks for isolated contracts. For HTTP integration, reuse appropriate MSW handlers with a Node test server and explicit lifecycle; do not import the browser worker startup.
- Restore fake timers, spies, global stubs and relevant storage/state. Add missing DOM API shims only when the actual primitive requires them; do not mock away focus or event behavior being tested.

## Acceptance before treating it as available

1. Existing Node tests remain discovered and pass without the DOM setup leaking into them.
2. A real component test covers an accessible user interaction and its visible outcome, not just mounting a synthetic component.
3. An affected asynchronous interaction proves a meaningful failure/recovery or stale-result behavior when applicable.
4. A deliberate local regression in the tested behavior makes its test fail; restore the behavior and verify the pass.
5. Run `pnpm type-check`, `pnpm type-check:test`, relevant configuration type checks and lint for the infrastructure change. Inspect the applicable AGENTS requirements for shared infrastructure, including the release-build requirement and ZIP side effects. These are infrastructure implementation checks, not a requirement to run the application build for a Skill-document edit.

Record the actual commands/results and any missing browser verification. jsdom interaction tests do not prove layout, portal positioning or the complete browser workflow.

## References

- [Vitest test environments](https://vitest.dev/guide/environment.html): Node default, jsdom dependency and per-file environment selection. Match configuration APIs to the installed Vitest major.
- [React Testing Library setup](https://testing-library.com/docs/react-testing-library/setup/): providers and cleanup with Vitest.
- [React Testing Library installation](https://testing-library.com/docs/react-testing-library/intro/): React and DOM Testing Library dependencies.

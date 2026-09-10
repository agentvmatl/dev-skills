---
name: tooling
description: Use in helix-terminal-fe for Vite configuration, environment/asset boundaries, dependency changes, or selecting effective verification commands. Exclude unrelated build or repository-wide cleanup.
license: Apache-2.0
metadata:
  author: m2
  version: '1.0'
  target_project: helix-terminal-fe
---

# Tooling in Helix

All paths and commands refer to the target codebase. Read its `AGENTS.md`, scripts and the relevant config before running tools.

## Build and runtime boundaries

The app uses Vite 6, TypeScript 5.8, pnpm 10 and Node 22 or newer as constrained by `package.json`. Check the lockfile and actual runtime when compatibility matters; do not upgrade dependencies to satisfy a Skill example.

- Browser code uses `import.meta.env`; build configuration uses `loadEnv` and its existing process environment protocol. Keep browser-exposed values non-secret and update `src/vite-env.d.ts` when needed.
- Reuse `src/shared/utils/env.ts`, `src/shared/config/apiMode.ts` and `src/api/http` where appropriate, instead of inventing another client or parser.
- `@` maps to `src`. Keep imports within AGENTS' architecture boundaries, with short local relative imports where useful.
- Keep processed assets in source ownership; use `public` for stable public URLs. Preserve the existing PDF asset and MSW worker handling.
- Tailwind and React Compiler plugins are composed in `build/vite/plugin/index.ts`. Style tokens/mapping live under `src/design/styles`.

## Effective verification

`tsconfig.json` has references and an empty `files` list. While `pnpm type-check` still runs plain `tsc --noEmit`, it is not sufficient evidence for those referenced projects.

| Change | Checks required by the current project contract |
| --- | --- |
| TypeScript, Store or business logic | Applicable app/node type check, `pnpm lint`, relevant tests |
| UI interaction | Source checks plus necessary browser interaction/visual evidence; include code checks for TS/TSX changes |
| Routing, startup or shared infrastructure | Both app/node type checks, lint, relevant tests, `pnpm build:prod` |
| API, upload or SSE | Relevant code checks and failure, cancellation, retry and identity-switch behavior |
| Documentation | Paths/versions, Markdown and `git diff --check` |

```bash
pnpm exec tsc -p tsconfig.app.json --noEmit --incremental false
pnpm exec tsc -p tsconfig.node.json --noEmit --incremental false
pnpm lint
pnpm test
```

`pnpm test` is a single run. Filter it by the affected file/directory where appropriate. Check current include/exclude boundaries; a successful command proves only the files it actually covers. Do not report a bundler pass as type checking.

## Build outputs

`pnpm build:prod` and the other build scripts build to `helix-terminal-fe/` and then run `build/compress.js`. The ZIP step removes/recreates `dist` and produces a timestamped archive. Confirm that directory contains no developer-owned material before a required build; do not use packaging as the default check for a small unrelated edit.

No Skill grants blanket permission to add/replace dependencies, change lockfiles or run bulk lint fixes. Follow the requested scope and existing authorization. Reuse equal-scope, fresh verification already produced by another Skill instead of rerunning it solely for a second workflow gate.

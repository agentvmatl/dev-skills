---
name: tooling
description: Vite environment, build-boundary, path, asset, and validation guidance for this project. Use when changing tooling, configuration, dependencies, or deciding how to verify frontend work.
license: Apache-2.0
metadata:
  author: m2
  version: '2.1'
---

# Tooling and infrastructure

## Project facts

- The runtime is a Vite SPA. Browser code reads import.meta.env; Vite config and Node/build code use loadEnv or the existing build-tool environment protocol.
- A custom browser-visible variable must begin with VITE_. MODE, DEV, PROD, and BASE_URL are Vite-provided. Every VITE_ value enters the browser bundle: never put passwords, tokens, private keys, or security-sensitive salts there.
- When adding or changing a browser variable, update src/vite-env.d.ts and reuse existing parsing/sanitizing patterns in src/api/httpClients.ts or src/utils/env where relevant.
- The @ alias maps to src. Prefer it for shared/cross-feature imports; keep short relative imports within one feature when they improve locality. Do not bulk-rewrite imports just for style.
- Put assets that Vite must process, hash, or module-import in src/assets or the owning feature. Use public only for files that must remain at a stable root URL.
- Tailwind is CSS-first in src/index.css and its Vite plugin. tailwind.config.ts is not the default theme-token source.

## Validation selection

pnpm build does not replace TypeScript or ESLint validation. It builds into mng-pro, then zip deletes and recreates dist and writes a timestamped archive there. Keep this release flow, but do not run it as the default check for a small style or type edit or when dist contains developer-owned files.

| Change scope | Start with |
| --- | --- |
| TS or TSX | pnpm lint, then pnpm exec tsc -p tsconfig.app.json --noEmit --incremental false when type coverage is needed |
| Vite or Node build code | The relevant tsconfig.node.json check; run the target build only when its output is relevant |
| Unit tests | pnpm test --run with the relevant file or directory |
| UI or CSS | pnpm lint plus interaction or visual checking proportional to the change |
| Documentation | Verify paths, scripts, and claims; run git diff --check |

## Change boundaries

Do not introduce a client dependency, modify a public build contract, or run a bulk fix merely because a local implementation would be easier. Inspect the existing plugin, script, and consuming code first; propose a scoped change when it affects generated output, runtime configuration, or shared tooling.

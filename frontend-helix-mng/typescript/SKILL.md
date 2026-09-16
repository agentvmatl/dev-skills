---
name: typescript
description: Use in helix-terminal-fe for TypeScript 5.8 domain contracts, unknown-data narrowing, discriminated state, and type boundaries. Exclude broad legacy migrations and automatic schema adoption.
license: Apache-2.0
metadata:
  author: MNG-FE
  version: '1.1'
  target_project: helix-terminal-fe
---

# TypeScript in Helix

Paths refer to the target codebase. Check `AGENTS.md`, `tsconfig.app.json` and the owning module's types before changing a contract.

## Compiler and ownership

The app uses strict TypeScript 5.8 with unused declaration checks. `verbatimModuleSyntax` is false; `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes` are not enabled. Defend against missing dynamic keys and optional external data without changing compiler settings during an unrelated task.

- Keep API request/response contracts with `src/api/<domain>`, module types with their `src/modules/<module>/types`, and genuinely shared types under `src/shared/types`.
- Respect the import boundaries in AGENTS. Use module public exports at the application boundary and explicit exports in module `index.ts` files.
- Use `import type` for type-only dependencies, including API types used by synchronous Stores.

## Values and contracts

Use const objects with `as const` when runtime values and derived types are both needed; use literal unions for type-only sets. Do not add `enum` or convert unrelated legacy declarations.

Use `interface` for reusable object contracts and `type` for unions, mappings and function types. Keep nested shapes inline unless extracting a named type clarifies an independent or reused concept. Use `satisfies` to check a shape while retaining literal inference.

Distinguish omitted fields, explicit `null`, and `undefined` according to the actual API. Do not make fields optional or add assertions merely to make an assignment compile.

Model mutually exclusive loading, error and ready states with discriminated unions when it prevents invalid combinations. A switch over a closed union should expose unhandled cases through a `never` check.

## External data

New or changed raw input enters as `unknown`: parsed storage/JSON, SSE payloads, third-party messages and caught errors. Narrow the fields actually consumed before treating data as a domain value.

- A guard claiming a complete object must check the required nested values, not just the presence of a discriminator.
- A focused guard can be sufficient for a simple boundary. Consider Zod only for an actual schema-validation need; its declared dependency is not a mandate to wrap typed API clients or migrate SSE.
- Do not add `any`, non-null assertions, double casts or ignored diagnostics to conceal a missing contract or lifecycle check.
- Generic types should preserve a concrete relation between inputs and outputs. Do not hide business invariants behind broad `Record<string, unknown>` abstractions.
- `Record<string, T>` does not prove every runtime key exists. Use an explicit absence check, a sparse mapping or a Map where appropriate.

## Verification

Keep tests and test-only helpers/fixtures under root `test/`, following `test/README.md`; production source must not import them. Test public outcomes and relevant invalid input, not type aliases in isolation.

Use `pnpm type-check` for app/node and `pnpm type-check:test` for test TypeScript, according to current scripts and AGENTS. Direct `tsc -p` commands may help diagnose a specific project; bare root `tsc --noEmit` is not a replacement for the unified entry. Reuse equivalent checks already run for the same unchanged diff.

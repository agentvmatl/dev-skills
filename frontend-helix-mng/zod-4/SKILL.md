---
name: zod-4
description: Use in helix-terminal-fe for Zod schemas, runtime boundary validation, or API contract changes affecting existing schemas. Do not trigger solely because Zod is installed or a type/form is edited without changing validation.
license: Apache-2.0
metadata:
  author: m2
  version: '1.1'
  target_project: helix-terminal-fe
---

# Zod 4 in Helix

Paths refer to the target codebase. Check `package.json`, the lockfile, current consumers and `AGENTS.md` before introducing a validation boundary.

## Adoption boundary

API domains already use Zod in `src/api/<domain>/*.validation.ts`; inspect affected consumers and AGENTS section 7. This does not require converting every type or existing correct parser to Zod, adopting React Hook Form, or migrating unrelated boundaries.

Use this workflow when the task actually needs a schema or complex untrusted-input validation. A focused guard can be clearer for a simple discriminant. Do not invent a streamed YAML chart protocol or migrate unrelated boundaries.

## Schemas and errors

Keep API request/response schemas in the owning `src/api/<domain>/*.validation.ts` and invoke validation from the API function: validate required identities, scope and parameters before sending; validate response shape and request/resource ownership before consumption. Other schemas stay with their owning boundary. Treat untrusted input as `unknown`. Preserve the caller's error contract: use `parse` for an exception path or `safeParse` for an explicitly handled result. Do not mechanically revalidate already trusted internal data.

Preserve each boundary's established unknown-field and null semantics when reusing schemas: rejection, stripping and preservation are distinct contracts. Do not standardize all schemas to `.strict()` or silently change error behavior. Validate the values consumers rely on; TypeScript assertions do not validate input.

Maintain API types in `*.types.ts` separately from runtime schemas by default, both following the confirmed contract. Check schema-output compatibility with the corresponding type using suitable TypeScript constraints; compatibility alone does not prove complete runtime validation. Do not hide differences with assertions or bulk-convert types to `z.infer`. When a specific definition intentionally uses schema-derived types, distinguish `z.input` and `z.output` where transforms/defaults change the shape. Apply cross-field rules only when confirmed.

When API fields, optionality, allowed values or state relationships change, check the affected types, schemas, Mock data and callers together. Reuse semantically matching domain schemas without inventing empty validation files for reserved domains.

For new formats use the installed Zod 4 APIs. Do not change a working schema just to modernize syntax or coerce input merely to silence a type mismatch.

## Forms and streams

If a feature adopts React Hook Form, verify the declared resolver and installed versions, then connect `zodResolver` with correct input/output types. Do not force existing forms to adopt it.

Translate user-visible validation at the UI boundary through `src/shared/locales`, keeping stable failure data for API/Store consumers. Preserve loading, submission locking and failure recovery in the existing operation owner.

SSE changes must reuse `src/api/execution-runtime`. Validate the actual consumed payload contract; schema adoption does not decide replay, authentication or reconnect behavior that remains unresolved.

## Tests

Place schema/parser and API boundary tests under root `test/`, grouped by the owning domain; follow `test/README.md` and relevant tests under `test/api/`. Keep test-only helpers/fixtures outside `src`. Cover relevant valid input, invalid types, missing fields, unknown-key policy and cross-field constraints; test issue paths only if consumers rely on them.

Component validation tests additionally require the component-test infrastructure. Do not make a dependency/configuration change implicitly while adding a parser test, or infer complete boundary coverage from one happy-path case.

---
name: zod-4
description: Use in helix-terminal-fe only for actual Zod schema work or runtime validation of complex untrusted input. Do not trigger solely because Zod is installed or a typed API/form is being edited.
license: Apache-2.0
metadata:
  author: m2
  version: '1.0'
  target_project: helix-terminal-fe
---

# Zod 4 in Helix

Paths refer to the target codebase. Check `package.json`, the lockfile, current consumers and `AGENTS.md` before introducing a validation boundary.

## Adoption boundary

Zod 4 is declared, but no production schema or React Hook Form usage was found at adaptation time. Treat it as available capability, not an established requirement to wrap every API, form, persisted value or SSE event.

Use this workflow when the task actually needs a schema or complex untrusted-input validation. A focused guard can be clearer for a simple discriminant. Do not invent a streamed YAML chart protocol or migrate unrelated boundaries.

## Schemas and errors

Keep a schema with the module or boundary that owns its contract. Raw input is `unknown`; use `safeParse` for expected invalid input and return a failure/error path that the caller handles explicitly.

Choose unknown-key behavior from the real protocol. Do not silently strip fields when the contract requires rejection or extension. Validate the values downstream actually consume; TypeScript casts do not validate input.

Use `z.infer` for parsed values; distinguish `z.input` and `z.output` when coercions, defaults or transforms change the shape. Use discriminated unions for typed branches and cross-field checks only for confirmed business rules.

For new formats use the installed Zod 4 APIs. Do not change a working schema just to modernize syntax or coerce input merely to silence a type mismatch.

## Forms and streams

If a feature adopts React Hook Form, verify the declared resolver and installed versions, then connect `zodResolver` with correct input/output types. Do not force existing forms to adopt it.

Translate user-visible validation at the UI boundary through `src/shared/locales`, keeping stable failure data for API/Store consumers. Preserve loading, submission locking and failure recovery in the existing operation owner.

SSE changes must reuse `src/api/execution-runtime`. Validate the actual consumed payload contract; schema adoption does not decide replay, authentication or reconnect behavior that remains unresolved.

## Tests

Colocate schema/parser tests beside their owner under `src`, following the existing unit-test layout. Cover relevant valid input, invalid types, missing fields, unknown-key policy and cross-field constraints; test issue paths only if consumers rely on them.

Component validation tests additionally require the component-test infrastructure. Do not make a dependency/configuration change implicitly while adding a parser test, or infer complete boundary coverage from one happy-path case.

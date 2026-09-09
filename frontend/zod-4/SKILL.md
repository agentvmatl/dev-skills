---
name: zod-4
description: Zod 4 validation conventions for React forms and untrusted structured input in this project. Use when defining schemas, integrating react-hook-form, or validating JSON, YAML, stream, or persisted data.
license: Apache-2.0
metadata:
  author: m2
  version: '2.2'
---

# Zod 4 in this project

Zod 4.3.6 is a production dependency. Existing use includes react-hook-form, dynamic form schemas, and the streamed
YAML chart protocol. It is not a mandate to wrap every API or migrate unrelated boundaries.

## Forms

- Keep a form schema with the feature or its local schema module.
- Derive ordinary form values with `z.infer<typeof schema>` and connect the schema
  through `zodResolver`.
- When transforms, defaults, or coercion make raw input differ from parsed output,
  use `z.input` and `z.output` deliberately instead of resolver casts.
- Use a schema factory only for genuinely runtime-dependent rules, `superRefine`
  for cross-field constraints, and `discriminatedUnion` for typed branches.
- Keep user-visible validation messages aligned with the feature i18n strategy.

## External boundaries

- New or modified complex JSON, YAML, stream, or persisted-artifact input enters
  as `unknown`. Prefer `safeParse` when invalid input is expected and return a
  caller-handled failure, stable error code, or useful issue path.
- A focused type guard may be clearer for a simple local discriminant.
- Choose unknown-key behavior from the protocol: default stripping only when extra
  fields may be ignored, `strict` when they must be rejected, and `catchall` for
  explicit extensibility.
- Prefer Zod 4 top-level formats such as `z.email()`, `z.uuid()`, and `z.url()` in
  new schemas where appropriate. Do not rewrite working compatibility syntax only
  to change style.
- Do not use casts or double assertions to force schema and TypeScript types to
  agree; correct the contract instead.

## Tests

Place parser and component tests under the mirrored `test/` path; do not create
new colocated tests under `src/`. Cover relevant valid input, invalid types,
unknown-key behavior, cross-field rules, and incomplete stream or failed-submit
behavior. Test public parser or UI outcomes rather than schema internals unless an
issue path is part of the consumer contract.

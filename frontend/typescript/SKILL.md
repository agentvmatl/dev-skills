---
name: typescript
description: >
  Write TypeScript 5.8 code for this strict Vite React application.
  Use for domain types, data boundaries, unions, guards, generics, and utility types.
license: Apache-2.0
metadata:
  author: MNG-FE
  version: "1.2"
---

## Scope and compiler boundary

New or modified application code must preserve the project's strict TypeScript
discipline: avoid `any`, narrow external data, keep unused declarations out, and
model business state explicitly. Do not turn a focused task into a repository-wide
migration of legacy `any`, `enum`, or assertion usage.

`strict` is enabled. `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`
are not currently enabled, so do not infer their stricter guarantees from the
compiler configuration. Treat missing dynamic keys and optional API data defensively
in code without changing tsconfig as part of an unrelated task.

React-specific component, Hook, ref, and event constraints belong in react-19;
ordinary props and domain type design remain TypeScript concerns. Use zod-4 for
runtime schemas where validation is appropriate, without treating it as a mandate
to migrate every existing typed API boundary.

## Runtime values, literal types, and enums

```typescript
// Use a const object when code needs both runtime values and a derived type.
const STATUS = {
  ACTIVE: 'active',
  INACTIVE: 'inactive',
  PENDING: 'pending',
} as const

type Status = (typeof STATUS)[keyof typeof STATUS]

// A direct union is correct when no runtime value collection is needed.
type Density = 'compact' | 'comfortable'
```

Use `as const` for status maps, action names, and configuration that has runtime
meaning. Use a direct union for a type-only closed set. Do not add new `enum`s;
the project allows legacy enums but new application code uses const objects or
unions so values remain easy to serialize and inspect.

Use `satisfies` to validate a value's shape while retaining its literal inference.

```typescript
const COLUMN_ALIGNMENT = {
  name: 'left',
  updatedAt: 'right',
} as const satisfies Record<string, 'left' | 'right'>
```

## Object type design

Use `interface` for named object contracts that are extended or reused, such as
component props and domain entities. Use `type` for unions, intersections, mapped
types, conditional types, function signatures, and literal-only types.

Do not flatten types mechanically. Give a nested object its own type when it has
independent domain meaning, is reused, or is likely to evolve; keep a simple local
nested shape inline when splitting it would only obscure the owning contract.

```typescript
interface UserAddress {
  street: string
  city: string
}

interface User {
  id: string
  name: string
  address: UserAddress
}

interface Admin extends User {
  permissions: string[]
}
```

Keep absence semantics explicit:

- `field?: T` means the producer may omit the field.
- `field: T | null` means the field is present but has no value.
- Use both only when the two states are genuinely distinct.
- Do not add `?` merely to satisfy construction. With the current compiler setting,
  an optional field can also be explicitly `undefined`; if omitted and undefined
  are distinct protocol states, handle that distinction in the contract and runtime.

## Unknown data, narrowing, and assertions

Do not add `any`. New or modified raw, untrusted inputs such as `JSON.parse`,
storage, `postMessage`, iframe/WebSocket/SSE payloads, third-party data, and caught
errors should enter as `unknown` and be narrowed before business use. For a complex
structured JSON, YAML, stream, or artifact boundary, prefer zod-4 `safeParse`;
for a simple local discriminant, a focused guard may be clearer. Do not use this
rule to migrate unrelated existing typed API-client contracts.

```typescript
function parse(input: unknown): User {
  if (isUser(input)) return input;
  throw new Error('Invalid user')
}

function first<T>(arr: T[]): T | undefined {
  return arr[0]
}
```

Avoid type assertions that merely silence the compiler. Do not use a non-null
assertion (`!`) to bypass lifecycle or missing-data handling. A small assertion is
acceptable only after a runtime check or at a documented compatibility boundary;
keep it local and explain why the compiler cannot express the fact.

## Type guards and discriminated state

The predicate return type must match what the guard actually validates. A guard
claiming a complete nested domain object checks required property types and the
nested values that downstream code reads. A guard used only to route by a
discriminant should return that narrower type instead; do not claim a full object
after checking only property names.

```typescript
function isUser(value: unknown): value is User {
  if (typeof value !== 'object' || value === null) return false

  const candidate = value as Record<string, unknown>
  if (
    typeof candidate.id !== 'string' ||
    typeof candidate.name !== 'string' ||
    typeof candidate.address !== 'object' ||
    candidate.address === null
  ) {
    return false
  }

  const address = candidate.address as Record<string, unknown>
  return typeof address.street === 'string' && typeof address.city === 'string'
}
```

Use a discriminated union for request, workflow, stream, or UI states whose valid
fields depend on the state. Handle every discriminant in a `switch`; an exhaustive
check should make a newly added state fail compilation until it is handled.

```typescript
type LoadState<T> =
  | { kind: 'idle' }
  | { kind: 'loading' }
  | { kind: 'success'; data: T }
  | { kind: 'error'; message: string }

function assertNever(value: never): never {
  throw new Error(`Unhandled state: ${JSON.stringify(value)}`)
}

function getStateLabel(state: LoadState<unknown>): string {
  switch (state.kind) {
    case 'idle':
      return 'Idle'
    case 'loading':
      return 'Loading'
    case 'success':
      return 'Loaded'
    case 'error':
      return state.message
    default:
      return assertNever(state)
  }
}
```

## Generics and utility types

Use generics when the caller's input and output types are related. Prefer existing
domain types over inventing broad `Record<string, unknown>` or generic abstractions
that hide business invariants.

Use `Pick`, `Omit`, `Partial`, `Required`, `Readonly`, `Extract`, `Exclude`,
`NonNullable`, `ReturnType`, and `Parameters` when they preserve a real source of
truth. Do not use `Partial<T>` as a substitute for a validated update payload.

For a finite union, `Record<K, V>` models every key in `K` having a `V`.
`Record<string, V>` does not prove an arbitrary runtime string is present. For a
sparse keyed collection, use `Partial<Record<K, V>>`, a `Map`, or an explicit
lookup that handles `undefined`.

## Type-only imports

```typescript
import type { User } from './types'
import { createUser, type Config } from './utils'
```

Use `import type` when an import is type-only. With the current
`verbatimModuleSyntax: false` setting this is primarily a clarity and dependency
boundary convention, not a separate runtime-correctness requirement.

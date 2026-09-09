---
name: react-19
description: >
  Implement React 19 components in this Vite SPA with React Compiler.
  Use for TSX components, refs, Suspense resources, form actions, optimistic UI, and transitions.
license: Apache-2.0
metadata:
  author: MNG-FE
  version: "1.2"
---

## Scope and runtime boundary

This repository is a React 19 Vite SPA. Its Vite React plugin runs
`babel-plugin-react-compiler` with target `19`; do not treat Compiler behavior as
a built-in React runtime guarantee when moving code to another project.

Do not add React Server Components, `"use client"`, `"use server"`,
`revalidatePath`, or framework-specific Server Actions. They require an RSC-capable
framework and are not a default Vite SPA pattern. Keep requests, routing, state,
and mutations in the project's existing client-side APIs, hooks, and stores.

## TSX and component types

For new application components, use a function with explicit props rather than
`React.FC` or `React.FunctionComponent`. Do not bulk-rewrite existing components
or owned upstream primitives that use those forms.

- Use `ReactNode` for ordinary children. Use `ReactElement` only when the component
  truly requires a single element to inspect or clone.
- A wrapper that forwards a DOM ref uses `ComponentPropsWithRef<'tag'>`; a wrapper
  that deliberately does not expose a ref uses `ComponentPropsWithoutRef<'tag'>`.
  Do not accept a ref and silently drop it.
- Type public callback props and extracted handlers when their event type is not
  otherwise obvious. Inline JSX handlers can use contextual inference.
- Initialize DOM refs explicitly, for example `useRef<HTMLDivElement>(null)`.

Use React type imports where they are type-only. New application components use
named React imports. Existing shadcn/Radix-style primitives under
src/components/ui may use namespace React imports or forwardRef where their
upstream-compatible implementation requires it; do not mechanically rewrite them.

All real user-visible copy, including loading, error, and aria text, follows the
i18next skill. Examples in this skill show API shape only and do not authorize
hardcoded product copy or non-semantic page styling.

## No Manual Memoization (REQUIRED)

```tsx
interface Item {
  id: string
  active: boolean
  name: string
}

interface ItemListProps {
  items: Item[]
  onSelect: (id: string) => void
}

// ✅ React Compiler can optimize direct render calculations and handlers.
function ItemList({ items, onSelect }: ItemListProps) {
  const activeItems = items.filter((item) => item.active)
  const sortedItems = [...activeItems].sort((a, b) => a.name.localeCompare(b.name))

  return (
    <ul>
      {sortedItems.map((item) => (
        <li key={item.id}>
          <button type="button" onClick={() => onSelect(item.id)}>
            {item.name}
          </button>
        </li>
      ))}
    </ul>
  )
}
```

Write render calculations and ordinary handlers directly. Do not add `useMemo`,
`useCallback`, or `React.memo` as speculative performance work.

Manual memoization is allowed when an external API requires a stable reference,
such as a third-party subscription or imperative integration, or when performance
measurements demonstrate a need. Keep that memoization local, declare complete
dependencies, document the requirement or measurement, and do not use it to conceal
an incorrect Effect dependency list or subscription lifecycle.

Compiler-friendly code remains required: keep render pure, do not mutate props or
state, follow the Rules of Hooks, and do not read or write `ref.current` during
render except for React's documented initialization pattern. Resolve Compiler or
lint diagnostics rather than disabling them. The Compiler may skip code it cannot
safely optimize; correctness never depends on it optimizing a component.

## Imports (new application components)

```tsx
// New application code: named imports, with type-only imports when appropriate.
import { useEffect, useRef, useState } from 'react'

// Do not use these as a default application-component style.
import React from 'react'
import * as React from 'react'
```

Use function declarations or named function expressions for components. Keep props
explicit and avoid `any`; use `unknown` and narrow external data where needed. The
namespace-import exception for existing UI primitives is documented above.

## use() Hook

```tsx
import { createContext, Suspense, use } from 'react'

interface Theme {
  primary: string
}

const ThemeContext = createContext<Theme | null>(null)

// use() may be called conditionally, unlike useContext.
function ThemePreview({ enabled }: { enabled: boolean }) {
  if (!enabled) return <span>Plain</span>

  const theme = use(ThemeContext)
  if (!theme) return <span>Plain</span>

  return <span style={{ color: theme.primary }}>Themed</span>
}

interface Comment {
  id: string
  text: string
}

function CommentList({ commentsPromise }: { commentsPromise: Promise<Comment[]> }) {
  const comments = use(commentsPromise)
  return comments.map((comment) => <p key={comment.id}>{comment.text}</p>)
}

function Comments({ commentsPromise }: { commentsPromise: Promise<Comment[]> }) {
  return (
    <Suspense fallback={<p>Loading comments…</p>}>
      <CommentList commentsPromise={commentsPromise} />
    </Suspense>
  )
}
```

`use()` may read a Promise or Context during render. It may be called conditionally
or in a loop, unlike ordinary Hooks.

For a Promise, `use()` suspends the nearest `<Suspense>` boundary until it resolves;
a rejected Promise belongs to an Error Boundary. Pass in a stable, upstream-created
Promise. Do not create a request Promise during every render, and do not wrap
`use()` in `try`/`catch`.

In this application, use `use()` only when the surrounding route or feature already
owns a Suspense/Error Boundary data flow. Existing client-side query hooks and their
loading, failure, cancellation, and stale-response behavior remain the default.

## Form actions and pending state

React 19 form actions are client-side functions in this SPA, not Server Actions.
Use `useActionState` when a form's result and pending state are naturally owned by
the form. Reuse the feature's existing API service and validate errors explicitly.

```tsx
import { useActionState } from 'react'

interface SaveState {
  error: string | null
  saved: boolean
}

const initialSaveState: SaveState = { error: null, saved: false }

type SaveProfileAction = (
  previousState: SaveState,
  formData: FormData,
) => Promise<SaveState>

interface ProfileFormProps {
  saveProfile: SaveProfileAction
}

function ProfileForm({ saveProfile }: ProfileFormProps) {
  const [state, formAction, isPending] = useActionState(saveProfile, initialSaveState)

  return (
    <form action={formAction}>
      <input name="name" disabled={isPending} />
      {state.error && <p role="alert">{state.error}</p>}
      <button disabled={isPending}>
        {isPending ? "Saving…" : "Save"}
      </button>
    </form>
  )
}
```

For a submit button nested below the form, `useFormStatus` can read the form's
pending state without prop drilling. Do not migrate an established React Hook Form
or feature mutation flow solely to use these APIs.

## ref as Prop (No forwardRef)

```tsx
import type { ComponentPropsWithRef } from 'react'

interface SearchInputProps extends ComponentPropsWithRef<'input'> {
  label: string
}

// ✅ React 19: ref is a normal function-component prop.
function SearchInput({ label, ref, ...inputProps }: SearchInputProps) {
  return (
    <label>
      <span>{label}</span>
      <input ref={ref} {...inputProps} />
    </label>
  )
}
```

Do not introduce `forwardRef` for a new function component. Forward the ref to the
stable DOM instance callers need. If a component needs to offer methods instead of
a DOM node, use `useImperativeHandle` to define that public contract deliberately.
A callback ref may return cleanup when it attaches an imperative integration; release
listeners, observers, or third-party instances there.

Existing forwardRef-based components are compatibility code, not an automatic
migration target.

## Optimistic updates and transitions

Use `useOptimistic` only for an immediate, reversible client view of a mutation.
The server/client API remains the source of truth: handle failure, refresh or
reconcile the affected list and detail data, and prevent an old response from
overwriting the current business object.

Use `startTransition` or `useTransition` for non-urgent rendering work, such as a
large filter result or view switch. It is not a replacement for request loading,
submission locking, or error state. Do not put controlled text-input updates inside
a transition.

## React 19 conveniences

- New Context providers may use `<ThemeContext value={theme}>` instead of
  `<ThemeContext.Provider value={theme}>`. Do not bulk-migrate working providers.
- React 19.2+ adds `useEffectEvent`; use it only after confirming the installed
  React version supports it. It is for event-like logic called from an Effect, not
  a substitute for UI event handlers or Effect dependencies.
- Resource preloading, metadata hoisting, static rendering, and enhanced hydration
  diagnostics are mainly SSR/RSC concerns. Do not introduce them into this Vite SPA
  without an approved architecture change.

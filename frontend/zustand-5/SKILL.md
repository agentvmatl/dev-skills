---
name: zustand-5
description: Zustand 5 state ownership, selector, persistence, and test conventions for this React application. Use when adding or changing shared client state.
license: Apache-2.0
metadata:
  author: m2
  version: '2.0'
---

# Zustand 5 in this project

Use a store only for client state shared across components or routes. Keep local transient UI state in its component, keep URL state in the router, and obtain server records through the existing API and feature-hook patterns. Do not create a store merely because data is fetched.

## Store shape and subscriptions

- Keep state, actions, and public selectors explicit. Use interfaces and strict types; do not introduce any or enums for new store contracts.
- Use immer for complex nested updates. It permits mutation inside the immer producer, not outside it.
- A component should subscribe to one needed field or use useShallow for a small grouped selection. Do not return the entire store hook to a new consumer.
- React Compiler does not remove the need for Zustand selectors: store subscriptions still decide rerenders.
- Reuse an existing domain store before creating a parallel state source. Do not bulk-convert legacy whole-store selectors outside the requested work.

## Async workflows

Stores call the existing src/api domain functions or named clients, never a new bare fetch abstraction. An async workflow must expose appropriate loading and recoverable failure state, and must avoid stale requests overwriting a newer query or selection. Use cancellation, an active flag, or request identity where the operation can race.

Keep translated error presentation at the component boundary. A store may expose a typed error or failure state, but must not hardcode English UI messages.

## Persistence

Persist only recoverable, non-sensitive state with a deliberate storage lifetime.

- authStore is a historical localStorage example and uses partialize.
- interviewStore is a sessionStorage example and uses partialize.
- Do not persist passwords, credentials or tokens by default; do not persist request/loading/error state, active connections, functions, or other unserializable values.
- A new persisted store must state why persistence is needed, choose localStorage or sessionStorage intentionally, whitelist durable fields with partialize, and add version plus migrate when its serialized schema can evolve.
- Hydration must tolerate absent, invalid, and older stored data. Persistence is not permission to make a sensitive state durable.

## Tests

Test the public store contract through getState and setState or through a focused consumer. Reset store state, storage, mocks, and timers in setup/teardown so tests do not leak between cases.

For persistence, test the selected fields that rehydrate, excluded transient fields, invalid/old stored values, and migration when one exists. Do not assert private middleware implementation. Existing patterns include test/store/authStore.test.ts and test/store/workbench/workbenchContextStore.test.ts.

---
name: shadcn-radix
description: Use in helix-terminal-fe for selecting or composing design/shadcn primitives, forms, dialogs, menus, and accessible interactions. Preserve canonical UI and actual Radix, Base UI, or Vaul APIs.
license: Apache-2.0
metadata:
  author: m2
  version: '1.1.1'
  target_project: helix-terminal-fe
---

# UI primitives in Helix

Paths refer to the target codebase. Before UI implementation, read the relevant approved PRD and use `docs/helix-storybook/storybooks/INDEX.md` to locate canonical examples. `DESIGN.md` records the fixed design source, frontend adoption scope and engineering mappings; the referenced design source owns same-category design definitions. Distinguish approved design, adopted implementation and frozen examples. Do not silently take the newest upstream design or treat a known example mismatch as an approved exception. AGENTS defines module boundaries.

## Choose a component

Search the owning module first, then an approved shared component and `src/design/shadcn`. Use composition or a module-local wrapper when a change serves one page; inspect consumers before changing a shared primitive contract.

- Primitives are mixed: Radix, Base UI combobox, and Vaul drawer. Read each installed component's props and implementation; generic shadcn guidance supplies API/CLI reference, while Helix's adopted components, forms, notification entry and design sources define the integration contract.
- Do not generalize Radix `asChild` to Base UI; its composition may use `render`, Portal and Positioner.
- Use `cn` from `@/shared/lib/utils` for conditional/conflicting classes. Reuse existing Lucide icons, tokens and `src/design/notification`.
- Follow module public interfaces. Do not invent top-level component directories or import sibling module internals to reuse UI.

## Interaction and forms

Preserve keyboard operation, focus trapping/restoration, Escape/outside-click behavior, disabled states and portal layering. A visual match alone does not establish a working dialog or combobox.

Translate product labels and semantic aria text through `src/shared/locales`. Show the affected loading, empty, failure and success states based on real operation results.

Use the form pattern present in the feature. React Hook Form is declared, but that alone does not establish a shared form wrapper or authorize migrating existing forms. Do not assume `ui/form.tsx` exists.

## Adding a primitive

`components.json` configures `@/design/shadcn` and `@/shared/lib/utils`; inspect the current aliases and output before any generation. A configured alias does not independently authorize a new directory under the project's architecture.

There is no project `pnpm add:shadcn` batch command. First identify the missing capability and the specific generated files/dependencies. Follow existing authorization for that change; do not install or overwrite components as an incidental step of an unrelated page task.

## Verification

Verify touched interactions with keyboard and pointer, including closing/restoring focus and long translated copy. Add relevant component tests once their infrastructure is available; do not claim jsdom proves layout, stacking or browser focus behavior.

For design-sensitive work, check the actual browser against the canonical reference. Reuse that page-level verification with the style/i18n Skills instead of creating another parallel review.

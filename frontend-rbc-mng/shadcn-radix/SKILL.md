---
name: shadcn-radix
description: Project UI primitive selection, composition, accessibility, and batch shadcn installation guidance. Use when adding or changing shared interactive UI components.
license: Apache-2.0
metadata:
  author: m2
  version: '2.0'
---

# UI primitives in this project

The project owns its shared primitives in src/components/ui. They are not one uniform library: several use Radix, combobox uses Base UI, and drawer uses Vaul. Inspect the specific primitive and its consumers before altering it.

## Choose the narrowest existing building block

Search in this order:

1. A component already local to the target feature.
2. A shared business component under src/components.
3. A matching primitive in src/components/ui.
4. An installed dependency or a proposed new primitive.

Do not modify shared primitive behavior solely to satisfy one page when composition or a feature-local wrapper would work. Preserve public props and inspect consumers before making a shared change.

## Composition and accessibility

- Use the primitive's actual API. Radix primitives may expose asChild; Base UI combobox uses render, Portal, and Positioner instead, so do not generalize asChild to it.
- Use cn when className composition or conditional/conflicting utilities need merging. A static class string does not need cn.
- Keep visible labels, validation text, aria labels, and action names translated through the project i18n flow.
- Preserve keyboard navigation, focus trapping/restoration, escape and outside-click behavior, disabled states, and portal layering. Verify an interactive primitive from the user's keyboard as well as pointer path.
- This project has no shared ui/form.tsx contract. Use the real Label, Input, and Controller or react-hook-form APIs that the target form already uses.

## Adding shadcn registry components

pnpm add:shadcn runs build/install-shadcn.js. It is a batch, mutating installer: it reads shadcn-components.json, skips recorded entries in shadcn-installed.json unless invoked with --force, and installs each listed registry component.

Do not run this command as an incidental implementation step or as a per-component interactive installer. First identify the capability gap, review the configuration list and generated dependency/shared-UI impact, propose the exact change, and obtain the applicable approval. After a permitted installation, inspect generated primitives, align only their styles with the existing token system, and test the consuming interaction.

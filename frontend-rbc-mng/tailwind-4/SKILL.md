---
name: tailwind-4
description: Tailwind CSS 4 CSS-first theme and class-composition conventions for this project. Use when styling React UI or changing theme tokens.
license: Apache-2.0
metadata:
  author: m2
  version: '2.0'
---

# Tailwind CSS 4 in this project

The CSS-first theme source is src/index.css, which imports Tailwind, defines the dark custom variant, and maps tokens through @theme inline. The Vite plugin is configured in build/vite/plugin/tailwindcss.js. tailwind.config.ts is not the default token authority.

## Styling choices

- Use established semantic utilities for product surfaces, text, borders, and states before creating a new token or raw color.
- Use a plain className for static classes. Use cn from @/lib/utils when combining conditional classes or resolving class conflicts.
- Do not add arbitrary hexadecimal colors for general UI. Theme CSS, scoped legacy compatibility, and third-party chart properties are exceptions when a semantic utility cannot represent the requirement.
- Do not write an arbitrary bg-[var(...)] or similar class to bypass an existing semantic utility.
- Tailwind 4 custom-property syntax is valid when an existing primitive requires it, for example width or transform-origin values supplied by a library. This is different from bypassing the design tokens with an arbitrary color variable.
- Use an inline style only for a genuinely runtime-derived value or library-provided value with no suitable utility; keep the dynamic value narrow and typed.

## Theme and dark mode

The dark variant is class-driven by AppThemeProvider. Do not replace it with a generic system-media strategy or add a second dark-mode mechanism. Extend a token only after checking src/index.css, existing primitives, and the product design guidance; avoid page-local color systems.

## Layout and typography

Prefer standard spacing, sizing, breakpoint, and semantic text utilities over arbitrary values when an equivalent exists. When changing user-facing text, first assign its role using docs/font-size-role-classification-standard.md. Respect route-responsive-rem behavior and routes that opt out rather than adding one-off media typography.

Preserve focus-visible, disabled, hover, data-state, reduced-motion, and high-contrast-relevant states already supplied by a primitive. A visually correct static class is not sufficient for an interactive control.

## Verification

For a shared token or primitive change, check normal and dark class themes, keyboard focus, narrow widths, long translated copy, and affected portals. Do not rely on an arbitrary value as a quick local fix when a layout or ownership issue remains.

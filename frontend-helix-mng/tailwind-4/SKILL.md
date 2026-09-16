---
name: tailwind-4
description: Use in helix-terminal-fe for Tailwind CSS 4 styling, semantic tokens, typography roles, responsive layout, and theme behavior. Follow the design adoption scope recorded in DESIGN.md and the existing design/styles sources.
license: Apache-2.0
metadata:
  author: m2
  version: '1.1'
  target_project: helix-terminal-fe
---

# Tailwind CSS 4 in Helix

Paths refer to the target codebase. Read `AGENTS.md` and `DESIGN.md` for the fixed design source, adopted frontend scope and engineering mappings, then the relevant canonical example. The referenced design source owns same-category definitions; local mappings and frozen examples do not independently approve conflicting values. Do not silently adopt a newer source revision.

## Theme sources

- `src/index.css` imports the style files.
- `src/design/styles/tokens.css` defines runtime variables; `globals.css` imports Tailwind, defines the dark variant, maps `@theme inline`, and supplies global styles.
- `build/vite/plugin/index.ts` configures the Tailwind Vite plugin. Do not invent a separate plugin file or treat `tailwind.config.ts` as the default token authority.
- `src/design/theme/AppThemeProvider.tsx` resolves light/dark/system mode and applies the root class/data attributes. Preserve that owner and the existing storage behavior.

## Class and token choices

Prefer existing semantic utilities for surfaces, text, borders and interaction states. Use static `className` for static classes and `cn` from `@/shared/lib/utils` for conditional/conflicting classes.

Do not bypass an existing semantic color with arbitrary hex values or `bg-[var(...)]`. Library-provided geometry variables and genuinely runtime-derived values are different: keep these narrow, typed, and local when no suitable utility exists.

Reuse a defined token before adding one. A feature-level styling task does not authorize a new theme, global stacking scale or changed primitive contract.

## Typography and layout

Use the Typography roles and applicability recorded by `DESIGN.md` and AGENTS. Respect its distinction between existing engineering conventions and completed source alignment; color acceptance does not prove typography or geometry alignment. Record conflicts for the approved scope rather than expanding a page task into a global design migration.

Inspect the root-font breakpoints in `globals.css` and the existing PostCSS conversion before changing responsive sizing. Do not introduce another project's route-responsive-rem flags or invent route-specific opt-outs.

Use standard spacing/sizing utilities when equivalent. Verify supported widths, bilingual length, wrapping/truncation, overflow, panel resizing where applicable, and the placement of portals in the real page.

## Verification

Preserve focus-visible, hover, disabled and data-state behavior. Check both resolved themes for changed tokens/primitives and keyboard focus for changed controls.

CSS or visual claims need browser evidence where relevant; a passing unit test is not a layout check. Share the page's existing visual and interaction evidence with the UI/i18n Skills, and run the remaining checks required by AGENTS once.

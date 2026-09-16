---
name: i18next
description: Use in helix-terminal-fe for product copy, translation resources, locale switching, localized errors, and accessible labels. Follow the existing shared/locales registration and Shell locale flow.
license: Apache-2.0
metadata:
  author: m2
  version: '1.1'
  target_project: helix-terminal-fe
---

# Internationalization in Helix

All paths refer to the target codebase. Inspect `src/shared/locales/index.ts` and the affected namespace before adding copy.

## Resource and locale ownership

`src/app/providers/i18n/I18nProvider.tsx` imports the shared initializer. Resources use explicit imports and namespace registration for `zh-CN` and `en-US`; they are not discovered by a glob.

- Add matching keys to both language files in `src/shared/locales`. Register a new namespace in the initializer only when an existing feature namespace cannot own it.
- Use stable semantic keys, with the namespace passed to `useTranslation`. Preserve nested-key behavior and `ignoreJSONStructure: false`.
- `src/modules/shell/hooks/useShellLocale.ts` writes `mng_locale`, calls `changeLanguage`, and synchronizes the document language/data attribute. Reuse this flow instead of adding independent storage or initialization.
- The initializer normalizes language forms. Do not rename resource directories or storage keys while adding translations.
- Do not assume a Day.js locale synchronization listener exists; inspect any formatter being changed. Use the current locale with Intl or the actual established formatter.

## Product copy

Translate visible text and semantic accessible names: buttons, placeholders, validation, errors, empty/loading states, dialogs, notifications and icon-only control labels. Use consistent placeholders and plural rules for dynamic values.

Use the existing `errorCode` / `sysApi` namespaces when they fit an API error. Unknown server errors need a safe localized fallback; do not treat arbitrary backend strings as translation keys or HTML.

Keep translations as React text. Interpolation uses `escapeValue: false` because React escapes text; it does not make `dangerouslySetInnerHTML` safe. Use `Trans` only when controlled rich-text composition is needed.

Presentation belongs at the UI boundary. Stores and API modules expose data or stable errors rather than hardcoded translated UI sentences.

## Verification

Use `test/shared/locales/index.test.ts` when changing registration or fallback behavior. Check both languages, placeholders, long copy and accessible labels for touched UI. Test the Shell language flow when changing persistence; do not require a language-switch test for every unrelated logic change.

Share localization checks with the page's existing interaction/visual pass instead of creating a second full UI verification workflow.

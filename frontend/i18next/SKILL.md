---
name: i18next
description: Internationalization conventions for user-visible React UI in this Vite SPA. Use when adding copy, localized errors, translation resources, or locale-aware date and number presentation.
license: Apache-2.0
metadata:
  author: m2
  version: '2.1'
---

# i18next in this project

All user-visible product text belongs in the translation resources. The app initializes i18next through the import of @/locales in src/main.tsx; the project wrapper lives in src/locales/index.ts.

## Project behavior

- Translation modules are discovered eagerly with import.meta.glob. A language module contributes its message object to resources[locale].
- The initializer reads the established mng_locale localStorage key. This repository has no production writer for that key, so preserve compatibility and trace its owner before changing locale persistence.
- The initializer normalizes underscore and hyphen locale forms and synchronizes the Day.js locale when i18next emits languageChanged.
- A translation resource path determines its namespace. Add paired English and zh_CN resource entries using the same key structure.
- In React components, obtain t from useTranslation with the namespace that owns the copy. Keep a feature's keys close to its resource file and use stable, semantic key names rather than English sentences as keys.

Use interpolation such as {{name}} and {{count}}. Translation interpolation has escapeValue disabled because React escapes text nodes; therefore translation values must stay React text, not be injected with dangerouslySetInnerHTML or treated as arbitrary HTML. Use Trans only when a fixed, code-controlled component or tag must be embedded in otherwise translated text.

## Usage boundaries

- Localize titles, buttons, placeholders, empty and loading states, validation feedback, dialog/toast text, aria labels, and user-facing error messages.
- Prefer existing errorCode mappings for known backend errors. Give unknown or dynamic failures a safe translated fallback; do not turn raw server text into a translation key or render it as HTML.
- Day.js locale synchronization only localizes Day.js. For plain dates, times, numbers, currencies, and plural-sensitive output, use an appropriate existing formatter or Intl with the current locale.
- Do not create casts that pretend the translation hook has stronger generated key types. A fully typed resource manifest is a separate project, not a local workaround.

## Adding or changing resources

1. Find the existing feature namespace and add the same key to en and zh_CN.
2. Use t in the component rather than hardcoded JSX or logic strings.
3. Keep placeholders consistent with the interpolation names used by callers.
4. Verify a language switch, long text, fallback behavior, and any locale-aware date/number output affected by the change.

Do not introduce a second locale persistence path, call i18next.init from a feature, or assume Day.js localizes all browser formatting automatically.

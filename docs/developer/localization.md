# Localization

Catalogs are [Project Fluent](https://projectfluent.org/) files in `locales/`:

- `en.ftl` is the source locale — every key's home.
- `de`, `es`, `fr`, `ja`, `pt-BR`, `ru`, `zh-Hans` ship alongside it.

Missing keys in a non-English catalog fall back to the English source per-message, so partial translations are safe to ship and complete over time. The loader/lookup (`src/i18n/index.mjs`) follows the system locale and exposes `t(key)` to the CLI and TUI; strings are grouped by surface (TUI panes/actions first, then CLI messages).

## Adding a locale

1. Copy `locales/en.ftl` to `locales/<tag>.ftl` (BCP-47 tag, e.g. `it.ftl`).
2. Translate values; keep message IDs and placeholders unchanged.
3. Add the tag to the shipped-locale list the loader consults (and the README's language list).

## Adding a message

Add the key to `locales/en.ftl` first (source of truth), then to the other catalogs as translations land — fallback covers the gap. Keep wording/register per-locale; never copy English-shaped strings into another catalog untranslated as a "translation".

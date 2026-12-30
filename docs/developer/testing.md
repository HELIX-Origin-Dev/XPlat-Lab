# Testing

```
npm test            # node scripts/test.mjs
```

The suite is dependency-free (`node:test`) and covers the pure core headlessly: catalog shape, checksum parsing, quoting, key decoding, TUI state and frame geometry, and localization. It needs no hypervisor and runs anywhere Node 20+ runs.

## Rules

- **VM lifecycle checks run on hosts only — never boot a VM inside another VM.** Lifecycle verification (fetch/create/start/run/stop against real backends) is a manual host pass, like the local lab itself; CI proves the pure core, hosts prove the machines.
- Guests are on-demand: boot → verify → stop. Never leave test instances running, and never commit images or guest state.
- Markdown in this repo is hard-wrap formatted: run `npm run format:md` after editing docs (single-line paragraphs/lists; the formatter is `scripts/format-md.mjs`).

# TUI

```
./bin/xplat tui
# or: node scripts/tui.mjs   /   npm run tui
```

A three-pane terminal control surface over the same command surface as the CLI:

- **Left — ACTIONS:** the verb list; navigate with arrow keys and confirm to run.
- **Right — DETAILS & STATUS:** help and live status for the highlighted action (doctor findings, instance state, backend availability).
- **Below — CONSOLE:** the streaming log of the running action's own output, its structured lines landing in the TUI as child processes produce them.

The TUI follows your system locale (English, German, French, Spanish, Brazilian Portuguese, Japanese, Simplified Chinese, Russian) with per-message fallback to English — see [localization](../developer/localization.md) for how catalogs work.

Everything the TUI does, the CLI does identically (`doctor`, `fetch`, `create`, `start`, `wait`, `run`, `cp`, `screenshot`, `stop`, `reset` — see the [CLI reference](cli-reference.md)); the TUI is a control surface over the same `src/cli.mjs` dispatch, not a separate implementation.

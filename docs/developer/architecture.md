# Architecture

Dependency-light Node.js (ES modules, no build step). The layout is one responsibility per file:

```
bin/                  per-OS native launchers: xplat (linux/macOS), xplat.ps1, xplat.cmd
scripts/
  vm.mjs              thin entry -> src/cli.mjs main()
  tui.mjs             thin entry -> src/tui/app.mjs
  test.mjs            unit-test entry (node:test)
src/
  cli.mjs             command dispatch — the one verb surface over all backends
  config.mjs          instance catalog, layout resolution (env > xplat.local.json > defaults)
  doctor.mjs          host OS / hypervisor / backend tool inspection
  images.mjs          checksum-verified image fetch + cache repair
  visual.mjs          headless screenshot capture
  backends/           qemu.mjs (default), docker.mjs, android.mjs, index.mjs (selection)
  platform/           linux.mjs, macos.mjs, windows.mjs (tool/binary discovery)
  tui/                app.mjs (loop), keys.mjs (key decoding; shared @helix-origin-dev/helix-tui engine), render.mjs, state.mjs, theme.mjs
  i18n/               locale loading + t() lookup over Fluent catalogs
locales/              *.ftl catalogs (en source; de, es, fr, ja, pt-BR, ru, zh-Hans)
examples/github-workflows/   copyable sandbox workflows (.example)
```

## Principles

- **One command surface, every backend.** `doctor`, `fetch`, `create`, `start`, `wait`, `status`, `run`, `cp`, `screenshot`, `ssh`, `stop`, `reset` dispatch identically regardless of executor; backends differ only in how verbs are carried out.
- **QEMU is ground truth.** Containers and emulators are faster; QEMU is the verification signal for filesystem/kernel/packaging behaviour.
- **Nothing huge in the repo.** Images download on demand and are verified against the distro's published checksums (`images.mjs`); instance state and caches live outside the source tree (`~/.xplat/` by default).
- **Pure core, thin shells.** Decision math (catalog shape, checksum parsing, quoting, key decoding, TUI state/render geometry, localization) lives in pure modules unit-tested headlessly; OS/hypervisor process spawning stays at the edges (`platform/`, `backends/`).

## Configuration resolution

Layout (QEMU dir, cache dir, instances dir) resolves in order: environment (`XPLAT_QEMU_DIR`, `XPLAT_CACHE_DIR`, `XPLAT_INSTANCES_DIR`), then `xplat.local.json` beside the repository root (gitignored, per-machine), then portable defaults (`~/.xplat/{cache,instances}`, QEMU from PATH). Instances are entries in `INSTANCES` (`src/config.mjs`); the default instance is `ubuntu`.

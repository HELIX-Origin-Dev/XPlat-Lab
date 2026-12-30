# XPlat Lab documentation

Fetchable, checksum-verified cross-platform test environments that run from any command line — QEMU virtual machines (Linux and Windows) by default, containers (Docker or Podman) and headless Android emulators (AVD) on request.

## User documentation

- [Getting started](user/getting-started.md) — requirements, first boot, launchers, and the on-demand guest discipline.
- [CLI reference](user/cli-reference.md) — the two axes (`--instance`, `--backend`) and every verb.
- [TUI](user/tui.md) — the three-pane terminal control surface.
- [Instances and backends](user/instances-and-backends.md) — named instances, QEMU/Docker/Android, checksum-verified image fetching.
- [GitHub sandbox workflows](user/github-sandbox-workflows.md) — copyable `.example` workflows for verification on GitHub-hosted runners.

## Developer documentation

- [Architecture](developer/architecture.md) — repository layout, launchers, backends, and where state lives.
- [Testing](developer/testing.md) — the dependency-free unit suite and the host-only VM lifecycle rule.
- [Localization](developer/localization.md) — Fluent catalogs, fallback, and adding a locale.
- [Releases](developer/releases.md) — the single version source and change discipline.

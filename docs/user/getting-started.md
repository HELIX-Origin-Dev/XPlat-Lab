# Getting started

## Requirements

- Node.js 20+
- One backend: QEMU, Docker, Podman, or the Android SDK
- OpenSSH and curl
- On Linux/macOS/Windows the native launchers automatically locate host tools and hardware acceleration (KVM/HVF/WHPX, with `tcg` fallback)

## First run

```
./bin/xplat doctor                   # check host OS, hypervisor & tools
./bin/xplat fetch                    # download + verify the images
./bin/xplat create                   # prepare the ubuntu instance
./bin/xplat start                    # boot it
./bin/xplat wait                     # block until it answers
./bin/xplat run uname -a             # run anything inside it
./bin/xplat cp ./file guest:/tmp/f   # copy host <-> guest
./bin/xplat screenshot out.png       # capture headless PNG snapshot
./bin/xplat stop                     # shut it down
```

On Windows, use `.\bin\xplat.ps1` (PowerShell 5.1 & 7+) or `bin\xplat.cmd` (CMD) — or invoke `node scripts/vm.mjs` directly on any platform. The npm aliases are equivalent: `npm run vm -- <args>`, `npm run doctor`, `npm run tui`, `npm test`.

`doctor` is always the first step on a new machine: it inspects the host OS, hypervisor, and backend tools and tells you exactly what is missing before you download anything.

## Configuration and data locations

Nothing huge lives in the repository: cloud images are fetched and verified at first use, and instance state lives outside the source tree. Resolution order for layout (environment, then `xplat.local.json` beside the repository root, then portable defaults):

- `XPLAT_QEMU_DIR` — QEMU binary directory (default: found on PATH)
- `XPLAT_CACHE_DIR` — image cache (portable default: `~/.xplat/cache`)
- `XPLAT_INSTANCES_DIR` — instance state root (portable default: `~/.xplat/instances`)

`xplat.local.json` (gitignored) is the per-machine layout file — e.g. keeping caches on a secondary drive.

## Keeping guests on-demand

Boot → verify → stop. Guests are ephemeral verification environments, not long-running services: shut instances down when the test concludes, and never commit images or guest state to the repository.

## GitHub-hosted alternative

When local VMs are unavailable (no hypervisor, CI-only verification), use the copyable GitHub sandbox workflows in [`examples/github-workflows/`](github-sandbox-workflows.md) — the same on-demand pattern on GitHub-hosted runners.

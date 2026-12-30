# Instances and backends

## Named instances

Instances are named and independent — each gets its own directory under the instances root (`~/.xplat/instances` by default, overridable via `XPLAT_INSTANCES_DIR` or `xplat.local.json`). Built-in names include `ubuntu` (the default), `debian`, `fedora`, arm64 variants, `windows`, and `android`; a multi-VM setup is just more names:

```
./bin/xplat --instance debian create
./bin/xplat --instance ubuntu start
```

`reset` discards one instance's state (re-provisioned on next `create`) without touching the others or the image cache.

## Backends

- **QEMU (default)** — a real VM with a real kernel and a real block filesystem: ground truth for filename semantics, packaging (AppImage, .deb), and kernel behaviour. Hardware acceleration (KVM/HVF/WHPX) is located automatically, with `tcg` software fallback.
- **Docker / Podman** — the same verbs against containers (no kernel fidelity, much faster cycles).
- **Android (AVD)** — headless Android emulator instances for app verification.

Select per invocation with `--backend`, or per instance in configuration. See the [CLI reference](cli-reference.md) for the shared verb surface.

## Images: fetched, verified, cached

Nothing huge ships in the repository. `fetch` downloads cloud images on demand and verifies each against the distro's own published checksum listing before it is ever used — SHA-512 when the listing hashes at 128 hex chars, SHA-256 otherwise. A cached image whose checksum no longer matches is re-downloaded (repair, not trust). `images` shows what is cached; the cache lives outside the source tree (`~/.xplat/cache` by default, `XPLAT_CACHE_DIR` to move it — e.g. onto a larger secondary drive via `xplat.local.json`).

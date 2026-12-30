# CLI reference

One tool, two axes:

- `--instance ubuntu|debian|…` — which VM (the optional multi-VM structure; default `ubuntu`)
- `--backend qemu|docker|…` — which executor (QEMU is ground truth; see [instances and backends](instances-and-backends.md))

## Commands

| Command | What it does |
|---|---|
| `fetch [images…]` | Download + checksum-verify cloud images (all catalog entries when none named); none live in the repo |
| `images` | Show what is cached locally |
| `create` | Prepare an instance (keys, seed, disk overlay / container) |
| `start` | Boot it |
| `wait [seconds]` | Block until it answers (default timeout 420s) |
| `status` | Is it up? |
| `stop` | Graceful shutdown |
| `reset` | Discard the instance state (re-provisions on next `create`) |
| `run [--cwd <dir>] <command…>` | Run a command inside the instance |
| `cp\|copy <host> guest:<path>` (and reverse) | Copy files between host and guest |
| `ssh` | Interactive shell in the instance |
| `screenshot <out.png>` | Capture a headless PNG snapshot |
| `doctor` | Inspect host OS, hypervisor, and backend tools |
| `tui` | Open the three-pane terminal UI (see [TUI](tui.md)) |
| `serve` | Internal: the cloud-init seed server spawned by `start` — not a user command |

## Examples

```
./bin/xplat doctor
./bin/xplat --instance debian fetch
./bin/xplat --instance debian create
./bin/xplat --instance debian start
./bin/xplat --instance debian wait
./bin/xplat --instance debian run uname -a
./bin/xplat --backend docker run cat /etc/os-release
./bin/xplat screenshot out.png
./bin/xplat stop
```

The same verbs work for every backend; only the executor changes. VM lifecycle checks run on hosts only — never boot a VM inside another VM.

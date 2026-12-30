# GitHub sandbox workflows

Optional GitHub-hosted alternatives to the local XPlat Lab VMs. They exist for the cases where local VMs can't run (no hypervisor access, CI-only verification, a second opinion from a clean runner): copy one into your own repository's `.github/workflows/` directory, drop the `.example` suffix, and dispatch it manually — they never trigger on push or pull request.

Source copies ship with XPlat Lab at [`examples/github-workflows/`](../../examples/github-workflows/):

- `linux-sandbox.yml.example` — on-demand manual Linux runner for ad-hoc verification and headless visual snapshots (Xvfb + scrot). Any PNG written to `$SNAPSHOT_DIR` (or via the preloaded `xplat_snap <name>` helper) is uploaded as a workflow artifact. Inputs: `command` (shell command to run), `runner` (ubuntu-24.04 / ubuntu-22.04 / ubuntu-24.04-arm), `visual` (start headless Xvfb :99 and enable `xplat_snap`), `interactive` (open an interactive tmate SSH session after the command via `mxschmitt/action-tmate`).
- `android-sandbox.yml.example` — headless Android AVD (`-no-window -gpu swiftshader_indirect`) with visual snapshots via `adb exec-out screencap -p`. Inputs: `command` (run against the emulator), `api_level` (35 / 34 / 33).

## Usage

1. Copy the `.example` file(s) into your repository as `.github/workflows/<name>.yml` (remove the `.example` suffix).
2. In the Actions tab, pick the sandbox workflow and choose **Run workflow**.
3. For visual checks, dispatch the Linux sandbox with `visual: true` and capture with `xplat_snap <name>` (or write PNGs into `$SNAPSHOT_DIR`); download the `linux-snapshots-<run_id>` artifact afterwards.
4. For interactive debugging, dispatch with `interactive: true` and connect to the tmate SSH session printed in the log.

Both workflows are manual-dispatch only, read-only (`contents: read`), and keep guests on-demand exactly like the local VMs: boot → verify → finish. Snapshot artifacts expire after 7 days.

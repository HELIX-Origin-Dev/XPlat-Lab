# Contributing to XPlat Lab

Thanks for your interest in XPlat Lab, part of HELIX Origin.

XPlat Lab provides reproducible VM, container, and Android test environments with checksum-verified images.

## Reporting issues

- **App bugs, feature requests, and app requests** go to the [Release Hub](https://github.com/HELIX-Origin-Dev/Release-Hub) — HELIX Origin's public support hub.
- **Defects in this repository itself** (build, packaging, docs) can be filed as issues here.
- **Vulnerabilities:** please do not open public issues — follow [SECURITY.md](SECURITY.md).

## Development

- Boot guests on demand for actual test work, sequentially — never commit images or guest state.
- Keep the one-verb (`xplat`) command surface uniform across backends.
- Full documentation lives at [docs.helix-origin.club](https://docs.helix-origin.club/).
- HELIX Origin engineering standards (naming, modularity, security, verification) apply — see the [HELIX Standards](https://github.com/HELIX-Origin-Dev/HELIX-Standards) repository.
- Run the relevant checks for your change (typecheck, tests, release gate where the repo has one) and report what you ran versus what remains unverified.

## Pull requests

- Keep changes focused and purpose-named; match the surrounding code's structure and conventions.
- Describe what changed and how you verified it (commands and outcomes).
- By contributing, you agree your contributions are licensed under the project's MIT license and follow the [Code of Conduct](CODE_OF_CONDUCT.md).

# Releases

- The root `VERSION` file is the single version source; everything else derives from it.
- `CHANGELOG.md` follows Keep a Changelog + SemVer: work lands under `Unreleased`, dated sections are cut at release time.
- Version bumps are asset-driven: changes that ship in release assets (including packaging) bump in the same change, recorded under `Unreleased`; tags/releases are cut only at release time.
- Published versions are never reused or lowered; check published releases before declaring a new one.
- Markdown is hard-wrap formatted (`npm run format:md`) — keep paragraphs and list items on single lines.

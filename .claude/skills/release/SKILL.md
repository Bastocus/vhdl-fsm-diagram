---
name: release
description: Package the VHDL FSM Diagram extension as a VSIX and publish a GitHub release. Use when packaging, checking .vscodeignore, or when the user explicitly asks to release/publish a version.
---

# Packaging & releasing the VSIX

**Never trigger a release autonomously** — only when the user explicitly asks for it.

## Packaging (.vscodeignore)

The VSIX must **not** include source (`src/`, `test/`, `docs/`), build configs, or `.claude/`
(local settings may contain secrets) — only `LICENSE`, `README.md`, `media/`, `out/*.js`, and
`package.json`. Keep `.vscodeignore` up to date and spot-check with `npx vsce ls` after changes
to packaging-related files.

## Releasing to GitHub

Releases are handled entirely by the GitHub Actions workflow at `.github/workflows/release.yml`.
No local VSIX build is needed.

### Steps

1. **Bump the version** in `package.json`, run compile + test, commit and push to `main`.
2. **Trigger the release workflow** from the GitHub Actions UI: go to Actions → "Release" →
   "Run workflow", enter the tag (e.g. `v1.0.3`) and release title, click Run.
3. **Verify** the release at `https://github.com/Bastocus/vhdl-fsm-diagram/releases`.

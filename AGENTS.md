# Agent Guide

This repo builds the Live Miracles website (<https://live-miracles.github.io/>): project pages
rendered from other repos' READMEs and `docs/`, plus the blog in `blog/`. See
[README.md](README.md) for how projects are listed and [blog/README.md](blog/README.md) for the blog.

- Other repos' CI runs `scripts/check-docs.js` from here, so a stricter check can fail them.
- `skills/` is shared by Claude Code and Codex through symlinks; add new skills there.
- [`docs/agents/issue-tracker.md`](docs/agents/issue-tracker.md): GitHub Issues.

Before committing, run `npx prettier --check .` and `npm test`, and `npm run build` for any change to
`scripts/` or `ui/`. Never push unless the user asks.

---
title: AGENTS.md - astro-blog-tutorial
created: 2026-11-13
updated: 2026-11-13
tags: [agents, entrypoint]
---

# AGENTS.md - astro-blog-tutorial

Tutorial project from the official Astro "build a blog" course, started from the minimal starter. It is learning material, not the live site. The real site is `mikes-blog` (sibling folder).

## Shared rules (read before changes)

Read `_meta/shared-rules.md` and `_meta/USER.md` before making changes. Resolve `_meta` from the actual checkout, in this order: `../../_meta/` (grouped Mac layout, where this repo sits at `Developer/astro/astro-blog-tutorial`), then `../_meta/` (flat VPS layout), then the `_meta` folder already open in the multi-root workspace. If none is reachable, ask for its location before changing files; do not clone or move repos to satisfy the reference. These are explicit read instructions, not automatic imports. This file's own boundaries and verification steps still apply.

## Orientation (read first)

- [README.md](./README.md) - the stock Astro starter readme with the npm commands.
- `src/pages/` - routes; `public/` - static assets; `astro.config.mjs` - config.

## Boundaries

- Keep tutorial experiments here. Do not copy code into `mikes-blog` or deploy this project unless Mike asks.
- Mike is working through the tutorial to learn. Explain changes step by step and prefer small edits over finished solutions.
- Never commit `node_modules/`, `dist/`, or `.astro/` (already ignored).

## Commands

- `npm install` - install dependencies.
- `npm run dev` - dev server at `localhost:4321`.
- `npm run build` - production build to `dist/`.

## Verification

- After code changes run `npm run build` and report the real result. If dependencies are not installed or the build was not run, say so.

## Sync

- Remote: `chikaramike/astro-blog-tutorial`, branch `main`. Laptop only. See [the sync checklist](../../_meta/docs/machine/sync-checklist.md).

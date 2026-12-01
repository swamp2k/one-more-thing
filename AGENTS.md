# One More Thing — Agent Instructions

`AGENTS.md` is the single source of truth for agent guidance in this repository (`CLAUDE.md` imports `@AGENTS.md`).

## Project Overview

- **App:** *One More Thing* (`one-more-thing` v0.4.0 in `package.json`), a mobile-first, offline-capable PWA adventure game.
- **Stack:** Zero runtime dependencies and no build step (`"type": "module"`). Plain HTML (`index.html`), CSS (`styles.css`, `expansion.css`, `people.css`), and vanilla ES modules in `src/`.
- **Persistence & PWA:** `localStorage` state with save migration across v0.1–v0.4; service worker in `sw.js` and manifest in `manifest.webmanifest`. No Cloudflare Wrangler config or server bindings exist in the repo.

## Commands

- `npm run check` — Syntax-check all JS modules (`src/*.js` and `sw.js`) via `node --check`.
- `npm test` — Run all `tests/*.test.mjs` suites using Node's built-in test runner (`node --test`).
- `python3 -m http.server 8080` — Serve the app locally at `http://localhost:8080` (any static file server works).
- **CI:** `.github/workflows/validate.yml` runs `npm run check` and `npm test` on Node 22 for pull requests and pushes to `main`.

## Repository Layout

- `index.html`, `styles.css`, `expansion.css`, `people.css`, `manifest.webmanifest`, `sw.js`, `assets/icon.svg` — PWA shell and static assets.
- `src/` — `app.js` (UI & `localStorage`), `runtime.js` (v0.4 combined engine/content), `engine.js` (core engine & migration), `opening.js` (randomized persistent opening), `game-data.js`, `expansion-data.js`, `world-data.js`, `people-data.js`.
- `tests/` — `content-integrity.test.mjs`, `engine.test.mjs`, `expansion.test.mjs`, `opening.test.mjs`, `people.test.mjs`, `world.test.mjs`.
- `DESIGN_BIBLE.md` — Design constitution, mechanics, and product rules.
- `README.md` — Playable slice summary and local run/test instructions.
- `NOW.md` — Session bookmark.
- `docs/AGENT_LOG.md` — Append-only handoff and change log.

## Session Continuity

- Read `NOW.md` and `docs/AGENT_LOG.md` at the start of every session.
- Before ending a session or handing off work, update `NOW.md` (preserving relevant context and marking uncertainty) and append a concise entry to `docs/AGENT_LOG.md`.

## Workflow & Engineering Rules

- Develop on feature branches; keep `main` playable.
- **Product rule** (see `README.md` and `DESIGN_BIBLE.md`): every milestone must end in something perceptibly more playable on a phone; do not build foundations for foundations.
- Preserve zero runtime dependencies unless explicitly changing project architecture.
- If adding, renaming, or removing static files or modules, update `sw.js` (`ASSETS` and `CACHE` version) and `package.json` (`check` script) to match.
- Preserve `localStorage` save migration compatibility for existing player saves.

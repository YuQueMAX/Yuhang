# 🏝️ Yuhang · Explore Every Digital Island

[English](README.md) | [简体中文](README.zh-CN.md)

[![MITNC Pulse](https://mitncpulse.dev/badges/1244790247.svg)](https://mitncpulse.dev/#repo/YuQueMAX/Yuhang)

Yuhang is a **local-first, zero-build** bookmark navigation hub that organizes your favorite websites into tagged "digital islands," with search, favorites, personal links, workspaces, a to-do app, and interactive character pages.

> No backend required by default: simply open `web/index.html` in your browser to start.

## Features

- Multi-tag site directory, fuzzy search, and direct URL navigation
- Favorites, recent visits, workspaces, and personal links (stored locally in the browser)
- 9 themes × 7 accent colors, synchronized across all pages
- **Yushi To-Do**: priorities, tags, filters, calendar / board / timeline views
- **Yumi** character showcase and interactive growth page
- Full-screen start page, quick links, wallpapers, and multi-engine search
- Pure frontend toolbox, in-site trending searches, and PWA offline shell
- Manifest V3 browser extension MVP to save the current page to Yuhang

## Entry Pages

| Page | Path | Purpose |
| --- | --- | --- |
| Main Hub | `web/index.html` | Navigation, search, and favorites |
| Yushi To-Do | `web/todo.html` | Local task manager |
| Yumi | `web/ip.html` | Character gallery and interaction |
| Lore | `web/story.html` | Worldbuilding story |
| Admin | `web/admin.html` | Local site directory editor and exporter |

## Quick Start

### Direct Use

Open `web/index.html` directly in Chrome or Edge.

### Local Preview

To test PWA, Service Worker, or local admin features, serve `web/` from the repo root:

```bash
npx serve web
# or
python -m http.server 8080 -d web
```

Then open the local URL in your browser.

## Data Management

- `data/sites.tsv`: raw site directory data.
- `web/data/sites.js`: compiled directory loaded by the web app.
- `web/js/sites-lib.js`: TSV parsing, deduplication, categorization, validation, and serialization.
- Export `sites.js` from the admin page, or edit the TSV and rebuild:

```bash
node scripts/build.mjs
```

## Tests

```bash
node scripts/smoke-app.mjs
node scripts/smoke-admin.mjs
node scripts/test-search.mjs
node scripts/test-roundtrip.mjs
node scripts/test-upgrades.mjs
```

## Project Structure

```text
web/                  Static site (deploy this directory)
  index.html          Main navigation hub
  todo.html           Yushi to-do app
  ip.html             Yumi character page
  story.html          Worldbuilding story
  css/                Page and theme stylesheets
  js/                 Vanilla JavaScript modules
  data/sites.js       Built site directory
scripts/              Build, validation, and regression test scripts
data/sites.tsv        Raw site catalog data
extension/            Manifest V3 browser extension MVP
docs/                 Module docs and data schemas
```

## Deployment

This is a static project. Deploy the `web/` directory to GitHub Pages, Netlify, Vercel, object storage, or any static host. See `DEPLOY.md` for details.

## Privacy & Security

- No server secrets, personal emails, private API configs, or user data are committed.
- Favorites, to-dos, history, and personal links are stored locally in your browser's `localStorage`.
- Network checks in `web/js/integrations.js` are disabled by default and only run when explicitly enabled with a public URL.
- `.env`, private keys, and local build artifacts are ignored; use local env vars or host secrets if you connect your own backend.

## Community

Official QQ Group: **1001012133**

## License

This project is for **non-commercial use only**. Commercial use is strictly prohibited. The site directory is provided for learning, organization, and personal navigation—please respect the terms of service, licenses, and applicable laws of third-party websites.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static photography portfolio for Butalia Media Photography (family portraits, headshots, kids, events in Los Angeles). Built on the Modak photography template (Bootstrap + jQuery). Deployed to GitHub Pages at photography.butaliamedia.com (see `CNAME`) — pushing to `main` deploys.

There is no build step, no linter and no test suite. Edit HTML/CSS/JS directly and check pages in a browser (desktop and mobile widths).

```bash
python -m http.server 8000   # or: npx serve
```

## Pages

- `index.html` — the main site: one long page with scroll-spy sections (home, about, services, portfolio, pricing, contact). Pricing tiers are hardcoded here; read the HTML for current prices rather than trusting any doc.
- `about.html`, `service-fam.html`, `contact.html` — standalone pages. Contact goes through a Google Form (`https://forms.gle/uikf3bp62a6VaZ8d8`); keep that link consistent across pages.
- `butaliamoments.html` (2024) and `beckFamFun2024.html` — portfolio galleries with images written directly into the HTML.
- `butaliamoments2025.html` — the 2025 gallery, which is **data-driven** (see below).
- `modak-template-org/` — original template, reference only.

All pages share `assets/css/{bootstrap.min,plugins,style,responsive,color}.css` and `assets/js/{jquery.min,bootstrap.min,plugins,custom}.js`. `style.css` holds main styles, `responsive.css` breakpoints, `color.css` the color scheme. Keep new markup on the template's `dtr-*` class conventions (e.g. `dtr-portfolio-item`, `dtr-portfolio-caption`).

## 2025 Gallery Pipeline

The 2025 gallery separates photos, data and rendering:

1. **Photos** live in `butaliamoments/2025/`, named `2025_<category>_<MM>_<NN>[suffix].jpeg` (e.g. `2025_family_09_01a.jpeg`). The filename category matches the data key, except that `dance` files go under the `dance-studio` key.
2. **Data**: `butaliamoments/2025/portfolios-2025.js` sets `window.portfolios2025 = { "<category>": [{ src, caption }, ...] }`, with keys `highlights`, `dance-studio`, `kids`, `travels`, `friends`, `family`, `grandparents`, `date-nights`. Order in the array is display order.
3. **Rendering**: an inline script at the bottom of `butaliamoments2025.html` calls `renderPortfolioGridFromItems(containerId, items)` once per category, building `dtr-portfolio-item` cards and wiring Magnific Popup lightboxes. Adding a category means adding a key to the data file, a container `div` in the page, and a render call.
4. **Editing captions/order**: open `butaliamoments/2025/portfolio-editor.html` (via the local server). It loads `portfolios-2025.js`, lets you edit in the browser, and downloads a replacement `portfolios-2025.js` to drop back into the folder.

After changing `portfolios-2025.js`, bump its `?v=` query in `butaliamoments2025.html` so browsers don't serve a cached copy.

### Gemini tagging script (optional)

`butaliamoments/geminiTagger/gemini-tag-images.js` sends photos to Gemini to fill in `description`/`tags`/`type` in a plan JSON (`moments-2025-plan.json`; the `rename-plan*.json` files are older planning artifacts). Needs `butaliamoments/.env` (gitignored) with `GEMINI_API_KEY` and `GEMINI_MODEL`.

Gotchas: there is no `package.json` despite what `README.md` says, so `dotenv` and `@google/generative-ai` must be installed by hand; and the script's default plan path (`geminiTagger/<year>/moments-<year>-plan.json`) doesn't exist, so always pass `--plan`:

```bash
node butaliamoments/geminiTagger/gemini-tag-images.js \
  --plan butaliamoments/geminiTagger/moments-2025-plan.json \
  --limit 50 --offset 0 --sleep-ms 250   # also: --dry-run, --include-reviewed, --year
```

By default it only processes items still missing data. Its output is not wired into the site automatically; captions reach the page only through `portfolios-2025.js`.

## Cache Busting

CSS/JS links on the gallery pages carry `?v=YYYYMMDD` (or `?v=N`) query strings, and `butaliamoments.html` also sets no-cache meta tags. When you change a shared CSS/JS file or the 2025 data file, increment the version on the pages that reference it.

## Conventions

- 2-space indentation in HTML/CSS/JS; lowercase hyphenated names for new pages and assets.
- Commit messages in this repo are short and lowercase (e.g. `fixes`, `2025 moments`).
- `AGENTS.md` carries the same guidelines for other coding agents. Keep the two in sync when conventions change.

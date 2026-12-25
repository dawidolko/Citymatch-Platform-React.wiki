# Architecture

A monthly job gathers indicators from four public sources, aligns them to one city list, and writes snapshots into `data/`. React Router prerenders every page at build time; the ranking is computed in the browser.

Repo docs: [.docs/architecture.md](https://github.com/dawidolko/Citymatch-Platform-React/blob/main/.docs/architecture.md), [.docs/data-sources.md](https://github.com/dawidolko/Citymatch-Platform-React/blob/main/.docs/data-sources.md).

## Folder structure

```text
.github/workflows/   deploy.yml, fetch-data.yml
.tools/scripts/      check-secrets, brand and hero images, screenshots
data/                gus-bdl.json, eurostat-urban-audit.json, nbp-housing.json, cities.json (committed)
lang/                pl.json, en.json
public/              CNAME, .nojekyll, robots.txt, llms.txt, icons, a11y panel, credits.json
scripts/
  fetch/             gus-bdl.mjs, eurostat-urban-audit.mjs, nbp-housing.mjs, gios-air.mjs, lib/
  build-cities.mjs   joins the source snapshots into data/cities.json
  postbuild.mjs      404.html, sitemap.xml, CSP and referrer meta tags, required-file checks
  redirects.mjs
src/
  root.tsx, routes.ts
  routes/            home, cities, city, compare, sqm (square metres), data, support, accessibility, not-found
  components/        WeightPanel, Podium, RankList, Skyline, Chart, Hero, Header, Footer ...
  lib/               ranking.ts, criteria.ts, data.server.ts, i18n, seo, json-ld, paths
tests/               unit/ (Vitest) and Playwright specs (crawl, theme, flows, a11y, seo)
```

## Routes

Prerendered in `react-router.config.ts`: `/`, `/cities`, `/compare`, `/square-metres`, `/data`, `/support`, `/accessibility`, their `/en/...` versions, `/404`, and `/city/<slug>` plus `/en/city/<slug>` for every city in `data/cities.json`.

![Compare](https://raw.githubusercontent.com/dawidolko/Citymatch-Platform-React/main/docs/screenshots/compare-desktop-light.png)

![Pay to square metres](https://raw.githubusercontent.com/dawidolko/Citymatch-Platform-React/main/docs/screenshots/square-metres-desktop-light.png)

## Data flow

```mermaid
flowchart LR
  G[GUS BDL API] --> J[scripts/fetch/*.mjs]
  E[Eurostat Urban Audit] --> J
  N[NBP housing prices] --> J
  A[GIOŚ air API] --> J
  T[fetch-data.yml<br>cron 23 5 4 * *] --> J
  J --> S[data/*.json]
  S --> C[build-cities.mjs<br>data/cities.json]
  C -->|commit + gh workflow run| D[deploy.yml]
  D --> B[react-router build<br>+ postbuild.mjs]
  B --> P[GitHub Pages<br>build/client]
  P --> U[Browser: ranking.ts<br>with your weights]
```

## Security

GitHub Pages sends no custom headers, so `scripts/postbuild.mjs` adds Content-Security-Policy and Referrer-Policy meta tags with a hash for each inline script. Fetch jobs fail on a changed source shape instead of publishing it.

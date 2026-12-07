# Deployment

The site is deployed to GitHub Pages at **https://citymatch.dawidolko.pl** from `build/client`. The domain is in the root [`CNAME`](https://github.com/dawidolko/Citymatch-Platform-React/blob/main/CNAME) and in [`public/CNAME`](https://github.com/dawidolko/Citymatch-Platform-React/blob/main/public/CNAME); `scripts/postbuild.mjs` fails the build if `CNAME` or `.nojekyll` is missing from the output.

## Workflows

### `deploy.yml` - Deploy to GitHub Pages

- **Triggers:** push to `main`, `workflow_dispatch` (also started by `fetch-data.yml`)
- **Node:** 24
- **Job `verify`:** `npm ci`, `check:secrets`, `typecheck`, `lint`, `format:check`, `test:unit`, `build`, `test:seo`, install Chromium, serve `build/client` on port 3000, `test:browser` with `TEST_BASE_URL=http://localhost:3000`, upload `build/client` as the Pages artifact
- **Job `deploy`:** `actions/deploy-pages@v4`

### `fetch-data.yml` - Fetch data

- **Triggers:** cron `23 5 4 * *` (05:23 UTC on the 4th of each month), `workflow_dispatch`
- **Steps** (each fetch step uses `continue-on-error`, so a failing source keeps its previous snapshot):
  - `fetch:gus` - GUS BDL API (`https://bdl.stat.gov.pl/api/v1`)
  - `fetch:eurostat` - Eurostat dissemination API (`https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data`)
  - `fetch:nbp` - NBP housing price spreadsheet (`https://static.nbp.pl/dane/rynek-nieruchomosci/ceny_mieszkan.xlsx`)
  - `fetch:gios` - GIOŚ air API (`https://api.gios.gov.pl/pjp`)
  - `data:build` - rebuild `data/cities.json`
  - If `data/` changed: commit, push, then `gh workflow run deploy.yml --ref main`
- **Permissions:** `contents: write`, `actions: write`

## Environment variables

No secrets or keys are needed.

| Name | Purpose |
| --- | --- |
| `TEST_BASE_URL` | Base URL for the browser suites |
| `GH_TOKEN` | Workflow token used to dispatch the deploy |

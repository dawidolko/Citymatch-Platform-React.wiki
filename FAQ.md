# FAQ

### How often is the data refreshed?
Once a month: `fetch-data.yml` runs at cron `23 5 4 * *` (05:23 UTC on the 4th). A deploy only follows if a snapshot changed.

### Why is a source shown as "not connected yet"?
Each fetch job may fail (rate limit, changed shape, source down); it then keeps its previous snapshot or none. The app hides or labels a source with no data instead of inventing numbers. GUS BDL is used anonymously and its rate limit can delay a refresh; GIOŚ is also rate limited.

### Do I need API keys?
No. GUS BDL is used without a key, and Eurostat, NBP and GIOŚ are public.

### The browser tests fail immediately. Why?
They need a served build. Run `npm run build && npm run serve` and start `npm run test:browser` in another terminal, or set `TEST_BASE_URL`.

### Why does `npm run typecheck` generate files?
It runs `react-router typegen` before `tsc --noEmit` to create the route types in `.react-router/`.

### What does the build do besides React Router?
`npm run build` first runs `scripts/build-cities.mjs` (aligns all snapshots into `data/cities.json`, which also decides which city pages are prerendered), then `react-router build`, then `scripts/postbuild.mjs` (404 page, sitemap, CSP meta tags, required-file checks).

### Can I share a ranking?
Yes. Weights and scope are kept in the URL.

### Which Node version?
24 (`.nvmrc`, `engines.node >=24.0.0`, CI).

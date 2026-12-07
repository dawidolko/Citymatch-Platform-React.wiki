# Getting Started

## Prerequisites

- Node.js 24 (`.nvmrc` is `24`, `engines.node` is `>=24.0.0`)
- npm
- For browser tests: Playwright Chromium (`npx playwright install chromium`)

No API keys are needed; `.env.example` lists none.

## Clone and install

```bash
git clone https://github.com/dawidolko/Citymatch-Platform-React.git
cd Citymatch-Platform-React
nvm use 24
npm ci
```

## Run and build

```bash
npm run dev     # react-router dev
npm run build   # build-cities.mjs, react-router build, postbuild.mjs; output in build/client
npm run serve   # serves build/client on http://localhost:3000
```

## Refresh data

```bash
npm run fetch:gus        # GUS BDL
npm run fetch:eurostat   # Eurostat Urban Audit
npm run fetch:nbp        # NBP housing prices
npm run fetch:gios       # GIOŚ air quality
npm run data:build       # align everything into data/cities.json
npm run fetch:all        # all of the above; a failing job does not stop the rest
```

## Checks and tests

```bash
npm run check:secrets
npm run typecheck      # react-router typegen && tsc --noEmit
npm run lint
npm run format         # or format:check
npm run test:unit      # vitest run (also: npm test)
npm run test:seo       # checks on the built pages
npm run verify         # secrets, typecheck, lint, format, unit tests, build, SEO (alias: npm run check)
```

Browser suites run against a served build, so start `npm run build && npm run serve` first and run them from another terminal:

```bash
npm run test:crawl
npm run test:theme
npm run test:e2e       # tests/flows.spec.mjs
npm run test:a11y
npm run test:browser   # all four
```

Set `TEST_BASE_URL` to test against another address (default in CI: `http://localhost:3000`).

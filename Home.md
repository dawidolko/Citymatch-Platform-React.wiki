# Citymatch

![Citymatch: a picture of the project above a band with its logo, its name and citymatch.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Citymatch-Platform-React/images/banner.jpg)

Citymatch helps decide where to live. You set what matters to you (pay, flat prices, clean air, a young population, climate, size, jobs, commute) and it ranks cities by how well they fit. Polish cities use data from Statistics Poland (GUS BDL), the National Bank of Poland (NBP) housing prices and GIOŚ air quality; European cities come from Eurostat's Urban Audit, so Polish and European cities can be compared on one scale.

There is no backend and no tracking. The site is prerendered with React Router 7 and served by GitHub Pages; the ranking runs in the browser, and a monthly workflow refreshes the data.

**Live site:** https://citymatch.dawidolko.pl

## Features

- Weight sliders for pay, housing, air, age, climate, size, jobs and commute, with a ranking that updates as you move them
- Podium of the three best-fitting cities with a line-art skyline each, then the full list with strengths and data coverage
- City pages with key numbers, each with its source and year
- Head-to-head comparison of two or three cities
- "Salary to square metres": how much flat a year of average pay buys
- Weights and scope kept in the URL, so a result can be shared
- Polish cities with county rights and European cities from the Urban Audit
- Polish at `/`, English at `/en/`, with `hreflang` pairs
- Sources that are not connected are hidden or labelled; a stale snapshot is labelled stale
- Light and dark themes, accessibility panel, axe tests

![Home, desktop](https://raw.githubusercontent.com/dawidolko/Citymatch-Platform-React/main/docs/screenshots/home-desktop-light.png)

![City card](https://raw.githubusercontent.com/dawidolko/Citymatch-Platform-React/main/docs/screenshots/city-desktop-light.png)

## Tech stack

- React Router 7 (framework mode, `ssr: false`, prerendered), React 19, TypeScript 5
- Vite 7, Tailwind CSS 4 (`@tailwindcss/vite`)
- Apache ECharts 6
- Fonts: Newsreader and Atkinson Hyperlegible Next (`@fontsource-variable`)
- Node 24 data jobs in `scripts/fetch/` (`fflate` to read the NBP `.xlsx` file)
- Vitest, Playwright with `@axe-core/playwright`
- ESLint 9 (`eslint-plugin-jsx-a11y`, `eslint-plugin-react-hooks`), Prettier
- GitHub Actions and GitHub Pages

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

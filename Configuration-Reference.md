# Configuration Reference

## `.env` File

`.env` is **git-ignored** — create it in the project root (the defaults below are also the code defaults, so the framework runs without it).

```
BASE_URL=https://www.play-qa.com
REQUEST_TIMEOUT=20000
```

All values can be overridden by environment variables set in the shell or CI.

---

## Variables

| Variable | Default | Description |
|---|---|---|
| `BASE_URL` | `https://www.play-qa.com` | API base URL for all requests |
| `REQUEST_TIMEOUT` | `20000` | Single axios deadline in ms (connect + response). axios has no separate connect timeout, so there is deliberately only one variable |

---

## How Config is Loaded

`src/config/config.js`:
```js
require('dotenv').config();

module.exports = {
  baseUrl: process.env.BASE_URL || 'https://www.play-qa.com',
  // axios exposes a single deadline (connect + response) — there is no separate connect timeout.
  requestTimeout: parseInt(process.env.REQUEST_TIMEOUT || '20000', 10),
};
```

`dotenv` loads `.env` first, but environment variables already set in the shell take precedence. This means:
- CI secrets / repo variables override `.env` automatically
- Local overrides: `BASE_URL=http://localhost:8080 npm test`

---

## `cucumber.js` Config

```js
module.exports = {
  default: {
    paths: ['features/**/*.feature'],
    require: ['src/steps/**/*.js', 'node_modules/allure-cucumberjs/dist/cjs/index.js'],
    format: [
      'progress',
      'allure-cucumberjs/reporter',
      'json:reports/cucumber-report.json',
      'html:reports/cucumber-report.html',
    ],
    tags: '@Run and not @Ignore and not @Bug and not @NotImplemented',
    parallel: 1,
  },
};
```

| Option | Value | Why |
|---|---|---|
| `paths` | `features/**/*.feature` | Picks up all feature files recursively |
| `require` | steps + `allure-cucumberjs` | Loads all step definitions; the Allure entry registers the runtime so `step()` / `attachment()` work inside steps |
| `parallel` | `1` | Single-threaded — required for shared `ScenarioContext` |
| `tags` | `@Run and not ...` | Excludes skipped/broken/placeholder scenarios by default |

To override the tag filter at runtime:
```bash
npx cucumber-js --tags "@Smoke"
```

---

## `allure.config.js`

```js
module.exports = { plugins: ['awesome'] };
```
Selects the Allure 3 "Awesome" UI for `npx allure generate`.

---

## `allure-results/categories.json`

This file is committed to the repo and must be present in `allure-results/` when generating the HTML report. `.gitignore` excludes everything in `allure-results/` except it:

```
allure-results/*
!allure-results/categories.json
```

Generated result files are never committed, but the categories config always is. Note that `docs/`, `reports/` and `.env` are git-ignored as well.

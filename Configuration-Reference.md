# Configuration Reference

## `.env` File

```
BASE_URL=https://www.play-qa.com
CONNECTION_TIMEOUT=20000
SOCKET_TIMEOUT=20000
```

All values can be overridden by environment variables set in the shell or CI.

---

## Variables

| Variable | Default | Description |
|---|---|---|
| `BASE_URL` | `https://www.play-qa.com` | API base URL for all requests |
| `CONNECTION_TIMEOUT` | `20000` | axios timeout in milliseconds (controls both connect and read) |
| `SOCKET_TIMEOUT` | `20000` | Alias used in `config.js` as `socketTimeout` — passed to `axios.create({ timeout })` |

---

## How Config is Loaded

`src/config/config.js`:
```js
require('dotenv').config();

module.exports = {
  baseUrl: process.env.BASE_URL || 'https://www.play-qa.com',
  connectionTimeout: parseInt(process.env.CONNECTION_TIMEOUT || '20000'),
  socketTimeout: parseInt(process.env.SOCKET_TIMEOUT || '20000'),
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
    require: ['src/steps/**/*.js'],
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
| `require` | `src/steps/**/*.js` | Loads all step definitions |
| `parallel` | `1` | Single-threaded — required for shared `ScenarioContext` |
| `tags` | `@Run and not ...` | Excludes skipped/broken/placeholder scenarios by default |

To override the tag filter at runtime:
```bash
npx cucumber-js --tags "@Smoke"
```

---

## `allure-results/categories.json`

This file is committed to the repo and must be present in `allure-results/` when generating the HTML report. The `.gitignore` excludes `allure-results/*.json` but has an explicit exception:

```
allure-results/*.json
!allure-results/categories.json
```

This means generated result files are never committed, but the categories config always is.

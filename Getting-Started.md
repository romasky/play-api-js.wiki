# Getting Started

## Prerequisites

- **Node.js 20+** — [nodejs.org](https://nodejs.org)
- **npm 9+** (bundled with Node.js)
- **No Java required** — the `allure` npm package (pure JS) is bundled as a dev dependency

## Installation

```bash
git clone git@github.com:romasky/play-api-js.git
cd play-api-js
npm install
```

## Configuration

The framework reads `.env` in the project root (git-ignored — create it if missing). The defaults work against the live `play-qa.com` API:

```
BASE_URL=https://www.play-qa.com
REQUEST_TIMEOUT=20000
```

`REQUEST_TIMEOUT` is the single axios deadline in milliseconds (connect + response). To run against a different environment, set `BASE_URL` at the command line — it overrides `.env`:

```bash
BASE_URL=https://staging.play-qa.com npm test
```

## Running Tests

```bash
# Run all @Run scenarios (default) — ~10 minutes because of rate-limit pacing
npm test

# Run smoke tests only
npm run test:smoke

# Run a specific feature file
npx cucumber-js features/play_qa_api/TokenSecurityTests.feature

# Run by tag
npx cucumber-js --tags "@Negative and @allure.label.subSuite:Login"

# Run a single scenario by name
npx cucumber-js --name "PUT with empty Bearer token"
```

## Generating Allure Reports

After a test run, `allure-results/` is populated with JSON result files.

```bash
# Generate the HTML report
npm run allure:generate

# Open the report in your browser
npm run allure:open
```

> **Note:** `allure-results/categories.json` must be present before generating — it is committed to the repo and excluded from the `.gitignore` auto-clean pattern.

## Verifying Setup (Dry Run)

Check that all step definitions resolve without running actual HTTP requests:

```bash
npx cucumber-js --dry-run --format summary
# Expected: 181 scenarios (181 skipped), 1082 steps — no "undefined" or "ambiguous"
```

## Common Issues

| Problem | Solution |
|---|---|
| `Error: Cannot find module 'allure-js-commons'` / `'allure'` | Run `npm install` |
| Tests fail with 429 | Server rate limit hit — increase sleep values in `accountsSteps.js` hooks |
| Whole run red with `521` / "origin_down" bodies | The origin behind Cloudflare is down — check `curl https://www.play-qa.com/api/v1/health` and re-run later |
| A scenario is `skipped` and its Before hook is `broken` with "Cannot attach when a step/hook is not running" | An Allure attachment was not awaited; `restClient` awaits every `attachment()` — keep that pattern in new code |
| Allure report blank | Run `npm run allure:generate` — `allure-results/` must exist and contain JSON files |

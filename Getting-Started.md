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

The framework reads `.env` in the project root. The defaults work against the live `play-qa.com` API:

```
BASE_URL=https://www.play-qa.com
CONNECTION_TIMEOUT=20000
SOCKET_TIMEOUT=20000
```

To run against a different environment, set `BASE_URL` at the command line — it overrides `.env`:

```bash
BASE_URL=https://staging.play-qa.com npm test
```

## Running Tests

```bash
# Run all @Run scenarios (default)
npm test

# Run smoke tests only
npm run test:smoke

# Run a specific feature file
npx cucumber-js features/play_qa_api/CreateUserTests.feature

# Run by tag
npx cucumber-js --tags "@Negative and @allure.label.subSuite:Login"

# Run with a custom tag expression
npx cucumber-js --tags "@Run and @Flow"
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
npx cucumber-js --dry-run --format progress
# Expected: 128 scenarios (128 skipped), 0 undefined
```

## Common Issues

| Problem | Solution |
|---|---|
| `Error: Cannot find module 'allure-js-commons'` | Run `npm install` |
| `Error: Cannot find module 'allure'` | Run `npm install` |
| Tests fail with 429 | Server rate limit hit — increase sleep values in `accountsSteps.js` hooks |
| `validateStatus` errors | Should not happen — axios is configured to never throw on HTTP errors |
| Allure report blank | Run `npm run allure:generate` — `allure-results/` must exist and contain JSON files |

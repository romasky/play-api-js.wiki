# Configuration Reference

## Environment (`.env`, git-ignored — optional)

| Variable | Default | Description |
|---|---|---|
| `BASE_URL` | `https://www.play-qa.com` | API origin (the client appends `/api/v1/…` from `src/http/paths.js`) |
| `REQUEST_TIMEOUT` | `20000` | Hard per-request deadline in ms (connect + response). Timeout scenarios pass their own shorter deadline |
| `ADMIN_SEED_CODE` | `play-qa-admin` | Seed code for `POST /users/create-admin` — published on purpose in the play-qa.com UI; override for other deployments |

`src/config/config.js` loads `.env` with dotenv; variables already set in the shell or CI win.

## `cucumber.js`

```js
module.exports = {
  default: {
    paths: ['features/**/*.feature'],
    require: ['src/support/**/*.js', 'src/steps/**/*.js', 'node_modules/allure-cucumberjs/dist/cjs/index.js'],
    format: ['progress', 'allure-cucumberjs/reporter', 'json:reports/cucumber-report.json', 'html:reports/cucumber-report.html'],
    tags: '@Run and not @Ignore and not @Bug and not @NotImplemented',
    // keep 1: rate limits are per IP and paced in-process (src/http/throttle.js); scale via the CI matrix
    parallel: 1,
  },
};
```

| Option | Why |
|---|---|
| `require` order | `src/support/` first: the World, the hooks and the failure wrapper must exist before any step registers |
| `parallel: 1` | a second worker would pace the shared per-IP buckets independently and drain them |
| `tags` | the default selection; a CLI `--tags` replaces it |
| `format` | a CLI `--format` **replaces** this list — add `--format allure-cucumberjs/reporter` when you still want Allure results |

Step timeout: 60 s by default (`setDefaultTimeout` in `src/support/hooks.js`); the cleanup `After` hook has 120 s.

## `allurerc.mjs`

Allure 3 configuration — report name, `groupBy: ['epic', 'feature']`, environment variables, the GitHub CI link and the failure categories. See [Allure Reporting](Allure-Reporting). (Allure 3 reads `allurerc.*` only.)

## `spec/openapi.json`

The Swagger 2.0 snapshot (79 operations) that expectations, contracts and the coverage tool are written against. Refresh with `npm run spec:drift -- --update` — then review every changed operation.

## `package.json`

| Script | Runs |
|---|---|
| `test` / `test:smoke` / `test:dry` | the suite / `@Smoke` / offline step check |
| `spec:drift` / `spec:coverage` | the spec tools ([CI/CD](CI-CD#spec-tools)) |
| `docs:steps` | regenerates the [Step Definitions Reference](Step-Definitions-Reference) |
| `allure:generate` / `allure:open` | the HTML report |

`engines.node` is `>=22`.

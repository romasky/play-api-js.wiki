# Getting Started

## Prerequisites

- **Node.js 22+** (`engines` in `package.json`) — the client uses Node's built-in `FormData`, `WebSocket`, `AbortSignal.timeout` and `zlib.crc32`
- **No Java** — the Allure 3 CLI is a pure-JS dev dependency

## Installation

```bash
git clone git@github.com:romasky/play-api-js.git
cd play-api-js
npm install
```

## Configuration

The defaults run against the live API, so `.env` (git-ignored) is optional:

```
BASE_URL=https://www.play-qa.com
REQUEST_TIMEOUT=20000
ADMIN_SEED_CODE=play-qa-admin
```

Shell variables win over `.env`: `BASE_URL=https://staging.play-qa.com npm test`. All options: [Configuration Reference](Configuration-Reference).

## Verifying Setup (Dry Run)

Check offline that every step resolves to exactly one definition:

```bash
npm run test:dry
# 799 scenarios (799 skipped) — no "undefined", no "ambiguous"
```

## Running Tests

```bash
npm test                     # everything: ≈ 21–23 min serially (rate-limit pacing on /login, /jwt/login, uploads, inboxes)
npm run test:smoke           # @Smoke only

# one epic — what each CI matrix job runs
npx cucumber-js --tags "@Run and @allure.label.epic:Webhooks"

# one feature file (each has its own subSuite tag) / scenarios by name
npx cucumber-js --tags "@Run and @allure.label.subSuite:Token_Security"
npx cucumber-js --name "PUT with empty Bearer token"
```

> A feature file **path** on the command line does not narrow the run — it is added to the profile's
> `paths`, so the whole suite runs. Select with `--tags` or `--name` instead.

> A CLI `--format` **replaces** the profile's formatters. Add `--format allure-cucumberjs/reporter` when you
> override formats and still want Allure results (e.g. for `spec:coverage`).

## Reports and Spec Tools

```bash
npm run allure:generate && npm run allure:open   # Allure 3 Awesome report from allure-results/
npm run spec:coverage                            # which of the 79 operations the last run called
npm run spec:drift                               # live Swagger vs spec/openapi.json
npm run docs:steps                               # regenerate the Step Definitions Reference
```

## Common Issues

| Problem | Cause / solution |
|---|---|
| A whole run is red with `521` / `origin_down` | The origin behind Cloudflare is down. Check `curl https://www.play-qa.com/api/v1/health` and re-run later — the report files these under **API outage** |
| Scattered `429` | Something called a limited endpoint faster than its bucket refills — usually a second test process from the same IP. Keep `parallel: 1` and one run per IP; pacing lives in `src/http/throttle.js` |
| A step times out after 60 s | One step made several throttled calls in a row (each `/login` may wait 12.5 s). Raise that step's `{ timeout }` |
| `Context variable 'x' not found` | A `${x}` placeholder or a required key was never saved by an earlier step |
| Allure report blank | Run `npm run allure:generate` after a run that used the Allure formatter (the default profile does) |

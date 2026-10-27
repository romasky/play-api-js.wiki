# Allure Reporting

📊 **[romasky.github.io/play-api-js/latest](https://romasky.github.io/play-api-js/latest/)** — rebuilt by every CI run on `main` from the merged results of all six matrix jobs; each run also stays at `/<run-number>/`.

## How It Works

1. `allure-cucumberjs` is both a formatter and a `require` entry in `cucumber.js` (the latter registers the runtime so `step()` / `attachment()` work inside steps). Each scenario writes a result file to `allure-results/`.
2. `npx allure generate allure-results -o allure-report` builds the **Allure 3 Awesome** report, configured by **`allurerc.mjs`**.

> Allure 3 reads `allurerc.*` only (`.mjs`, `.js`, `.cjs`, `.json`, `.yaml`). The former `allure.config.js` was never loaded — the Awesome UI was simply the default.

## Report Structure

`allurerc.mjs` sets:

| Setting | Value |
|---|---|
| report name | `play-api-js — play-qa.com API` |
| grouping | `epic` → `feature` (the 10 epics, then the feature files) |
| environment variables | Base URL, Node.js version, spec snapshot |
| CI link | the GitHub Actions run (when built in CI) |
| categories | see below |

Each HTTP call is an expandable sub-step inside its Cucumber step:

```
▶ When Upload sample "tiny.png" with token "token" and save response as "response"
  ▶ POST /api/v1/files/upload
       path     /api/v1/files/upload
       headers  {"Authorization":"Bearer usr_…"}
       status   201
    📎 Multipart Body   (JSON summary: field, filename, bytes, type)
    📎 Response Body    (JSON)
```

Bodies over 64 KiB are truncated; binary bodies are summarised (`<1234 bytes, image/png>`); a client timeout is recorded as `status: timeout` with a `Timeout` attachment. WebSocket frames get their own steps (`WebSocket connect /api/v1/ws/echo`, `WebSocket echo (text)`).

## Failed vs Broken

Allure decides the status from the error. The step wrapper in `src/support/hooks.js` makes that decision meaningful:

| Status | When | Means |
|---|---|---|
| **failed** (red) | an explicit check (`Expected status 201 but got 400`) or a contract violation | the API answered wrongly — a product defect |
| **broken** (yellow) | anything else: `TypeError`, a network error, an unexpected client timeout | the test or its environment broke |

(All checks throw plain `Error`s, which allure-js would otherwise report as *broken*; the wrapper renames them `AssertionError`.)

## Failure Categories

First match wins (`allurerc.mjs` → `categories`):

| Category | Status | Matches |
|---|---|---|
| API outage (Cloudflare 52x — origin down) | failed, broken | `but got 52x`, `origin_down` |
| Rate limited (429) | failed, broken | `but got 429`, `RATE_LIMIT_EXCEEDED`, `TOO_MANY_INBOXES` — a pacing interval is too short |
| Contract violations | failed | `contract violated` — a 2xx body no longer matches its schema |
| Wrong status code or error code | failed | `Expected status`, `Expected error code` |
| Wrong response content | failed | every other failed check |
| Client timeouts | broken | `timed out after` |
| Test infrastructure errors | broken | everything else |

## Secret Scrubbing

`POST /webhooks/inbox` returns a `signing_secret` — `whsec_` + 32 hex, the Stripe webhook-secret shape. Published on GitHub Pages, every one raised a GitHub secret-scanning alert in the Python sibling. Here `whsec_[0-9A-Za-z]{16,}` is masked to `whsec_***`:

- in **every attachment and step parameter** — `src/http/attach.js` is the only attachment path, and the client scrubs `path`, `params` and `headers`;
- in **every failure message and stack** — the step wrapper scrubs each error before Cucumber and Allure see it, whatever value an assertion echoes;
- in **contract violation messages** (`show()`).

The 799-scenario runs leave zero `whsec_` values in `allure-results/`. The `whsec_…` example inside `spec/openapi.json` is the Swagger's documentation sample — close its secret-scanning alert as a false positive.

## Local Report

```bash
npm test                                         # default profile writes allure-results/
npm run allure:generate && npm run allure:open
```

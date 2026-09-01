# Allure Reporting

## Live Report

📊 **[https://romasky.github.io/play-api-js/latest/](https://romasky.github.io/play-api-js/latest/)**

The report is auto-deployed to GitHub Pages after every successful push to `main`.

---

## How It Works

1. `allure-cucumberjs` is registered in `cucumber.js` both as a formatter **and** as a `require` entry (to register the Allure runtime via `BeforeAll`):
   ```js
   require: ['src/steps/**/*.js', 'node_modules/allure-cucumberjs/dist/cjs/index.js'],
   format: ['allure-cucumberjs/reporter', ...]
   ```
   > The `require` entry is needed so `allure-js-commons` functions (`step`, `attachment`) can resolve the global test runtime during step execution.
2. During the test run, each scenario writes a JSON result file to `allure-results/`
3. After the run, `allure generate allure-results -o allure-report` builds the HTML report using the **Awesome UI** (configured in `allure.config.js`)
4. CI deploys `allure-report/` to GitHub Pages under `/<run-number>/`

---

## Report Structure

### Suites View
Organized by **Feature name** → **Scenario name**.

```
Suites
└── Create User          ← Feature: name
    ├── Create user with minimal required fields returns 201
    ├── Create user with full body returns 201
    └── ...
```

> The `@allure.label.suite:X` tag adds an extra label but does not control the tree. Feature name is what matters.

### Behaviors View
Organized by **Epic → SubSuite → Story** from the `@allure.label.*` tags:

```
Behaviors
├── User_Lifecycle
│   └── Create_User
│       ├── Positive_Scenario
│       │   └── Create user with minimal required fields returns 201
│       └── Negative_Scenario
│           └── Create user without email returns 400
├── Authentication
│   └── Login
│       └── ...
└── Mail_Service
    └── Mailbox_Create
        └── ...
```

---

## Failure Categories

`allure-results/categories.json` maps failure messages to categories shown in the Categories panel:

| Category | `matchedStatuses` | Message regex |
|---|---|---|
| **API Defects** | `failed` | AssertionError, expected/but was, should, mismatch |
| **Network & Connectivity Issues** | `broken`, `failed` | ECONNREFUSED, timeout, ETIMEDOUT, 429, RATE_LIMIT_EXCEEDED |
| **Test Infrastructure Errors** | `broken` | `.*` (catch-all) |

> Category order matters — Allure uses the first matching rule. Network issues appear before the infrastructure catch-all.

---

## Step-Level Attachments

Every HTTP call creates an expandable Allure sub-step nested inside the Cucumber step, with parameters and JSON attachments — matching the Java framework report style:

```
▶ Given Create minimal user and save response as "createRes"
  ▶ POST /api/v1/users/create
       path   /api/v1/users/create
       body   {"email":"...","username":"...","password":"..."}
       status 201
    📎 Request Body   (JSON)
    📎 Response Body  (JSON)
```

This is implemented once in `restClient.js` — every verb goes through `request()`:

```js
const { step, attachment } = require('allure-js-commons');

async function request(method, path, { body, params, headers } = {}) {
  return step(`${method} ${path}`, async (ctx) => {
    ctx.parameter('path', path);
    if (params && Object.keys(params).length > 0) ctx.parameter('params', JSON.stringify(params));
    if (headers && Object.keys(headers).length > 0) ctx.parameter('headers', JSON.stringify(headers));
    if (body !== undefined && body !== null) {
      ctx.parameter('body', JSON.stringify(body));
      await attachment('Request Body', JSON.stringify(body, null, 2), 'application/json');
    }
    const response = await client.request({ method, url: path, data: body, params, headers });
    ctx.parameter('status', String(response.status));
    if (response.data) {
      await attachment('Response Body', JSON.stringify(response.data, null, 2), 'application/json');
    }
    return response;
  });
}
```

> **`await attachment(...)` is mandatory.** `attachment()` is async in allure-js-commons v3; an un-awaited call can complete after the step has closed and breaks the *next* scenario's Before hook with "Cannot attach when a step/hook is not running" (the scenario then shows as `skipped`).

> `ctx.parameter()` is the step-context API — it adds parameters directly to the current sub-step (not the test level). `attachment()` attaches a named file visible inside that sub-step.

---

## Report UI: Allure Awesome

The project uses the **Allure Awesome** plugin — a modern UI replacing the classic Allure 2 design. It is enabled via `allure.config.js` in the project root:

```js
module.exports = {
  plugins: ["awesome"],
};
```

The report generator is the `allure` npm package (pure JS, no Java required), replacing the old `allure-commandline` Java CLI.

---

## Local Report Generation

```bash
# After running tests
npm run allure:generate   # → allure-report/

# Open in browser
npm run allure:open

# Or combined
npx allure generate allure-results -o allure-report && npx allure open allure-report
```

---

## GitHub Pages Structure

Each CI run deploys to its own directory:
```
gh-pages branch
├── 1/        ← run 1
├── 2/        ← run 2
├── ...
└── latest/   ← always points to the most recent run
```

Both `/<run-number>/` and `/latest/` are deployed in a single `gh-pages` push per CI run (no duplicate `pages-build-deployment` jobs).

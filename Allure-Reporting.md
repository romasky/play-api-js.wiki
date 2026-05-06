# Allure Reporting

## Live Report

📊 **[https://romasky.github.io/play-api-js/latest/](https://romasky.github.io/play-api-js/latest/)**

The report is auto-deployed to GitHub Pages after every successful push to `main`.

---

## How It Works

1. `allure-cucumberjs` is registered as a Cucumber formatter in `cucumber.js`:
   ```js
   format: ['allure-cucumberjs/reporter', ...]
   ```
2. During the test run, each scenario writes a JSON result file to `allure-results/`
3. After the run, `allure generate allure-results --clean -o allure-report` builds the HTML report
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

Every HTTP call creates an Allure step with the response body attached as JSON:

```
▶ POST /api/v1/users/create
  📎 Response 201
     { "id": "...", "email": "...", ... }
```

This is implemented in `restClient.js`:
```js
allure.attachment(`Response ${response.status}`, JSON.stringify(body, null, 2), 'application/json');
```

---

## Local Report Generation

```bash
# After running tests
npm run allure:generate   # → allure-report/

# Open in browser
npm run allure:open

# Or combined
npx allure generate allure-results --clean -o allure-report && npx allure open allure-report
```

---

## GitHub Pages Structure

Each CI run deploys to its own directory:
```
gh-pages branch
├── 1/        ← run 1
├── 2/        ← run 2
├── ...
└── latest/   ← symlink / redirect to most recent run
```

The `destination_dir: ${{ github.run_number }}` setting in the workflow creates numbered subdirectories. The `latest/` alias is maintained separately.

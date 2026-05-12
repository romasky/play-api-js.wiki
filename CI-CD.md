# CI/CD

## GitHub Actions Workflow

File: `.github/workflows/test.yml`

### Triggers

| Trigger | Condition |
|---|---|
| `push` | Branches `main` and `develop` |
| `pull_request` | Target branch `main` |
| `schedule` | Daily at 08:00 UTC (`0 8 * * *`) |
| `workflow_dispatch` | Manual run with optional `tags` input |

### Manual Run

In the GitHub Actions UI you can trigger a run with a custom tag filter:

```
tags: @Smoke
tags: @allure.label.subSuite:Login
tags: @Run and @Flow
```

Default when not specified: `@Run`

---

## Jobs

### `test` job (ubuntu-latest)

| Step | What it does |
|---|---|
| `actions/checkout@v4` | Checks out the repo |
| `actions/setup-node@v4` | Installs Node.js 20, caches npm |
| `npm ci` | Clean install from `package-lock.json` |
| **Run tests** | `BASE_URL=... npx cucumber-js --tags "$TAG"` |
| **Generate Allure report** | `npx allure generate allure-results -o allure-report` — always runs, even on failure; uses **Awesome UI** via `allure.config.js` |
| **Upload allure-results** | Uploads raw JSON results as artifact `allure-results-<run_number>` — 30 day retention |
| **Prepare deploy directory** | Copies report into `deploy-root/<run_number>/` and `deploy-root/latest/` |
| **Deploy to GitHub Pages** | Single `gh-pages` push covering both `/<run_number>/` and `/latest/` — only on `main` push |

### Permissions

```yaml
permissions:
  contents: write   # needed to push to gh-pages
  pages: write
  id-token: write
```

---

## Environment Variables in CI

Set `BASE_URL` as a repository variable (`Settings → Variables → Actions`):

| Variable | Purpose | Default |
|---|---|---|
| `BASE_URL` | API base URL | `https://www.play-qa.com` |

No secrets are required — the API under test has no authentication for read operations.

---

## Artifact Retention

Raw `allure-results/` JSON files are archived as GitHub Actions artifacts for 30 days. This allows:
- Downloading results for local report generation
- Combining results from multiple runs (Allure history feature)
- Debugging failed scenarios by inspecting raw JSON

---

## Badge

Add this to your README to show the live CI status:

```markdown
[![API Tests — play-qa.com](https://github.com/romasky/play-api-js/workflows/API%20Tests%20%E2%80%94%20play-qa.com/badge.svg)](https://github.com/romasky/play-api-js/actions)
```

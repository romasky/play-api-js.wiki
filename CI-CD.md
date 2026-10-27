# CI/CD

File: `.github/workflows/test.yml`

## Triggers

| Trigger | When |
|---|---|
| `push` | `main`, `develop` |
| `pull_request` | targeting `main` (retargeting a PR does not trigger it — push, or close and reopen) |
| `schedule` | daily at 08:00 UTC |
| `workflow_dispatch` | manual, with an optional Cucumber tag expression (combined with each job's epics) |

## Jobs

```
lint ──┬──▶ test × 6 (epic groups, in parallel) ──▶ report ──▶ GitHub Pages (main only)
spec-drift (independent)
```

| Job | What it does |
|---|---|
| **lint** | `npm run test:dry` (every step defined, none ambiguous — offline) and a guard that **every `@allure.label.epic:` in the features appears in the matrix** |
| **spec-drift** | `npm run spec:drift` — live Swagger vs `spec/openapi.json`. Does not block the tests, but fails the workflow so a spec change is noticed |
| **test** ×6 | one job per epic group, `npx cucumber-js --tags "(<filter>) and (<epics>)"`, uploads `allure-results-<group>-<attempt>` |
| **report** | merges every `allure-results-*` artifact (every attempt — after "Re-run failed jobs" the passing groups keep their attempt-1 results), enforces **`spec:coverage --min 100`** on default runs, generates the Allure report, deploys `/<run-number>/` and `/latest/` on `main` |

## The Matrix

One runner = one IP = its own server-side rate-limit buckets, so the epics run side by side without draining each other's buckets:

| Group | Epics | First run (2026-10-26) |
|---|---|---|
| auth | Authentication | 6m54s — the long pole (`/login`, `/jwt/login` at 12.5 s) |
| webhooks | Webhooks | 3m57s |
| files | File_Storage | 3m27s |
| users | User_Lifecycle | 2m09s |
| mail-bugs-chaos | Mail_Service, Bug_Hunting, Chaos_Engineering | 2m07s |
| admin-challenges-system | Administration, Challenges, System | 1m42s |

Whole workflow: **≈ 8 min wall time** instead of ≈ 21–23 min serially.

## Spec Tools

| Command | What it answers |
|---|---|
| `npm run spec:drift` | Did the API team change the spec? Prints `+` new / `-` removed operations and `~` changed response codes vs the snapshot; exit 1 on drift. `-- --update` accepts the live spec as the new snapshot — then update features and contracts for every reported line |
| `npm run spec:coverage` | Which operations did the last run call? Reads the Allure sub-step names (`METHOD /api/v1/<path>`, `WebSocket connect …`) from `allure-results/`, maps each onto the spec's path templates (the most specific template wins: `/chaos/redirect/done` counts for `…/done`, not `…/{n}`), prints `NOT CALLED …` lines and `79/79 spec operations called (100.0 %)`. `-- --min 100` exits 1 below the threshold |

## Configuration

Repository variable `BASE_URL` (Settings → Variables → Actions) overrides the default `https://www.play-qa.com`. No secrets are needed: the suite creates its own users, admins and inboxes.

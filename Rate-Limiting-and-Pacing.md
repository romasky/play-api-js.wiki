# Rate Limiting & Pacing

## Server-Side Rate Limits

The play-qa.com API enforces three rate limiters:

| Limiter | Scope | Rate | Burst | Response on exceed |
|---|---|---|---|---|
| **GlobalRateLimiter** | All routes, per IP | 10 req/s | 20 | 429 `RATE_LIMIT_EXCEEDED` |
| **LoginRateLimiter** | POST `/login`, per IP | 5 req/min | 5 | 429 `RATE_LIMIT_EXCEEDED` |
| **CreateUserRateLimiter** | POST `/users/create`, per IP | ~100/min (Nginx zone) | 100 | 404 (not 429!) |

> **Important:** The create-user Nginx zone returns **404**, not 429, when exceeded. This is intentional QA behavior — tests should detect it as unexpected.

---

## Pacing Strategy

The framework uses **pre-emptive sleeping** in `Before` hooks. There is no retry-on-429 logic anywhere. If the API is under load and the sleep is insufficient, the test will fail — which is the correct behavior.

### Hooks in `accountsSteps.js`

```js
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// Paces all User Management scenarios: 2s between each
Before({ tags: '@allure.label.suite:User_Management' }, async function () {
  await sleep(2000);
});

// Paces Login scenarios: 13s between each (5 req/min = 1 per 12s + 1s buffer)
Before({ tags: '@allure.label.subSuite:Login', timeout: 15000 }, async function () {
  await sleep(13000);
});
```

### Why Tag-Based Hooks?

Cucumber-JS `Before` hooks with tag expressions match Feature-level tags (inherited by all child scenarios). This means:
- Setting `@allure.label.suite:User_Management` once on the Feature header automatically applies the 2s sleep to every scenario in that file
- No need to add pacing tags to individual scenarios
- `TokenSecurityTests.feature` deliberately uses `@allure.label.suite:User_Management` (even though its epic is `Authentication`) so its create-user calls inherit the 2 s pacing
- The Login hook declares `timeout: 15000` — Cucumber's default hook timeout (5 s) is shorter than the 13 s sleep

---

## Adjusting Pacing

If you hit rate limits in CI (e.g., shared IP on GitHub Actions runners):

1. Increase the sleep values in `src/steps/accountsSteps.js`
2. Or set `DISABLE_RATE_LIMIT=true` on the server (if you control it)

If running locally against a private instance without rate limiting, you can remove the `Before` hooks entirely for faster runs.

---

## Global Rate Limit

The 10 req/s global limit applies to all routes. With `parallel: 1` and sequential test execution, this is rarely hit under normal conditions. If you observe random 429s on non-login/non-create endpoints, add a small global sleep or reduce the per-scenario sleep target.

# Rate Limiting & Pacing

## Server-side limits

play-qa.com runs a **token bucket per endpoint per IP**. No 429 response carries `Retry-After` or `X-RateLimit-*`, so the intervals below come from the limiter configuration (verified live 2026-10-26).

| Bucket | Endpoints | Refill / burst | Min interval |
|---|---|---|---|
| create-user | `POST /users/create`, `POST /users/create-admin`, `POST /challenges/{id}/start` (creates a sandbox user) | 1 / 600 ms, 100 | 0.7 s |
| login | `POST /login` | 1 / 12 s, 5 | 12.5 s |
| jwt-login | `POST /jwt/login` — every call counts, 400s too | 1 / 12 s, 5 | 12.5 s |
| jwt-decode | `POST /jwt/decode` | 1 / 2 s, 10 | 2.1 s |
| upload / inbox | `POST /files/upload`, `POST /webhooks/inbox` (+ max 20 active inboxes per IP) | 10 / min, 5 | 6.1 s |
| store / bug report | `POST /store/login`, `POST /bug-reports` (400s count) | 30 / min, 10 | 2.1 s |
| global | everything | 10 / s, 20 | — |

## Pacing, never retry

`src/http/throttle.js` is called by `client.request()` before every request. If the previous call to the same bucket was less than its interval ago, it sleeps the remainder. **Consuming no faster than the refill rate can never drain a bucket**, whatever an earlier run left behind — and scenarios that never touch a limited endpoint never wait.

```js
// [method, path regex (end-anchored), bucket name, minimum ms between two calls]
['POST', exactly(paths.LOGIN),  'login',      12500],
['POST', /\/jwt\/login$/,       'jwt-login',  12500],
['POST', /\/files\/upload$/,    'file-upload', 6100],
// …
```

The slot is reserved **before** sleeping, so two callers queue behind each other instead of both passing the check. There is no retry-on-429 anywhere and no 429 scenario: draining a shared per-IP bucket on purpose would break every other scenario on that IP.

This replaced the old tag-based `Before` hooks (2 s before every user scenario, 13 s before every login scenario): on the original 18 files the run went from 8m38s to 4m36s, and the "Cannot attach when a step/hook is not running" flake those long hooks hosted disappeared.

## Consequences

- **`parallel: 1`.** The buckets are per IP but the throttle is per process: a second worker would pace independently and drain the bucket. Scale through the [CI matrix](CI-CD) instead — one runner = one IP = its own buckets.
- **60 s step timeout** (`setDefaultTimeout` in `src/support/hooks.js`): one `/login` may wait 12.5 s, far beyond Cucumber's default 5 s. A step with several throttled calls needs its own `{ timeout }`.
- **One JWT pair per run** (`a shared JWT session`) keeps the 5-a-minute `/jwt/login` bucket out of most JWT scenarios.
- **Authentication is the long pole** in CI (≈ 7 min of the ≈ 8 min wall time) — it is all `/login` and `/jwt/login`.

## Adding a limited endpoint

Add a row to `BUCKETS` with the bucket's refill period plus a small margin. Endpoints known to share a server-side bucket share a name (`create-user` covers three); uploads / inboxes and store logins / bug reports are paced under separate names — each pair is never exercised from one runner at the same time.

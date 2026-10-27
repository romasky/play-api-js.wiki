# Authorization Header Testing

## The three variants

Every protected route can be called three ways — the step phrasing picks the header (`src/support/auth.js`, exposed on the World):

| Gherkin phrasing | Header sent | Typical outcome |
|---|---|---|
| `… with token "t" …` | `Authorization: Bearer <resolved token>` (`this.bearer`) | 2xx, or 401 `INVALID_TOKEN` (unknown / revoked), or 403 `FORBIDDEN` (someone else's) |
| `… with raw auth header "…" …` | the value **verbatim**, `${key}` interpolated (`this.rawAuth`) | 401 `INVALID_TOKEN_FORMAT` |
| `… with no auth token …` | *(none)* (`auth.none()`) | 401 `MISSING_TOKEN` |

A test that sends `Bearer fake_token` and asserts only `401` passes for the wrong reason, so **every negative scenario asserts the `error.code` too**.

> axios trims surrounding whitespace from header values, and servers strip optional whitespace anyway (RFC 7230), so a raw `"Bearer "` reaches the API as `"Bearer"` — both spell `INVALID_TOKEN_FORMAT`. Gherkin also trims Examples cells, so values with significant spaces live in the step text, not a table.

---

## Opaque user tokens (`PUT` / `PATCH` / `DELETE` / logout on `/users/…/{id}`)

The middleware checks, in order:

| Step | Condition | Response |
|---|---|---|
| 1 | `Authorization` missing | 401 `MISSING_TOKEN` |
| 2 | not `Bearer <token>` (`Bearer`, `Basic …`, no prefix, lowercase `bearer`, extra parts) | 401 `INVALID_TOKEN_FORMAT` |
| 3 | token unknown or revoked (logout) | 401 `INVALID_TOKEN` |
| 4 | token valid but **another user's** (since 2026-10-23) | **403 `FORBIDDEN`** — also for a missing or malformed id (never 404: a foreign token cannot probe ids) |

401 = the credential was not accepted; 403 = it was accepted but not permitted. `TokenSecurityTests.feature` (12 scenarios, all critical) guards these: empty `Bearer ` on every verb, a logged-out attacker against another account, a malformed-header outline, and a valid token of user B against user A (→ 403).

## Optional auth on reads (`OptionalAuthReadTests`, 17)

`GET /users/get/{id}` and `GET /users/list` stay public, **but a present-and-bad `Authorization` header is rejected** — before the id and the query are even looked at: malformed → `INVALID_TOKEN_FORMAT`, unknown / revoked → `INVALID_TOKEN`. Another user's or an admin's valid token reads fine (200, never 403 on reads); only the owner sees `metadata.last_login_ip`.

## JWT (`/jwt/*`)

- Access token 900 s (or `access_ttl_seconds` 1–900), refresh token 86 400 s; the refresh token is **not single-use**, travels **in the body only** (an `Authorization` header is ignored), and every new access token gets 900 s.
- Error ladder on `/jwt/me` and `/jwt/refresh`: format → signature → expiry → type — `INVALID_TOKEN_FORMAT`, `INVALID_SIGNATURE`, `TOKEN_EXPIRED`, `WRONG_TOKEN_TYPE`.
- `/jwt/decode` is a public inspector: format errors are **400 `INVALID_JWT_FORMAT`**, and `signature_valid` / `expired` / `expires_at` / `issued_at` are always present (null, never missing).
- A JWT on an opaque-token endpoint → 401 `INVALID_TOKEN`.

Broken tokens are crafted from a genuine one (`Craft "<kind>" JWT from "jwtAccess" and save as "bad"`, `src/utils/jwtTools.js`): wrong secret, tampered payload, `alg none`, `alg HS512`, forged expired, one / two / four segments, garbage, padded, bad base64, non-JSON payload, oversized, opaque, no exp, exp string, empty object.

## Admin (`/admin/*`)

Admins are created with the seed code published in the play-qa.com UI (`play-qa-admin`): wrong / absent / empty seed → 403 `INVALID_SEED_CODE` (order: body 400 → seed 403 → duplicate 409). A non-admin on `/admin/*` → 403 `ADMIN_REQUIRED`; an admin acting on any id but its own → 403 `FORBIDDEN`. The four routes are also driven as an auth matrix by name (`Send admin "set role" request with raw auth header "…"`).

## HTTP Basic (`GET /auth/basic`, 6)

Not in the Swagger spec, but live (`admin` / `admin`), with a **non-standard** error shape `{ "error": "Unauthorized", "message": "<reason>" }` (no `error.code`) and `WWW-Authenticate` on the missing-header 401. `… with credentials "user:pass" …` base64-encodes for you.

## Other schemes

- **Store personas** (`POST /store/login`, password `secret_sauce`): `locked_out_user` → 403 `USER_LOCKED_OUT` only with the right password; credentials are case- and whitespace-sensitive.
- **Files:** metadata and download are public and ignore a bad token; a token-owned file deleted by anyone else, or with no token → 404 `FILE_NOT_FOUND`.
- **Webhooks:** the private inbox `token` and the public `ingest_token` are not interchangeable (404 `WEBHOOK_NOT_FOUND`); captured `Authorization` / `Cookie` values are masked `***`.

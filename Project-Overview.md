# Project Overview

## What Is play-api-js?

**play-api-js** is a BDD API test automation framework for [play-qa.com](https://www.play-qa.com), a QA practice platform: user management with three authentication schemes, temporary mail with an SMTP simulator, file storage, webhooks, an intentionally buggy API, chaos endpoints, guided challenges, and streaming.

It shares its 45 feature files with [play-api-python](https://github.com/romasky/play-api-python), which is the reference implementation of the whole-Swagger suite. [play-api-java](https://github.com/romasky/play-api-java) covers the same behaviour with its own typed-DTO step vocabulary.

## What It Tests

| Epic | Endpoints | Scenarios |
|---|---|---|
| **User_Lifecycle** | create, get, list (limit / sort / filter / search / `Link` / `X-Total-Count`), exists, update, patch, delete, options; optional auth on reads | 189 |
| **Authentication** | `POST /login`, logout, `GET /auth/basic`, JWT login / me / refresh / decode, store personas, token security | 128 |
| **Administration** | `POST /users/create-admin` (seed code), `/admin/stats`, `/admin/users`, role change, admin delete | 55 |
| **Mail_Service** | mailboxes, messages, send, the SMTP response simulator (`send-to`, 34 magic recipients) | 95 |
| **File_Storage** | multipart upload, my files, public metadata and download, delete | 38 |
| **Webhooks** | inboxes, capture on every method, signature verification, events | 39 |
| **Bug_Hunting** | the permanently buggy endpoints, auto-scored bug reports | 79 |
| **Chaos_Engineering** | conditional requests, delays and timeouts, echo, seeded flakiness, gzip, redirect chains, arbitrary status | 109 |
| **Challenges** | catalogue, hints, start / verify with a sandbox user | 39 |
| **System** | health, OpenAPI / Postman downloads, reCAPTCHA, SSE progress, WebSocket echo | 28 |
| | **79 / 79 Swagger operations** | **799** |

Deliberately **not** tested: 429 responses (they would drain the shared per-IP buckets), 503 "not configured", a real reCAPTCHA pass, the WebSocket 1009 close, a JWT `INVALID_TOKEN` with a genuine signature (needs the server secret).

## Design Rules

### 1. Every negative asserts status **and** `error.code`
A `401` alone can pass for the wrong reason (`Bearer fake_token` → `INVALID_TOKEN`, not `MISSING_TOKEN`). Steps can send a context token, a verbatim `Authorization` value, or no header at all — see [Authorization Header Testing](Authorization-Header-Testing).

### 2. Every 2xx JSON body meets its contract
The HTTP client validates each 2xx JSON response against a JSON Schema registered for its `(method, path)`, whatever the scenario asserts afterwards. A field disappearing from `POST /mail/create` fails the request step even in a scenario that only checks the status. See [Contracts, Builders & Assertions](Contracts-Builders-and-Assertions).

### 3. Typed assertions, not substrings
Body checks use dotted paths with own-property semantics: `Assert field "metadata.role" equals "user"`, `Assert field "access_token" is absent`. `"body"` would otherwise match inside `"body_preview"`.

### 4. Rate limits are paced, never retried
The server runs a token bucket per endpoint per IP. The client waits out each bucket's refill interval before calling it again, which can never drain a bucket — see [Rate Limiting & Pacing](Rate-Limiting-and-Pacing). Scaling happens through the CI matrix: one runner = one IP.

### 5. A scenario cleans up after itself
Uploads, webhook inboxes and WebSocket sessions a scenario creates are deleted after it, pass or fail — even when the creating response breaks its contract. The server caps active webhook inboxes at 20 per IP.

### 6. The published report never carries a secret
Webhook signing secrets (`whsec_…`) are scrubbed from every attachment, step parameter and failure message before the report reaches GitHub Pages. See [Allure Reporting](Allure-Reporting#secret-scrubbing).

### 7. The spec is a committed snapshot
`spec/openapi.json` is the Swagger the expectations are written against. CI compares it with the live spec (`spec:drift`) and fails the report job unless every operation was called (`spec:coverage`) — see [CI/CD](CI-CD).

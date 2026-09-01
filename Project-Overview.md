# Project Overview

## What Is play-api-js?

**play-api-js** is a BDD API test automation framework that tests the REST API of [play-qa.com](https://www.play-qa.com) — a user management and temporary mail platform designed for QA practice.

It is a JavaScript port of [play-api-java](https://github.com/romasky/play-api-java), preserving the same test architecture and coverage but using the Node.js ecosystem instead of the JVM.

## Goals

- Provide a **complete, runnable example** of a professional API test framework in JavaScript
- Cover all 19 testable API endpoints with positive, negative, and end-to-end scenarios (181 scenarios)
- Guard the authentication contract: absent / empty / malformed `Authorization` headers and cross-account (IDOR) attempts must always be rejected with the documented `error.code`
- Generate **rich Allure HTML reports** with step-level details, automatically published to GitHub Pages
- Serve as a **QA learning reference** for BDD, test design patterns, and API testing with axios + Cucumber

## What It Tests

| Domain | Endpoints |
|---|---|
| **User Management** | Create, Get, List, Exists, Update (PUT), Patch (PATCH), Delete |
| **Authentication** | Login, Logout, Basic Auth (`GET /auth/basic`), Token Security (auth hardening of all mutating user endpoints) |
| **System** | Health check, OPTIONS |
| **Mail Service** | Create mailbox, Get mailbox, Delete mailbox, List messages, Get message, Send message |

`POST /verify-recaptcha` is intentionally out of scope — it needs a live Google reCAPTCHA token.

## Design Philosophy

### 1. No Raw JSON in Steps
Request bodies are assembled via factory functions in `src/models/*Req.js`. This mirrors the Java framework's `@Builder + @JsonInclude(NON_NULL)` pattern — undefined fields are stripped before serialization. (`… with raw body "{…}"` steps exist only for deliberately malformed payloads.)

### 2. Always Get a Response Object
`axios` is configured with `validateStatus: () => true` — HTTP 4xx/5xx never throw. Every step always receives a response object to assert against, exactly like RestAssured in Java.

### 3. Typed Assertions, Not Substrings
Body checks use dotted paths with own-property semantics (`src/utils/jsonPath.js`): `Assert field "metadata.role" equals "user"`, `Assert field "access_token" is absent`. `JSON.stringify(body).includes(...)` is never used — `"body"` would match inside `"body_preview"`.

### 4. Every Negative Asserts Status **and** `error.code`
A `401` alone can pass for the wrong reason (`Bearer fake_token` → `INVALID_TOKEN`, not `MISSING_TOKEN`). Each negative scenario therefore asserts both the HTTP status and the documented `error.code`, and the step layer can send a request with **no** `Authorization` header or with a **verbatim** header value.

### 5. Shared Scenario Context
A single module (`scenarioContext.js`) holds all test state. Variables can be scoped globally (`_g` suffix, shared across scenarios) or locally (per scenario). This enables cross-scenario data flows like duplicate-email tests.

### 6. Rate Limiting is Pacing, Not Retry
`Before` hooks sleep before scenarios in rate-limited suites. There is no retry-on-429 logic — failing due to rate limits exposes real capacity issues.

### 7. Single-Threaded Execution
`parallel: 1` in `cucumber.js`. The shared `ScenarioContext` is plain object state — no thread safety needed.

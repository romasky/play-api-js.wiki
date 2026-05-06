# Project Overview

## What Is play-api-js?

**play-api-js** is a BDD API test automation framework that tests the REST API of [play-qa.com](https://www.play-qa.com) — a user management and temporary mail platform designed for QA practice.

It is a direct JavaScript port of [play-api-java](https://github.com/romasky/play-api-java), preserving the same test architecture and coverage but using the Node.js ecosystem instead of the JVM.

## Goals

- Provide a **complete, runnable example** of a professional API test framework in JavaScript
- Cover all 18 testable API endpoints with positive, negative, and end-to-end scenarios
- Generate **rich Allure HTML reports** with step-level details, automatically published to GitHub Pages
- Serve as a **QA learning reference** for BDD, test design patterns, and API testing with axios + Cucumber

## What It Tests

The framework tests the following domains of the play-qa.com API:

| Domain | Endpoints |
|---|---|
| **User Management** | Create, Get, List, Exists, Update (PUT), Patch (PATCH), Delete |
| **Authentication** | Login, Logout |
| **System** | Health check, OPTIONS |
| **Mail Service** | Create mailbox, Get mailbox, Delete mailbox, List messages, Get message, Send message |

## Design Philosophy

### 1. No Raw JSON in Steps
Request bodies are assembled via factory functions in `src/models/`. This mirrors the Java framework's `@Builder + @JsonInclude(NON_NULL)` pattern — undefined fields are stripped before serialization.

### 2. Always Get a Response Object
`axios` is configured with `validateStatus: () => true` — HTTP 4xx/5xx never throw. Every step always receives a response object to assert against, exactly like RestAssured in Java.

### 3. Shared Scenario Context
A single module (`scenarioContext.js`) holds all test state. Variables can be scoped globally (`_g` suffix, shared across scenarios) or locally (per scenario). This enables cross-scenario data flows like duplicate-email tests.

### 4. Rate Limiting is Pacing, Not Retry
`Before` hooks sleep before scenarios in rate-limited suites. There is no retry-on-429 logic — failing due to rate limits exposes real capacity issues.

### 5. Single-Threaded Execution
`parallel: 1` in `cucumber.js`. The shared `ScenarioContext` is plain object state — no thread safety needed.

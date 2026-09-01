# Architecture

## Layer Diagram

```
Feature Files (Gherkin)
        ↓
Step Definitions  ←→  ScenarioContext (shared state)
        ↓                    ↓
  Request Models       Response Models (typed assertions)
   (builders)                ↑
        ↓              utils/jsonPath (getPath / hasPath)
  REST Client (axios + Allure step per request)
        ↓
   API Paths
        ↓
  play-qa.com API
```

## Layer Descriptions

### Feature Files
Plain-English Gherkin scenarios. They reference step definitions by name and pass string arguments. Feature-level tags control which `Before` hooks fire (e.g., rate-limit pacing) and how Allure categorizes the results.

### Step Definitions
Six files under `src/steps/`. Each file:
- Imports `scenarioContext` directly (no inheritance — Cucumber-JS does not support it)
- Imports the relevant request builders / response assertion helpers
- Calls `restClient` methods and saves responses into `scenarioContext`

| File | Responsibility |
|---|---|
| `commonSteps.js` | `Before` hook registering the scenario, data generators, `Extract`, status / header / typed body-field assertions, debug |
| `accountsSteps.js` | Users, login, logout; rate-limit hooks; the `auth` header helper (bearer / raw / none); user-specific typed assertions |
| `mailSteps.js` | Mailbox and message requests; "list items have no full body" assertion |
| `healthSteps.js` | `GET /health`, with optional `X-Request-ID` |
| `basicAuthSteps.js` | `GET /auth/basic` with credentials, raw header, or no header |
| `optionsSteps.js` | `OPTIONS /users/options` |

The `Before(function(scenario) { ctx.setScenario(scenario); })` hook in `commonSteps.js` runs before every scenario and registers the current scenario object so `scenarioContext` can key local variables correctly.

### Request Models
Files in `src/models/*Req.js`. Factory functions that accept named parameters and return clean JSON objects. `JSON.parse(JSON.stringify(obj))` strips `undefined` values so omitted optional fields are not sent as `null` — mirrors Java's `@JsonInclude(NON_NULL)`.

One model serves multiple verbs: `createUserReq` is used for POST (create), PUT (full update), and PATCH (partial update). When called with only `{ email }`, it serializes to `{"email":"..."}` — no other keys present.

### Response Models
Files in `src/models/*Response.js`. They export **only assertion functions** that encode a response-shape contract; plain getters are private:

```js
userResponse.assertCoreFields(res)               // id, email, username, profile, metadata present
loginResponse.assertSuccessful(res)              // success === true + all documented fields
usersListResponse.assertItemsHaveNoField(res, 'access_token')
mailboxResponse.assertListItemsHaveNoFullBody(res)   // body_preview only — no body/html_body/headers
errorResponse.assertCode(res, 'INVALID_TOKEN')
errorResponse.assertHasRequestId(res)
```

### `utils/jsonPath.js`
Two functions shared by steps and models:
- `getPath(obj, 'metadata.role')` → value or `undefined`, never throws (array indexes work: `messages.0.subject`)
- `hasPath(obj, 'profile.bio')` → `true` only if every segment is an **own** property (`Object.hasOwn`), so `"access_token" is absent` and `"body" is absent` are real structural checks, not substring matches.

### REST Client
`src/api/restClient.js` wraps axios. Key decisions:
- `validateStatus: () => true` — HTTP errors never throw; all assertions run on response objects
- **One function for all verbs** — `request(method, path, { body, params, headers })`; `post/get/put/patch/del/head/options` are thin wrappers, so HEAD and OPTIONS get headers and attachments too
- Each request is an `allure-js-commons` `step()` — an expandable sub-step nested inside the Cucumber step, with `path`, `params`, `headers`, `body`, `status` as step parameters and `Request Body` / `Response Body` attachments
- `attachment()` is **awaited** (it is async in allure-js-commons v3); an un-awaited attachment can land after the step closed and break the next hook
- `headers` are passed to axios verbatim — this is what lets steps send a raw `Authorization` value or none at all (see [Authorization Header Testing](Authorization-Header-Testing))
- `bearerHeader(token)` adds the `Bearer ` prefix once and throws on `null`/`undefined`

### Scenario Context
Central state store. See [Scenario Context](Scenario-Context) for full detail.

### Config
`src/config/config.js` reads `.env` via `dotenv` and exposes `baseUrl` and `requestTimeout`. Environment variables set in the shell (or CI) take precedence over `.env` values.

## Data Flow — Example: Create User + Assert Token

```
Feature: "Generate email and save as 'email'"
  → commonSteps: gen.email() → ctx.save('email', value)

Feature: "Create user with body and save response as 'createRes'"
  → accountsSteps: reads ctx.str('email'), builds createUserReq({...})
  → restClient.post('/api/v1/users/create', body)
     → request('POST', path, { body, headers })
        → step('POST /api/v1/users/create', async (ctx) => ...)
           → ctx.parameter('path' | 'body' | 'headers')
           → await attachment('Request Body', ...)
           → axios.request({ method, url, data, params, headers })
           → ctx.parameter('status', '201')
           → await attachment('Response Body', ...)
  → ctx.save('createRes', res)

Feature: "Extract 'access_token' from 'createRes' and save as 'token'"
  → commonSteps: getPath(res.data, 'access_token') → ctx.save('token', value)

Feature: "Assert 'token' matches regex '^usr_\\d+_[a-f0-9]{32}$'"
  → commonSteps: new RegExp(regex).test(ctx.str('token'))
```

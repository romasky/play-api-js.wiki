# Architecture

## Layer Diagram

```
Feature Files (Gherkin)
        ↓
Step Definitions  ←→  ScenarioContext (shared state)
        ↓
  Request Models (builders)
        ↓
  REST Client (axios + Allure)
        ↓
   API Paths
        ↓
  play-qa.com API
```

## Layer Descriptions

### Feature Files
Plain-English Gherkin scenarios. They reference step definitions by name and pass string arguments. Feature-level tags control which `Before` hooks fire (e.g., rate-limit pacing) and how Allure categorizes the results.

### Step Definitions
Five files under `src/steps/`. Each file:
- Imports `scenarioContext` directly (no inheritance — Cucumber-JS does not support it)
- Imports the relevant request model builders
- Calls `restClient` methods and saves responses into `scenarioContext`

The `Before(function(scenario) { ctx.setScenario(scenario); })` hook in `commonSteps.js` runs before every scenario and registers the current scenario object so `scenarioContext` can key local variables correctly.

### Request Models
Files in `src/models/*Req.js`. Factory functions that accept named parameters and return clean JSON objects. `JSON.parse(JSON.stringify(obj))` strips `undefined` values so omitted optional fields are not sent as `null` — mirrors Java's `@JsonInclude(NON_NULL)`.

One model serves multiple verbs: `createUserReq` is used for POST (create), PUT (full update), and PATCH (partial update). When called with only `{ email }`, it serializes to `{"email":"..."}` — no other keys present.

### Response Models
Files in `src/models/*Response.js`. Pure accessor functions — no validation, no transformation. They provide a named API over raw `res.data` fields so step definitions stay readable:
```js
// instead of: res.data?.error?.code
errorResponse.getCode(res)
```

### REST Client
`src/api/restClient.js` wraps axios. Key decisions:
- `validateStatus: () => true` — HTTP errors never throw; all assertions run on response objects
- Every method is wrapped in `allure.step(name, (ctx) => {...})` — each HTTP call appears as an expandable sub-step nested inside the Cucumber step
- `ctx.parameter()` adds `path`, `body`, `headers`, `status` as named parameters on the sub-step
- `attachment()` attaches `Request Body` and `Response Body` as JSON files visible inside the sub-step

### Scenario Context
Central state store. See [Scenario Context](Scenario-Context) for full detail.

### Config
`src/config/config.js` reads `.env` via `dotenv`. Environment variables set in the shell (or CI) take precedence over `.env` values — same behavior as Java's `systemVariablesPropertiesPriority > configFilePropertiesPriority`.

## Data Flow — Example: Create User + Assert Token

```
Feature: "Generate email and save as 'email'"
  → commonSteps: gen.email() → ctx.save('email', value)

Feature: "Create user with body and save response as 'createRes'"
  → accountsSteps: reads ctx.str('email'), builds createUserReq({...})
  → restClient.post('/api/v1/users/create', body)
     → step('POST /api/v1/users/create', async (ctx) => ...)
        → ctx.parameter('path', ...), ctx.parameter('body', ...)
        → attachment('Request Body', ...)  ← JSON attached
        → axios.post(...)  ← actual HTTP call
        → ctx.parameter('status', '201')
        → attachment('Response Body', ...)  ← JSON attached
  → ctx.save('createRes', res)

Feature: "Extract 'access_token' from 'createRes' and save as 'token'"
  → accountsSteps: res.data.access_token → ctx.save('token', value)

Feature: "Assert 'token' matches regex '^usr_\\d+_[a-f0-9]{32}$'"
  → commonSteps: new RegExp(regex).test(ctx.str('token'))
```

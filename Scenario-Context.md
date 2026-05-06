# Scenario Context

`src/context/scenarioContext.js` is the central variable store that lets Gherkin steps share data within and across scenarios.

## API

```js
const ctx = require('../context/scenarioContext');

ctx.setScenario(scenario)   // called in Before hook — registers current scenario
ctx.save(key, value)        // stores a value
ctx.get(key, failIfMissing) // retrieves a value
ctx.str(key)                // get() + String() cast
ctx.assertStatusCode(expectedCode, varName)  // asserts response status
```

## Variable Scoping

### Local scope (default)
Any key without a suffix is scoped to the current scenario. Different scenarios with the same key name do not interfere.

```gherkin
Given Generate email and save as "email"
# "email" exists only in this scenario
```

### Explicit local (`_l` suffix)
Same as default local. The `_l` suffix is stripped before storing.

```gherkin
Given Generate email and save as "email_l"
# stored as "email", local to this scenario
```

### Global scope (`_g` suffix)
The `_g` suffix is stripped and the value is stored in a shared map across **all** scenarios. Use this to pass data from one scenario to a later one in the same run.

```gherkin
# Scenario 1 — create the duplicate seed
Given Generate email and save as "email_g"
# stored as "email" in global map

# Scenario 2 — reference it
Given Save string "email_g" as "email"
# ctx.get("email_g") → resolves to the global "email" value
```

> **Important:** Global state persists for the entire test run. Use `_g` only when you intentionally want cross-scenario dependency (e.g., duplicate-email negative tests).

## Passthrough Behavior

If `ctx.get(key)` is called and the key is not found in either local or global scope, it returns the raw key string itself (rather than `undefined`). This is intentional — it allows Gherkin to pass literal string values without a prior `Save string` step:

```gherkin
# This works without any "Save string" setup:
When Send HEAD exists request for "notanobjectid" and save response as "response"
# ctx.str("notanobjectid") returns "notanobjectid" — the literal string
```

## Registering the Current Scenario

`setScenario(scenario)` must be called before any `save`/`get` calls. This is done automatically by the `Before` hook in `commonSteps.js`:

```js
Before(function (scenario) {
  ctx.setScenario(scenario);
});
```

This hook fires before every scenario. Without it, local scope lookups would fail because the context doesn't know which scenario's local map to use.

## Example — End-to-End Flow

```gherkin
Scenario: Create then patch then verify
  # Step 1: generate and store
  Given Generate email and save as "email"
  And Generate username and save as "username"
  And Generate password and save as "password"
  And Generate first name and save as "firstName"
  And Generate last name and save as "lastName"

  # Step 2: create user — response saved into context
  When Create user with body and save response as "createRes"
  Then Get and check status code 201 from "createRes"

  # Step 3: extract fields from saved response
  And Extract "id" from "createRes" and save as "userId"
  And Extract "access_token" from "createRes" and save as "token"

  # Step 4: generate new values for update
  Given Generate email and save as "email"

  # Step 5: use extracted values in next request
  When Patch user "userId" with field "email" value "email" token "token" and save response as "patchRes"
  Then Get and check status code 200 from "patchRes"
```

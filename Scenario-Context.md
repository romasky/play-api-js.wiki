# Scenario Context — the World

Steps share data through **the World** (`src/support/world.js`): Cucumber builds a fresh one for every scenario — every Outline row too — so nothing leaks between scenarios. Inside a step it is `this`.

> The old module-global `scenarioContext.js` with `_g` / `_l` suffixes is gone. It keyed local values by scenario *name*, so Outline rows (same name) could read each other's leftovers.

## API

```js
this.save(key, value)          // store a value
this.get(key, failIfMissing)   // the value — or, for an unknown key, the key itself (see "Literal fallback")
this.str(key)                  // get() as text; an unknown key containing ${…} is interpolated
this.opt(key)                  // the value or undefined — optional inputs
this.render(template)          // interpolate ${key} placeholders; an unknown key fails loudly
this.res(key)                  // a saved HTTP response (fails when missing or not a response)
this.body(key)                 // its parsed body
this.query(text)               // URLSearchParams of a raw query string, ${key} interpolated
this.bearer(tokenKey)          // { Authorization: "Bearer <token>" } for a context token
this.rawAuth(text)             // { Authorization: <verbatim text> }, ${key} interpolated
this.defer(fn)                 // register a cleanup, run LIFO after the scenario, pass or fail
```

## Literal fallback

`get()` of a key that was never saved returns the key itself, so quoted literals work without a prior `Save string` step:

```gherkin
When Send HEAD exists request for "notanobjectid" and save response as "response"
# "notanobjectid" is not a key → the literal is sent
```

Consequence: pick literals that cannot collide with a key. The bio setter stores `profileBio` so the literal `"bio"` stays usable in assertions.

## `${key}` interpolation

Raw bodies, raw `Authorization` values and query strings are templates:

```gherkin
When Send GET users list request with query "filter=address.country:${country}&limit=5" and save response as "response"
When Create user with raw body "{\"email\":\"${email}\",\"username\":\"x\"}" and save response as "response"
When Get JWT me with raw auth header "${jwtAccess}" and save response as "response"
```

An unknown placeholder fails the step (`Context variable 'country' not found`) instead of sending `${country}`.

## Composite setup steps

To keep scenarios about what they test, a few steps create and keep only what later steps need:

| Step | Saves |
|---|---|
| `a user with token "t"` / `a user with id "i" and token "t"` | the new user's access token (and id); requires 201 |
| `an admin with token "t"` / `an admin with id "i" and token "t"` | the same for an admin (published seed code) |
| `Create minimal user and save response as "r"` | the response, plus `generatedEmail` / `generatedPassword` for a later login |
| `Extract the sandbox from "startRes"` | `sandboxId`, `sandboxToken`, `sandboxEmail`, `sandboxPassword` from a challenge start |
| `a shared JWT session` | `jwtUserId`, `jwtEmail`, `jwtOpaqueToken`, `jwtAccess`, `jwtRefresh`, `jwtExpiredAccess` |

## Run-wide state

Only two things outlive a scenario, both per process:

- **The shared JWT session** (`src/support/session.js`): `/jwt/login` allows 5 calls a minute and every call counts, so me / refresh / decode scenarios share one token pair. It is rebuilt after 10 minutes (access tokens live 15) and includes a token minted with a 1-second TTL — expired forever, shared by every `TOKEN_EXPIRED` case.
- **The rate-limit buckets** (`src/http/throttle.js`) — see [Rate Limiting & Pacing](Rate-Limiting-and-Pacing).

## Cleanups

What a scenario creates server-side is deleted after it (`After` hook, LIFO; a failing cleanup is logged and never turns the scenario red):

- uploads and webhook inboxes via `saveCreated()` (`src/support/cleanup.js`) — registered from the 201 body **even when that body breaks its contract**, because a leaked inbox counts against the 20-per-IP quota;
- WebSocket sessions via `this.defer(() => session.close())`.

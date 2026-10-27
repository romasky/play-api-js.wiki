# Architecture

## Layers

```
Feature files (Gherkin, 45)
        ↓
Step definitions  — function steps on the per-scenario World (src/steps/<domain>)
        ↓   resolve context keys, pick bodies (builders), save responses, assert (assertions/)
Services          — one module per API domain (src/services/<domain>.js): plain values in, raw response out
        ↓
http/client.js    — request(): Allure step → attach (scrubbed) → throttle → axios → decode → contract check
        ↓
play-qa.com API (behind Cloudflare)
```

Rules that keep the layers honest:

- **Steps** never call axios or build URLs; they call services. They are `function` steps (not arrows) because the World is `this`.
- **Services** never see the World and never assert — they return the response untouched (a status check on the SSE stream lives in its step, not in `services/realtime.js`).
- **Paths** come only from `src/http/paths.js`; `/api/v1` exists once, as `paths.BASE`.
- **Allure** is reached only through `src/http/attach.js` (attachments) and the client's `step()` (`services/realtime.js` adds steps for WebSocket frames, attaching through `attach.js`).

## The life of a request — `request(method, path, opts)`

`src/http/client.js` is the one choke point:

1. **Allure sub-step** `METHOD /api/v1/<path>` — `path`, `params`, `headers`, `status` as step parameters; request and response bodies attached. Every value goes through `scrub()` first.
2. **Throttle** — waits out the endpoint's rate-limit bucket ([Rate Limiting & Pacing](Rate-Limiting-and-Pacing)).
3. **axios**, configured so that:
   - non-2xx never throws (`validateStatus: () => true`) — steps assert the status;
   - redirects are **not** followed unless `follow: true` (the chaos redirect scenarios need the 3xx);
   - `Accept: */*` and `Accept-Encoding: identity` — with axios' JSON-first `Accept`, Cloudflare passes the origin's 502/504 JSON through instead of its own error page; with gzip it would send an HTML page instead of plain text;
   - the timeout is a hard wall-clock deadline (`AbortSignal.timeout`); a timeout is recorded in the step and re-thrown as `RequestTimeout` (`timed()` turns it into an outcome for the chaos timing scenarios);
   - repeated query keys survive (`filter=a&filter=b`, via `URLSearchParams`).
4. **Bodies:** `json` (any value, or a `RawJson` sent verbatim — truncated JSON on purpose), `content` (text or bytes, sent as bytes so axios cannot re-stringify a JSON-typed string), `form` (a `FormData` → multipart).
5. **Response:** read as bytes (`res.raw`), decoded by the client (gzip / deflate / br) so `Content-Encoding` stays visible; `res.data` is the parsed JSON, the text, or `''`. `res.elapsedMs` and `res.redirects` are recorded.
6. **Contract check** — a 2xx JSON body is validated against its registered schema; a violation throws `ContractError`, which **carries the response** so a create step can still register its cleanup.

## Failures

Every step and hook runs through one wrapper (`setDefinitionFunctionWrapper` in `src/support/hooks.js`):

- its error message and stack are **scrubbed** — no assertion message can leak a signing secret into the report;
- a plain `Error` (all explicit checks) or a `ContractError` is renamed `AssertionError`, so Allure reports it **failed** (product defect); anything else (`TypeError`, network errors, an unexpected timeout) stays **broken** (test infrastructure).

## Data flow — create a user, then use its token

```
Given a user with id "userId" and token "token"
  → steps/users/createUserSteps.js: minimalUser() → users.create(body)
     → request('POST', paths.USERS_CREATE, { json: body })
        → step 'POST /api/v1/users/create' → throttle (create-user bucket, 0.7 s) → axios
        → 201 → UserResponse contract ✓
  → requires 201, saves "token" (access_token) and "userId" (id) on the World

When Patch user "userId" with field "email" value "newEmail" token "token" and save response as "response"
  → steps/users/modifyUserSteps.js: users.patch(this.str('userId'), { email: this.str('newEmail') }, this.bearer('token'))
Then Get and check status code 200 from "response"
```

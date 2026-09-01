# Step Definitions Reference

All steps are available in every feature file. `{string}` is a double-quoted string, `{int}` an unquoted integer.

**Context resolution:** any `{string}` argument that names a request/response variable or a value is looked up in the [Scenario Context](Scenario-Context) first; if no such key exists the literal text is used. Pick literal values that cannot collide with a context key (e.g. the bio setter stores `profileBio`, so the literal `"bio"` stays usable).

---

## commonSteps.js

### Data Generation

| Step | Description |
|---|---|
| `Save string {string} as {string}` | Store a literal string value in context |
| `Save context value {string} as {string}` | Copy one context value to another key (e.g. global `email_g` → local `email`) |
| `Generate email and save as {string}` | Random `xxxxxxxxxx@play-qa.com` |
| `Generate username and save as {string}` | Random `user_xxxxxxxx` |
| `Generate password and save as {string}` | Random `Pass_xxxxxxxxxx!1` |
| `Generate first name and save as {string}` | Random `TestXXXXXX` |
| `Generate last name and save as {string}` | Random `UserXXXXXX` |
| `Generate sender email and save as {string}` | Random `xxxxxxxx@example.com` |
| `Generate message subject and save as {string}` | Random `Subject XXXXXX` |
| `Generate message body and save as {string}` | Random `Body XXXXXXXXXX` |
| `Generate invalid email and save as {string}` | `notanemail_XXXX` (no `@`) |
| `Generate short password and save as {string}` | 4-char string (below 8 minimum) |
| `Generate fake mongo id and save as {string}` | 24 random digits (not a real ObjectID) |
| `Generate fake uuid and save as {string}` | `00000000-0000-0000-0000-XXXXXXXXXXXX` |
| `Generate phone number and save as {string}` | `+1XXXXXXXXXX` |
| `Generate string of length {int} and save as {string}` | Lower-case alphanumeric string of given length |
| `Generate local part and save as {string}` | 10-char lower-case alphanumeric mailbox local part |
| `Generate local part with underscore and hyphen and save as {string}` | `my_xxxxxx-box` — exercises the allowed `_` and `-` characters |
| `Get current date and save as {string}` | Today's date as `YYYY-MM-DD` |

### Extract

| Step | Description |
|---|---|
| `Extract {string} from {string} and save as {string}` | Copy a dotted-path field from a saved response into context (e.g. `"metadata.role"`); fails if null/missing |

### Status Code

| Step | Description |
|---|---|
| `Get and check status code {int} from {string}` | Assert HTTP status code on a saved response |
| `Assert response is not a server error in {string}` | Status < 500 |
| `Assert status code is one of {string} in {string}` | Status is in a comma-separated list, e.g. `"200,400"` |

### Header Assertions

| Step | Description |
|---|---|
| `Assert response header {string} equals {string} in {string}` | Exact header value match (expected resolved from context) |
| `Assert response header {string} contains {string} in {string}` | Header value substring match |
| `Assert response header {string} is present in {string}` | Header exists (any value) |

### Typed Body-Field Assertions (dotted paths, own-property semantics)

| Step | Description |
|---|---|
| `Assert field {string} equals {string} in response {string}` | `String(value)` equals expected (resolved from context) — works for numbers/booleans (`"0"`, `"true"`) and array indexes (`"messages.0.subject"`) |
| `Assert field {string} is not null in response {string}` | Field exists and is not `null`/`undefined` |
| `Assert field {string} contains {string} in response {string}` | String field contains substring (e.g. `"error.details"` contains `"bio"`) |
| `Assert field {string} is present in response {string}` | Every path segment is an own property (value may be null/empty) |
| `Assert field {string} is absent in response {string}` | Path is **not** present — use for `password`, `access_token`, `body` |
| `Assert response body is empty in {string}` | Body is `''`/`null`/`undefined` (204 responses) |
| `Assert response has request_id in {string}` | Non-empty `request_id` in the error envelope |

### Context Value Assertions

| Step | Description |
|---|---|
| `Assert {string} not null` | Context value is truthy |
| `Assert {string} equals {string}` | Context value equals expected (both resolved from context) |
| `Assert {string} contains {string}` | Context value string contains substring |
| `Assert {string} matches regex {string}` | Context value matches regex pattern |

### Debug

| Step | Description |
|---|---|
| `Print response {string}` | Print response status + body to console |

---

## accountsSteps.js

### Create User

| Step | Description |
|---|---|
| `Create minimal user and save response as {string}` | Random minimal user; also saves `generatedEmail` and `generatedPassword` |
| `Create user with body and save response as {string}` | Uses `email`, `username`, `password`, `firstName`, `lastName` from context |
| `Create user with full body and save response as {string}` | As above plus optional context values: `gender`, `profileBio`, `dateOfBirth`, `interests`, `avatarUrl`, `contacts`, `address`, `employment`, `settings` |
| `Create user with all optional fields and save response as {string}` | Random user with every optional object populated via the `*Req` sub-builders |
| `Create user with raw body {string} and save response as {string}` | POST with literal JSON string — for invalid/edge-case bodies |

### Optional-field inputs (consumed by "Create user with full body")

| Step | Description |
|---|---|
| `Set employment status {string}` | Saves `employment: { status }` |
| `Set theme {string}` | Saves `settings: { theme }` |
| `Set interests {string}` | Comma-separated list → array; `""` → empty array |
| `Set bio of length {int}` | Saves a random string of that length as `profileBio` |
| `Generate username of length {int} and save as {string}` | Alphanumeric username of exact length (boundary tests 3 / 30 / 31) |

### Get / List / Exists

| Step | Description |
|---|---|
| `Send GET user request for {string} and save response as {string}` | GET `/users/get/:id` |
| `Send GET users list request and save response as {string}` | GET `/users/list` with defaults |
| `Send GET users list request with page {string} per_page {string} and save response as {string}` | GET `/users/list?page=…&per_page=…` — string-typed so boundary rows can pass `abc`, `-5`, `xyz` |
| `Send HEAD exists request for {string} and save response as {string}` | HEAD `/users/exists/:id` |
| `Send GET exists request for {string} and save response as {string}` | GET `/users/exists/:id` (CDN alias) |

### Update (PUT)

| Step | Authorization |
|---|---|
| `Update user {string} with token {string} and save response as {string}` | `Bearer <token>`; body from context (`email`, `username`, `firstName`, `lastName`) |
| `Update user {string} with raw body {string} token {string} and save response as {string}` | `Bearer <token>`; literal JSON body |
| `Update user {string} with raw auth header {string} and save response as {string}` | header value sent **verbatim**; random valid body |
| `Update user {string} with no auth token and save response as {string}` | **no** `Authorization` header; random valid body |

### Patch (PATCH)

| Step | Authorization |
|---|---|
| `Patch user {string} with field {string} value {string} token {string} and save response as {string}` | `Bearer <token>`; `{ field: value }` (value resolved from context) |
| `Patch user {string} with raw body {string} token {string} and save response as {string}` | `Bearer <token>`; literal JSON body |
| `Patch user {string} with empty body token {string} and save response as {string}` | `Bearer <token>`; body `{}` |
| `Patch user {string} with raw auth header {string} and save response as {string}` | verbatim header; body `{ username: <random> }` |
| `Patch user {string} with no auth token and save response as {string}` | no `Authorization` header |

### Delete

| Step | Authorization |
|---|---|
| `Delete user {string} with token {string} and save response as {string}` | `Bearer <token>` |
| `Delete user {string} with raw auth header {string} and save response as {string}` | verbatim header |
| `Delete user {string} with no auth token and save response as {string}` | no `Authorization` header |

### Login / Logout

| Step | Description |
|---|---|
| `Login with {string} and {string} and save response as {string}` | POST `/login` with email/password from context |
| `Login with raw body {string} and save response as {string}` | POST `/login` with literal JSON |
| `Logout user {string} with token {string} and save response as {string}` | POST `/users/logout/:id` with `Bearer <token>` |
| `Logout user {string} with raw auth header {string} and save response as {string}` | verbatim header |
| `Logout user {string} with no auth token and save response as {string}` | no `Authorization` header |

See [Authorization Header Testing](Authorization-Header-Testing) for which `error.code` each variant produces.

### Typed Assertions

| Step | Description |
|---|---|
| `Assert error code is {string} in response {string}` | `res.data.error.code` equals expected (all endpoints with the standard envelope, including mail) |
| `Assert user response has all core fields in {string}` | `id`, `email`, `username`, `profile`, `metadata` present |
| `Assert login response is successful in {string}` | `success === true` and `access_token`, `user_id`, `email`, `username`, `expires_at` present |
| `Assert users list is not empty in {string}` | `users` array is non-empty |
| `Assert users list items have no {string} field in {string}` | No item in `users[]` exposes the field (e.g. `access_token`, `password`) |

---

## healthSteps.js

| Step | Description |
|---|---|
| `Send GET health request and save as {string}` | GET `/health` |
| `Send GET health request with X-Request-ID {string} and save as {string}` | GET `/health` with a custom `X-Request-ID` (value resolved from context) — the server echoes it |

---

## basicAuthSteps.js

`GET /auth/basic` uses a **non-standard** error shape `{ error, message }` — assert with `Assert field "message" equals …`, not `Assert error code`.

| Step | Description |
|---|---|
| `Send GET basic auth request with no auth header and save as {string}` | No `Authorization` header |
| `Send GET basic auth request with credentials {string} and save as {string}` | `"user:pass"` → `Authorization: Basic <base64>` |
| `Send GET basic auth request with raw auth header {string} and save as {string}` | Header value sent verbatim (wrong scheme, bad base64, …) |

---

## mailSteps.js

### Create Mailbox

| Step | Description |
|---|---|
| `Create mailbox and save response as {string}` | POST `/mail/create` with empty body |
| `Create mailbox with domain {string} and save response as {string}` | POST with specific domain |
| `Create mailbox with local_part {string} and save response as {string}` | POST with a literal local part |
| `Create mailbox with context local_part {string} and save response as {string}` | POST with a local part taken from context |
| `Create mailbox with domain {string} local_part {string} and save response as {string}` | POST with both fields |
| `Create mailbox with raw body {string} and save response as {string}` | POST with literal JSON |

### Get / Delete Mailbox

| Step | Description |
|---|---|
| `Get mailbox with token {string} and save response as {string}` | GET `/mail/:token` |
| `Delete mailbox with token {string} and save response as {string}` | DELETE `/mail/:token` |

### Messages

| Step | Description |
|---|---|
| `Get messages for token {string} and save response as {string}` | GET `/mail/:token/messages` |
| `Get message {string} for token {string} and save response as {string}` | GET `/mail/:token/messages/:id` |
| `Send message to token {string} from {string} subject {string} body {string} and save response as {string}` | POST `/mail/:token/send` using context values |
| `Send message to token {string} with raw body {string} and save response as {string}` | POST with literal JSON |

### Assertions

| Step | Description |
|---|---|
| `Assert messages list {string} items have no full body` | Every `messages[]` item has `body_preview` and **no** `body` / `html_body` / `headers` (own-property check) |

Mailbox field checks use the generic steps: `Assert field "token" is not null …`, `Assert field "count" is present …`, `Assert error code is "MAILBOX_NOT_FOUND" in response …`.

---

## optionsSteps.js

| Step | Description |
|---|---|
| `Send OPTIONS users request and save response as {string}` | OPTIONS `/users/options` (returns 204 via Cloudflare) |
| `Assert options response has allowed_methods in {string}` | `body.allowed_methods` is an array |
| `Assert options response has endpoints in {string}` | `body.endpoints` is an object |
| `Assert Allow header contains {string} in {string}` | `Allow` response header contains method string |

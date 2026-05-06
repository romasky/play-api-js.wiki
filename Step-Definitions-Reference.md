# Step Definitions Reference

All steps are available in every feature file. Steps use `{string}` for quoted string parameters and `{int}` for integer parameters.

---

## commonSteps.js

### Data Generation

| Step | Description |
|---|---|
| `Save string {string} as {string}` | Store a literal string value in context |
| `Generate email and save as {string}` | Random `xxxxxxxx@play-qa.com` |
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
| `Generate string of length {int} and save as {string}` | Alphanumeric string of given length |
| `Get current date and save as {string}` | Today's date as `YYYY-MM-DD` |

### Status Code

| Step | Description |
|---|---|
| `Get and check status code {int} from {string}` | Assert HTTP status code on saved response |

### Header Assertions

| Step | Description |
|---|---|
| `Assert response header {string} equals {string} in {string}` | Exact header value match |
| `Assert response header {string} contains {string} in {string}` | Header value substring match |
| `Assert response header {string} is present in {string}` | Header exists (any value) |

### Body Assertions

| Step | Description |
|---|---|
| `Assert response body contains {string} in {string}` | Response body JSON string contains value (resolved from context) |
| `Assert response body does not contain {string} in {string}` | Response body JSON string does not contain literal string |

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
| `Create minimal user and save response as {string}` | Creates user with random minimal fields; also saves `generatedEmail` and `generatedPassword` to context |
| `Create user with body and save response as {string}` | Creates user using `email`, `username`, `password`, `firstName`, `lastName` from context |
| `Create user with full body and save response as {string}` | Creates user using all available context fields including optional `contacts`, `address`, `employment`, `settings` |
| `Create user with raw body {string} and save response as {string}` | POST with literal JSON string — use for invalid/edge-case bodies |

### Extract Fields

| Step | Description |
|---|---|
| `Extract {string} from {string} and save as {string}` | Extract dot-notation field from response data (e.g. `"metadata.role"`) |

### Get / List / Exists

| Step | Description |
|---|---|
| `Send GET user request for {string} and save response as {string}` | GET `/users/get/:id` |
| `Send GET users list request and save response as {string}` | GET `/users/list` with defaults |
| `Send GET users list request with page {int} per_page {int} and save response as {string}` | GET `/users/list?page=N&per_page=N` |
| `Send HEAD exists request for {string} and save response as {string}` | HEAD `/users/exists/:id` |
| `Send GET exists request for {string} and save response as {string}` | GET `/users/exists/:id` (CDN alias) |

### Update / Patch / Delete

| Step | Description |
|---|---|
| `Update user {string} with token {string} and save response as {string}` | PUT with `email`, `username`, `firstName`, `lastName` from context |
| `Update user {string} with raw body {string} token {string} and save response as {string}` | PUT with literal JSON |
| `Patch user {string} with field {string} value {string} token {string} and save response as {string}` | PATCH single field with value resolved from context |
| `Patch user {string} with raw body {string} token {string} and save response as {string}` | PATCH with literal JSON |
| `Delete user {string} with token {string} and save response as {string}` | DELETE `/users/delete/:id` with Bearer token |

### Login / Logout

| Step | Description |
|---|---|
| `Login with {string} and {string} and save response as {string}` | POST `/login` with email/password from context |
| `Login with raw body {string} and save response as {string}` | POST `/login` with literal JSON |
| `Logout user {string} with token {string} and save response as {string}` | POST `/users/logout/:id` with Bearer token |

### Assertions

| Step | Description |
|---|---|
| `Assert field {string} equals {string} in response {string}` | Dot-notation field equals expected value |
| `Assert field {string} is not null in response {string}` | Dot-notation field exists and is not null |
| `Assert error code is {string} in response {string}` | `res.data.error.code` equals expected code |
| `Assert users list has {string} field in {string}` | Top-level field exists in list response |
| `Assert users list is not empty in {string}` | `users` array is non-empty |

---

## healthSteps.js

| Step | Description |
|---|---|
| `Send GET health request and save as {string}` | GET `/health` |
| `Assert health response has status field in {string}` | `body.status` exists |
| `Assert health response has time field in {string}` | `body.time` exists |

---

## mailSteps.js

### Create Mailbox

| Step | Description |
|---|---|
| `Create mailbox and save response as {string}` | POST `/mail/create` with empty body |
| `Create mailbox with domain {string} and save response as {string}` | POST with specific domain |
| `Create mailbox with local_part {string} and save response as {string}` | POST with specific local part |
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
| `Assert mailbox has token in {string}` | `body.token` exists |
| `Assert mailbox has email_address in {string}` | `body.email_address` exists |
| `Assert messages list has count field in {string}` | `body.count` exists |
| `Assert error code is {string} in mail response {string}` | `body.error.code` equals expected code |

---

## optionsSteps.js

| Step | Description |
|---|---|
| `Send OPTIONS users request and save response as {string}` | OPTIONS `/users/options` |
| `Assert options response has allowed_methods in {string}` | `body.allowed_methods` is an array |
| `Assert options response has endpoints in {string}` | `body.endpoints` is an object |
| `Assert Allow header contains {string} in {string}` | `Allow` response header contains method string |

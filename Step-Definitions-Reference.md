# Step Definitions Reference

> Generated from `src/steps/` by `node tools/step-reference.js` — do not edit by hand.

**272 step phrases.**

Every step is available in every feature file; `Given` / `When` / `Then` / `And` are interchangeable.
`{string}` is a double-quoted argument (`\"` inside it is an escaped quote), `{int}` an unquoted integer.
A regex phrase (marked *regex*) takes a quoted value that may itself contain quotes.

**Context resolution.** A `{string}` naming a variable or a value is looked up in the scenario's World
first; when no such key exists the literal text is used. Raw bodies, raw `Authorization` values and query
strings interpolate `${key}` placeholders (an unknown key fails the step). See [Scenario Context](Scenario-Context).

## admin

### `admin/adminSteps.js`


**POST /users/create-admin (order: body 400 → seed 403 → duplicate 409)**

| Keyword | Phrase |
|---|---|
| When | `Create admin with seed code {string} and save response as {string}` |
| When | `Create admin without seed code and save response as {string}` |
| When | `Create admin with email {string} and the published seed code and save response as {string}` |
| When | `Create admin with email {string} and seed code {string} and save response as {string}` |
| When | `Create admin with raw body {string} and save response as {string}` |

**Auth matrix: the four /admin routes by name**

| Keyword | Phrase |
|---|---|
| When | `Send admin {string} request with no auth token and save response as {string}` |
| When | `Send admin {string} request with raw auth header {string} and save response as {string}` |
| When | `Send admin {string} request with token {string} and save response as {string}` |

**Routes**

| Keyword | Phrase |
|---|---|
| When | `Get admin stats with token {string} and save response as {string}` |
| When | `Get admin users with query {string} and token {string} and save response as {string}` |
| When | `Set role {string} for user {string} with token {string} and save response as {string}` |
| When | `Set role for user {string} with raw body {string} token {string} and save response as {string}` |
| When | `Admin delete user {string} with token {string} and save response as {string}` |
| Then | `Assert admin stats are consistent in {string}` |

## auth

### `auth/jwtSteps.js`


**Shared JWT session (one rate-limited JWT login pair per run, see support/session.js)**

| Keyword | Phrase |
|---|---|
| Given | `a shared JWT session` |
| Given | `Craft {string} JWT from {string} and save as {string}` |

**/jwt/login (paced 12.5 s — every call counts, 400s too)**

| Keyword | Phrase |
|---|---|
| When | `JWT login with {string} and {string} and save response as {string}` |
| When | `JWT login with {string} and {string} and access ttl {string} and save response as {string}` |
| When | `JWT login with raw body {string} and save response as {string}` |
| When | `Send JWT {string} request with an oversized body and save response as {string}` |

**/jwt/me**

| Keyword | Phrase |
|---|---|
| When | `Get JWT me with token {string} and save response as {string}` |
| When | `Get JWT me with raw auth header {string} and save response as {string}` |
| When | `Get JWT me with no auth token and save response as {string}` |

**/jwt/refresh (the refresh token travels in the BODY)**

| Keyword | Phrase |
|---|---|
| When | `Refresh JWT with token {string} and save response as {string}` |
| When | `Refresh JWT with token {string} in the Authorization header only and save response as {string}` |
| When | `Refresh JWT with raw body {string} and save response as {string}` |

**/jwt/decode (public inspector)**

| Keyword | Phrase |
|---|---|
| When | `Decode JWT {string} and save response as {string}` |
| When | `Decode JWT with raw body {string} and save response as {string}` |

**Local (unverified) claim checks**

| Keyword | Phrase |
|---|---|
| Then | `Assert JWT {string} has claim {string} equals {string}` |
| Then | `Assert JWT {string} lifetime is {int} seconds` |

**/store/login (personas, password secret_sauce)**

| Keyword | Phrase |
|---|---|
| When | `Store login as {string} with password {string} and save response as {string}` |
| When | `Store login with raw body {string} and save response as {string}` |

### `auth/loginSteps.js`


**Login (POST /login — opaque token; paced 12.5 s by the client)**

| Keyword | Phrase |
|---|---|
| When | `Login with {string} and {string} and save response as {string}` |
| When | `Login with raw body {string} and save response as {string}` |
| Then | `Assert login response is successful in {string}` |

**Logout**

| Keyword | Phrase |
|---|---|
| When | `Logout user {string} with token {string} and save response as {string}` |
| When | `Logout user {string} with raw auth header {string} and save response as {string}` |
| When | `Logout user {string} with no auth token and save response as {string}` |

**HTTP Basic (GET /auth/basic — non-standard error shape: { error, message })**

| Keyword | Phrase |
|---|---|
| When | `Send GET basic auth request with no auth header and save as {string}` |
| When | `Send GET basic auth request with credentials {string} and save as {string}` |
| When | `Send GET basic auth request with raw auth header {string} and save as {string}` |

## bugs

### `bugs/bugReportSteps.js`

| Keyword | Phrase |
|---|---|
| When | `Submit a perfect {string} bug report anonymously and save response as {string}` |
| When | `Submit a perfect {string} bug report with token {string} and save response as {string}` |
| When | `Submit a {string} bug report with severity {string} anonymously and save response as {string}` |
| When | `Submit a {string} bug report anonymously and save response as {string}` |
| When | `Submit a perfect {string} bug report with raw auth header {string} and save response as {string}` |
| When | `Submit a bug report with raw body {string} anonymously and save response as {string}` |
| When | `List my bug reports with token {string} and save response as {string}` |
| When | `List my bug reports with query {string} and token {string} and save response as {string}` |
| When | `List my bug reports with no auth token and save response as {string}` |
| When | `Get bug report {string} with token {string} and save response as {string}` |
| When | `Get bug report {string} with no auth token and save response as {string}` |

**Score (/100: has_steps 25, steps_reproducible 20, expected_actual 25, severity_reasonable 15, title_quality 15)**

| Keyword | Phrase |
|---|---|
| Then | `Assert score criterion {string} is {string} in response {string}` |
| Then | `Assert every score criterion is {string} in response {string}` |

### `bugs/buggySteps.js`

| Keyword | Phrase |
|---|---|
| When | `Get buggy catalog and save response as {string}` |
| When | `Get buggy items with query {string} and save response as {string}` |
| Then | `Assert item ids are {string} in response {string}` |
| Then | `Assert every buggy item costs its id times 1.25 in response {string}` |
| When | `Post buggy cart with items {string} and save response as {string}` |
| When | `Post buggy cart with {int} items and save response as {string}` |
| When | `Post buggy cart with raw body {string} and save response as {string}` |
| Then | `Assert cart total is {string} in response {string}` |
| When | `Get buggy schedule with query {string} and save response as {string}` |

## challenges

### `challenges/challengeSteps.js`

| Keyword | Phrase |
|---|---|
| When | `List challenges with query {string} and save response as {string}` |
| When | `Get hints of challenge {string} and save response as {string}` |
| When | `Get challenge progress with token {string} and save response as {string}` |
| When | `Send challenge {string} request for {string} with no auth token and save response as {string}` |
| When | `Send challenge {string} request for {string} with raw auth header {string} and save response as {string}` |
| When | `Start challenge {string} with token {string} and save response as {string}` |
| When | `Start challenge {string} with query {string} and token {string} and save response as {string}` |
| When | `Extract the sandbox from {string}` |
| When | `Verify challenge {string} with token {string} and save response as {string}` |
| When | `Verify challenge {string} with raw body {string} and token {string} and save response as {string}` |
| When | `Reveal hint {int} of challenge {string} with token {string} and save response as {string}` |
| When | `Reveal a hint of challenge {string} with raw body {string} and token {string} and save response as {string}` |

## chaos

### `chaos/chaosSteps.js`


**Cache (conditional requests)**

| Keyword | Phrase |
|---|---|
| When | `Get chaos cache and save response as {string}` |
| When | `Send {string} chaos cache request and save response as {string}` |
| When | `Get chaos cache with header {string} value {string} and save response as {string}` |
| When | `Get chaos cache with If-None-Match {string} and If-Modified-Since {string} and save response as {string}` |

**Delay / timeout**

| Keyword | Phrase |
|---|---|
| When | `Get chaos delay {string} and save response as {string}` |
| When | `Get chaos delay {string} with a read timeout of {int} second and save response as {string}` |
| When | `Get chaos timeout with query {string} and save response as {string}` |
| When | `Get chaos timeout with query {string} and a read timeout of {int} second and save response as {string}` |
| Then | `Assert request {string} timed out` |
| Then | `Assert request {string} took between {int} and {int} seconds` |

**Echo**

| Keyword | Phrase |
|---|---|
| When | `Send {string} chaos echo with query {string} and save response as {string}` |
| When | `Send GET chaos echo with header {string} value {string} and save response as {string}` |
| When | `Post chaos echo as {string} with body {string} and save response as {string}` |
| When | `Post chaos echo with the bytes {string} and save response as {string}` |
| When | `Post chaos echo with a text body of {int} bytes and save response as {string}` |

**Flaky (seeded)**

| Keyword | Phrase |
|---|---|
| When | `Get chaos flaky with query {string} and save response as {string}` |
| When | `Get chaos flaky sequence with query {string} and save response as {string}` |
| When | `Get chaos flaky step {string} with query {string} and save response as {string}` |
| Then | `Assert flaky plan statuses are {string} in response {string}` |
| When | `Retry chaos flaky steps of plan {string} with query {string} until success and save as {string}` |

**Gzip**

| Keyword | Phrase |
|---|---|
| When | `Get chaos gzip with Accept-Encoding {string} and save response as {string}` |
| When | `Read the raw chaos gzip body with Accept-Encoding {string} and save its first bytes as {string}` |

**Redirect (status = `type`; 301/302 turn POST into GET, 307/308 keep it)**

| Keyword | Phrase |
|---|---|
| When | `Send {string} chaos redirect {string} with query {string} and save response as {string}` |
| When | `Send {string} chaos redirect {string} with query {string} and body {string} following redirects and save response as {string}` |
| When | `Send {string} directly to chaos redirect done and save response as {string}` |
| When | `Post directly to chaos redirect done a body of {int} bytes and save response as {string}` |
| Then | `Assert response {string} followed {int} redirects` |

**Status**

| Keyword | Phrase |
|---|---|
| When | `Get chaos status {string} and save response as {string}` |
| Then | `Assert response {string} is plain text {string}` |
| Then | `Assert response {string} is a Cloudflare error page for status {int}` |

## common

### `common/assertSteps.js`


**Status code**

| Keyword | Phrase |
|---|---|
| When | `Get and check status code {int} from {string}` |
| Then | `Assert response is not a server error in {string}` |
| Then | `Assert status code is one of {string} in {string}` |
| Then | `Assert response {string} took at least {int} seconds` |
| Then | `Assert error code is {string} in response {string}` |
| Then | `Assert response has request_id in {string}` |

**Headers**

| Keyword | Phrase |
|---|---|
| Then | `Assert response header "([^"]+)" equals "(.*)" in "([^"]+)"` *(regex)* |
| Then | `Assert response header "([^"]+)" contains "(.*)" in "([^"]+)"` *(regex)* |
| Then | `Assert response header {string} is present in {string}` |
| Then | `Assert response header {string} is absent in {string}` |
| Then | `Assert header {string} equals field {string} in response {string}` |

**Link header (RFC 8288)**

| Keyword | Phrase |
|---|---|
| Then | `Assert Link header relation {string} contains {string} in {string}` |
| Then | `Assert Link header relation {string} does not contain {string} in {string}` |
| Then | `Assert Link header has no relation {string} in {string}` |

**Body fields (dotted paths, own-property semantics)**

| Keyword | Phrase |
|---|---|
| Then | `Assert field {string} equals {string} in response {string}` |
| Then | `Assert field {string} is not null in response {string}` |
| Then | `Assert field {string} of {string} equals field {string} of {string}` |
| Then | `Assert field {string} has length {int} in response {string}` |
| Then | `Assert field {string} is null in response {string}` |
| Then | `Assert field {string} contains {string} in response {string}` |
| Then | `Assert field {string} is present in response {string}` |
| Then | `Assert field {string} is absent in response {string}` |

**Lists**

| Keyword | Phrase |
|---|---|
| Then | `Assert list {string} has {int} items in response {string}` |
| Then | `Assert list {string} has at most {int} items in response {string}` |
| Then | `Assert list {string} is sorted by {string} {string} in response {string}` |
| Then | `Assert every item of {string} has field {string} equals {string} in response {string}` |
| Then | `Assert every item of {string} has field {string} in response {string}` |
| Then | `Assert every item of {string} has no field {string} in response {string}` |
| Then | `Assert response body is empty in {string}` |

**Context values**

| Keyword | Phrase |
|---|---|
| Then | `Assert {string} not null` |
| Then | `Assert {string} equals {string}` |
| Then | `Assert {string} contains {string}` |
| Then | `Assert {string} matches regex {string}` |

### `common/dataSteps.js`


**Literals and generated test data**

| Keyword | Phrase |
|---|---|
| Given | `Save string {string} as {string}` |
| Given | `Save context value {string} as {string}` |
| Given | `Generate email and save as {string}` |
| Given | `Generate username and save as {string}` |
| Given | `Generate password and save as {string}` |
| Given | `Generate first name and save as {string}` |
| Given | `Generate last name and save as {string}` |
| Given | `Generate sender email and save as {string}` |
| Given | `Generate message subject and save as {string}` |
| Given | `Generate message body and save as {string}` |
| Given | `Generate invalid email and save as {string}` |
| Given | `Generate short password and save as {string}` |
| Given | `Generate fake mongo id and save as {string}` |
| Given | `Generate fake uuid and save as {string}` |
| Given | `Generate phone number and save as {string}` |
| Given | `Generate string of length {int} and save as {string}` |
| Given | `Generate local part and save as {string}` |
| Given | `Generate local part with underscore and hyphen and save as {string}` |
| Given | `Get current date and save as {string}` |
| Given | `Generate unique country and save as {string}` |
| Given | `Save upper-cased {string} as {string}` |

**Values taken from saved responses**

| Keyword | Phrase |
|---|---|
| Then | `Extract {string} from {string} and save as {string}` |
| Then | `Extract header {string} from {string} and save as {string}` |

**Debug**

| Keyword | Phrase |
|---|---|
| Then | `Print response {string}` |

## files

### `files/fileSteps.js`

| Keyword | Phrase |
|---|---|
| When | `Upload sample {string} with token {string} and save response as {string}` |
| When | `Upload sample {string} anonymously and save response as {string}` |
| When | `Upload sample {string} declared as {string} anonymously and save response as {string}` |
| When | `Upload sample {string} with description {string} anonymously and save response as {string}` |
| When | `Upload sample {string} in multipart field {string} anonymously and save response as {string}` |
| When | `Upload sample {string} with raw auth header {string} and save response as {string}` |
| When | `Upload a multipart body without a file part and save response as {string}` |
| When | `Upload a JSON body instead of multipart and save response as {string}` |

**List / metadata / download / delete**

| Keyword | Phrase |
|---|---|
| When | `List my files with token {string} and save response as {string}` |
| When | `List my files with query {string} and token {string} and save response as {string}` |
| When | `List my files with no auth token and save response as {string}` |
| When | `Get file {string} metadata and save response as {string}` |
| When | `Get file {string} metadata with raw auth header {string} and save response as {string}` |
| When | `Download file {string} and save response as {string}` |
| When | `Download file {string} with query {string} and save response as {string}` |
| When | `Delete file {string} with token {string} and save response as {string}` |
| When | `Delete file {string} anonymously and save response as {string}` |

**Byte-level assertions**

| Keyword | Phrase |
|---|---|
| Then | `Assert response {string} body equals sample {string}` |
| Then | `Assert field {string} equals the size of sample {string} in response {string}` |

## mail

### `mail/mailboxSteps.js`


**Create**

| Keyword | Phrase |
|---|---|
| When | `Create mailbox and save response as {string}` |
| When | `Create mailbox with domain {string} and save response as {string}` |
| When | `Create mailbox with local_part {string} and save response as {string}` |
| When | `Create mailbox with domain {string} local_part {string} and save response as {string}` |
| When | `Create mailbox with raw body {string} and save response as {string}` |

**Get / delete**

| Keyword | Phrase |
|---|---|
| When | `Get mailbox with token {string} and save response as {string}` |
| When | `Delete mailbox with token {string} and save response as {string}` |

### `mail/messageSteps.js`

| Keyword | Phrase |
|---|---|
| When | `Get messages for token {string} and save response as {string}` |
| When | `Get message {string} for token {string} and save response as {string}` |
| When | `Send message to token {string} from {string} subject {string} body {string} and save response as {string}` |
| When | `Send message to token {string} with raw body {string} and save response as {string}` |

**SMTP response simulator (send-to: always 200, `accepted` tells the outcome)**

| Keyword | Phrase |
|---|---|
| When | `Send to {string} from mailbox {string} and save response as {string}` |
| When | `Send to {string} from mailbox {string} with subject {string} and save response as {string}` |
| When | `Send to from mailbox {string} with raw body {string} and save response as {string}` |
| Then | `Assert messages list {string} items have no full body` |

## system

### `system/realtimeSteps.js`


**Server-Sent Events**

| Keyword | Phrase |
|---|---|
| When | `Stream SSE progress with query {string} and save the events as {string}` |
| When | `Request SSE progress with query {string} and save response as {string}` |
| Then | `Assert SSE {string} has {int} progress events counting up to 100 percent` |
| Then | `Assert SSE {string} ends with a done event with status {string} and total {int}` |

**WebSocket**

| Keyword | Phrase |
|---|---|
| When | `Open the WebSocket echo and save the welcome as {string}` |
| When | `Send the text {string} over the WebSocket and save the reply as {string}` |
| When | `Send the bytes {string} over the WebSocket and save the reply as {string}` |
| Then | `Assert WebSocket welcome {string} field {string} equals {string}` |
| Then | `Assert WebSocket welcome {string} field {string} starts with {string}` |
| When | `Send a plain GET to the WebSocket echo and save response as {string}` |

### `system/systemSteps.js`

| Keyword | Phrase |
|---|---|
| When | `Send GET health request and save as {string}` |
| When | `Send GET health request with X-Request-ID {string} and save as {string}` |

**API documents**

| Keyword | Phrase |
|---|---|
| When | `Download the API document {string} and save response as {string}` |
| When | `Download the API document {string} with query {string} and save response as {string}` |
| Then | `Assert Postman variable {string} is defined in response {string}` |

**reCAPTCHA**

| Keyword | Phrase |
|---|---|
| When | `Verify reCAPTCHA with raw body {string} and save response as {string}` |

## users

### `users/createUserSteps.js`

| Keyword | Phrase |
|---|---|
| Given | `Create minimal user and save response as {string}` |
| Given | `Create user in country {string} and save response as {string}` |
| Given | `Create admin user and save response as {string}` |
| Given | `a user with token {string}` |
| Given | `a user with id {string} and token {string}` |
| Given | `an admin with token {string}` |
| Given | `an admin with id {string} and token {string}` |
| When | `Create user with body and save response as {string}` |
| When | `Create user with full body and save response as {string}` |
| When | `Create user with all optional fields and save response as {string}` |
| When | `Create user with raw body {string} and save response as {string}` |

**Optional-field inputs consumed by "Create user with full body"**

| Keyword | Phrase |
|---|---|
| Given | `Set employment status {string}` |
| Given | `Set theme {string}` |
| Given | `Set interests {string}` |
| Given | `Set bio of length {int}` |
| Given | `Generate username of length {int} and save as {string}` |

### `users/modifyUserSteps.js`


**Update (PUT)**

| Keyword | Phrase |
|---|---|
| When | `Update user {string} with token {string} and save response as {string}` |
| When | `Update user {string} with raw body {string} token {string} and save response as {string}` |
| When | `Update user {string} with raw auth header {string} and save response as {string}` |
| When | `Update user {string} with no auth token and save response as {string}` |

**Patch (PATCH)**

| Keyword | Phrase |
|---|---|
| When | `Patch user {string} with field {string} value {string} token {string} and save response as {string}` |
| When | `Patch user {string} with raw body {string} token {string} and save response as {string}` |
| When | `Patch user {string} with empty body token {string} and save response as {string}` |
| When | `Patch user {string} with raw auth header {string} and save response as {string}` |
| When | `Patch user {string} with no auth token and save response as {string}` |

**Delete**

| Keyword | Phrase |
|---|---|
| When | `Delete user {string} with token {string} and save response as {string}` |
| When | `Delete user {string} with raw auth header {string} and save response as {string}` |
| When | `Delete user {string} with no auth token and save response as {string}` |

### `users/readUserSteps.js`


**Get / exists**

| Keyword | Phrase |
|---|---|
| When | `Send GET user request for {string} and save response as {string}` |
| When | `Send GET user request for {string} with raw auth header {string} and save response as {string}` |
| When | `Send GET user request for {string} with token {string} and save response as {string}` |
| When | `Send HEAD exists request for {string} and save response as {string}` |
| When | `Send GET exists request for {string} and save response as {string}` |
| Then | `Assert user response has all core fields in {string}` |

**List**

| Keyword | Phrase |
|---|---|
| When | `Send GET users list request and save response as {string}` |
| When | `Send GET users list request with page {string} per_page {string} and save response as {string}` |
| When | `Send GET users list request with query {string} and save response as {string}` |
| When | `Send GET users list request with query {string} and raw auth header {string} and save response as {string}` |
| When | `Send GET users list request with query {string} and token {string} and save response as {string}` |
| Then | `Assert users list total_pages matches total and per_page in {string}` |
| Then | `Assert users list is not empty in {string}` |
| Then | `Assert users list items have no {string} field in {string}` |

**OPTIONS**

| Keyword | Phrase |
|---|---|
| When | `Send OPTIONS users request and save response as {string}` |
| Then | `Assert options response has allowed_methods in {string}` |
| Then | `Assert options response has endpoints in {string}` |
| Then | `Assert Allow header contains {string} in {string}` |

## webhooks

### `webhooks/webhookSteps.js`

| Keyword | Phrase |
|---|---|
| When | `Create webhook inbox and save response as {string}` |
| When | `Get webhook inbox {string} and save response as {string}` |
| When | `Delete webhook inbox {string} and save response as {string}` |

**Capture (/webhooks/in/{ingest_token}) — bodies go as raw bytes, compared byte-for-byte later**

| Keyword | Phrase |
|---|---|
| When | `Send {string} to webhook ingest {string} and save response as {string}` |
| When | `Send POST to webhook ingest {string} with JSON body {string} and save response as {string}` |
| When | `Send POST to webhook ingest {string} with header {string} values {string} and {string} and query {string} and save response as {string}` |
| When | `Send POST to webhook ingest {string} with header {string} value {string} and save response as {string}` |
| When | `Send POST to webhook ingest {string} with a binary body and save response as {string}` |
| When | `Send POST to webhook ingest {string} with a body of size {string} and save response as {string}` |
| When | `Send POST to webhook ingest {string} signed with {string} as {string} and save response as {string}` |

**Events**

| Keyword | Phrase |
|---|---|
| When | `List webhook events of {string} and save response as {string}` |
| When | `List webhook events of {string} with query {string} and save response as {string}` |
| When | `Get webhook event {string} of {string} and save response as {string}` |
| Then | `Assert field {string} is the base64 of the binary body in response {string}` |


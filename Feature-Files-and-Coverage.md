# Feature Files & Coverage

**799 scenarios in 45 feature files, calling all 79 operations of the Swagger spec** (`npm run spec:coverage` → `79/79`). Scenario counts expand Outline rows and apply the default tag filter.

The feature files are shared verbatim with [play-api-python](https://github.com/romasky/play-api-python); live API behaviour the spec does not state is documented in each file's comments.

## Tagging Pattern

```gherkin
@allure.label.epic:User_Lifecycle @allure.label.suite:User_Management @allure.label.subSuite:Create_User
Feature: Create User

  @Run @Smoke @Positive @allure.label.severity:critical @allure.label.story:Positive_Scenario
  Scenario: Create user with minimal required fields returns 201
```

The **epic** tag also selects the CI matrix job, and the Allure report groups by epic → feature. **Every negative scenario asserts both the HTTP status and `error.code`** — except where the API has no error envelope (`GET /auth/basic`, HEAD / GET `/users/exists/{id}`, Cloudflare 52x pages, plain-text 404s).

## Feature File Index

### User_Lifecycle — 10 files, 189 scenarios

| File | SubSuite | Scenarios | Feature |
|---|---|---|---|
| `CreateUserTests.feature` | Create_User | 38 | Create User |
| `DeleteUserTests.feature` | Delete_User | 9 | Delete User |
| `GetUserTests.feature` | Get_User | 7 | Get User |
| `ListUsersQueryTests.feature` | List_Users_Query | 74 | List Users — limit, sort, filter, search, X-Total-Count and Link |
| `ListUsersTests.feature` | List_Users | 13 | List Users |
| `OptionalAuthReadTests.feature` | Optional_Auth_Reads | 17 | Optional authentication on reads (Feature 17) |
| `OptionsTests.feature` | Options | 2 | Options |
| `PatchUserTests.feature` | Patch_User | 10 | Patch User |
| `UpdateUserTests.feature` | Update_User | 12 | Update User |
| `UserExistsTests.feature` | User_Exists | 7 | User Exists |

### Authentication — 9 files, 128 scenarios

| File | SubSuite | Scenarios | Feature |
|---|---|---|---|
| `BasicAuthTests.feature` | Basic_Auth | 6 | Basic Auth |
| `JwtDecodeTests.feature` | JWT_Decode | 19 | JWT Decode (POST /jwt/decode) |
| `JwtLoginTests.feature` | JWT_Login | 13 | JWT Login (POST /jwt/login) |
| `JwtMeTests.feature` | JWT_Me | 21 | JWT Me (GET /jwt/me) |
| `JwtRefreshTests.feature` | JWT_Refresh | 17 | JWT Refresh (POST /jwt/refresh) |
| `LoginTests.feature` | Login | 13 | Login |
| `LogoutTests.feature` | Logout | 9 | Logout |
| `StoreLoginTests.feature` | Store_Login | 18 | Store Login (POST /store/login, SauceDemo personas) |
| `TokenSecurityTests.feature` | Token_Security | 12 | Token Security |

### Administration — 2 files, 55 scenarios

| File | SubSuite | Scenarios | Feature |
|---|---|---|---|
| `AdminTests.feature` | Admin_Endpoints | 43 | Admin endpoints (/admin/stats, /admin/users, role, delete) |
| `CreateAdminTests.feature` | Create_Admin | 12 | Create Admin (POST /users/create-admin) |

### Mail_Service — 6 files, 95 scenarios

| File | SubSuite | Scenarios | Feature |
|---|---|---|---|
| `MailboxCreateTests.feature` | Mailbox_Create | 18 | Mailbox Create |
| `MailboxDeleteTests.feature` | Mailbox_Delete | 8 | Mailbox Delete |
| `MailboxGetTests.feature` | Mailbox_Get | 3 | Mailbox Get |
| `MailMessagesTests.feature` | Mail_Messages | 8 | Mail Messages |
| `MailSendTests.feature` | Mail_Send | 7 | Mail Send |
| `MailSendToTests.feature` | Mail_Send_To | 51 | SMTP Response Simulator (POST /mail/{token}/send-to) |

### File_Storage — 2 files, 38 scenarios

| File | SubSuite | Scenarios | Feature |
|---|---|---|---|
| `FileAccessTests.feature` | File_Access | 18 | File Access (list mine, public metadata, download, delete) |
| `FileUploadTests.feature` | File_Upload | 20 | File Upload (POST /files/upload) |

### Webhooks — 2 files, 39 scenarios

| File | SubSuite | Scenarios | Feature |
|---|---|---|---|
| `WebhookCaptureTests.feature` | Webhook_Capture | 23 | Webhook Capture (ANY /webhooks/in/{ingest_token}) |
| `WebhookInboxTests.feature` | Webhook_Inbox | 16 | Webhook Inbox (create, read, delete, events list) |

### Bug_Hunting — 2 files, 79 scenarios

| File | SubSuite | Scenarios | Feature |
|---|---|---|---|
| `BuggyApiTests.feature` | Buggy_API | 44 | Buggy API (GET /buggy, /buggy/items, POST /buggy/cart/total, GET /buggy/schedule) |
| `BugReportTests.feature` | Bug_Reports | 35 | Bug Reports (POST/GET /bug-reports, auto-scored) |

### Chaos_Engineering — 6 files, 109 scenarios

| File | SubSuite | Scenarios | Feature |
|---|---|---|---|
| `ChaosCacheTests.feature` | Chaos_Cache | 12 | Chaos — conditional requests (GET /chaos/cache) |
| `ChaosEchoTests.feature` | Chaos_Echo | 13 | Chaos — echo (GET\|POST /chaos/echo) |
| `ChaosFlakyTests.feature` | Chaos_Flaky | 29 | Chaos — seeded flakiness (GET /chaos/flaky, /flaky/sequence, /flaky/step/{index}) |
| `ChaosStatusTests.feature` | Chaos_Status | 18 | Chaos — arbitrary status codes (GET /chaos/status/{code}) |
| `ChaosTimingTests.feature` | Chaos_Timing | 14 | Chaos — delays and timeouts (GET /chaos/delay/{seconds}, GET /chaos/timeout) |
| `ChaosTransportTests.feature` | Chaos_Transport | 23 | Chaos — compression and redirect chains (GET /chaos/gzip, GET\|POST /chaos/redirect/{n}) |

### Challenges — 2 files, 39 scenarios

| File | SubSuite | Scenarios | Feature |
|---|---|---|---|
| `ChallengeFlowTests.feature` | Challenge_Solving | 6 | Challenges — solving each challenge end to end |
| `ChallengesTests.feature` | Challenge_Catalog | 33 | Challenges — catalog, hints, attempts and verification rules |

### System — 4 files, 28 scenarios

| File | SubSuite | Scenarios | Feature |
|---|---|---|---|
| `ApiDocsTests.feature` | API_Documents | 9 | API documents (OpenAPI 2.0 JSON/YAML, Postman collection/environment) |
| `HealthTests.feature` | Availability | 4 | Health Check |
| `RealtimeTests.feature` | SSE_and_WebSocket | 10 | Realtime — Server-Sent Events (GET /sse/progress) and WebSocket echo (GET /ws/echo) |
| `RecaptchaTests.feature` | Verify_Recaptcha | 5 | reCAPTCHA verification (POST /verify-recaptcha) |

## Not Tested on Purpose

429 responses (they would drain the shared per-IP buckets), 503 "not configured", a real reCAPTCHA pass, the WebSocket 1009 close (> 32 KiB frame, ~20 s), a JWT `INVALID_TOKEN` with a genuine signature (needs the server secret).

## Running a Subset

```bash
npx cucumber-js --tags "@Run and @allure.label.epic:Chaos_Engineering"   # one epic
npx cucumber-js --tags "@Run and @allure.label.subSuite:JWT_Refresh"     # one feature file (each has its own subSuite)
npx cucumber-js --name "HEAD is captured"                                # scenarios by name (substring)
npx cucumber-js --tags "@Smoke"                                          # smoke
```

> Passing a feature file path does **not** narrow the run: a path on the command line is added to the
> profile's `paths` (`features/**/*.feature`), so everything still runs. Select with `--tags` or `--name`.

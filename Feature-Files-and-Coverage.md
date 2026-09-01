# Feature Files & Coverage

## Allure Label Hierarchy

All feature files follow this tagging pattern:

```gherkin
@allure.label.epic:User_Lifecycle @allure.label.suite:User_Management @allure.label.subSuite:Create_User
Feature: Create User

  @Run @Smoke @Positive @allure.label.severity:critical @allure.label.story:Positive_Scenario
  Scenario: Create user with minimal required fields returns 201
    ...
```

This produces the Allure Suites tree: **Epic → Suite → SubSuite → Story**.

**Every negative scenario asserts both the HTTP status and `error.code`** (except endpoints that have no error envelope: `GET /auth/basic` and HEAD/GET `/users/exists/:id`).

---

## Feature File Index

Scenario counts expand Scenario Outlines to example rows (181 total, 18 files).

### User Management (`epic: User_Lifecycle`, `suite: User_Management`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `CreateUserTests.feature` | Create_User | 39 | POST /users/create — minimal / all-optional-fields, username length 3·30·31, interests, gender×4 / employment×5 / theme×3 outlines, bio > 500, invalid enums, duplicate email **and** username 409, `request_id` + `error.details` names the field, e2e flow |
| `GetUserTests.feature` | Get_User | 7 | GET /users/get/:id — same id + all core fields (typed), no password / access_token, non-existent, malformed ID outline ×3 |
| `ListUsersTests.feature` | List_Users | 13 | GET /users/list — pagination fields, per_page 5 / 100, items have no access_token / password, cache-control, invalid-pagination outline ×7 (never 5xx; live API returns `400 INVALID_PAGINATION`) |
| `UserExistsTests.feature` | User_Exists | 7 | HEAD + GET /users/exists/:id — X-User-Exists true/false, after delete → false |
| `UpdateUserTests.feature` | Update_User | 8 | PUT /users/update/:id — full replace, no header → `MISSING_TOKEN`, wrong token / non-existent → `INVALID_TOKEN`, validation, after logout, e2e |
| `PatchUserTests.feature` | Patch_User | 10 | PATCH /users/patch/:id — single field, empty body → 200, no header → `MISSING_TOKEN`, another user's token → `INVALID_TOKEN`, after logout, e2e |
| `DeleteUserTests.feature` | Delete_User | 8 | DELETE /users/delete/:id — 204 with empty body, no header, wrong / another user's token (victim still exists), verify via GET + HEAD |
| `OptionsTests.feature` | Options | 2 | OPTIONS /users/options — 204 |

### Authentication (`epic: Authentication`)

| File | Suite / SubSuite | Scenarios | Covers |
|---|---|---|---|
| `LoginTests.feature` | Authentication / Login | 13 | POST /login — success (typed), token format, previous-token invalidation, credential + validation errors, `request_id` and `x-request-id` on the 401 path |
| `LogoutTests.feature` | Authentication / Logout | 8 | POST /users/logout/:id — success, token revocation (PATCH + DELETE), double logout → `INVALID_TOKEN`, no header → `MISSING_TOKEN`, login-logout-login flow |
| `TokenSecurityTests.feature` | **User_Management** / Token_Security | 12 | Auth hardening of PUT / PATCH / DELETE / logout — empty `Bearer ` (4), logged-out attacker vs another account (2), malformed header outline ×5, valid token of user B vs user A. See [Authorization Header Testing](Authorization-Header-Testing) |
| `BasicAuthTests.feature` | Authentication / Basic_Auth | 6 | GET /auth/basic — admin/admin 200, no header (+ `WWW-Authenticate`), wrong password, malformed header outline ×3 |

> `TokenSecurityTests` sits under suite `User_Management` on purpose — it inherits the 2 s create-user pacing hook.

### System (`epic: System`, `suite: Health_Check`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `HealthTests.feature` | Availability | 4 | GET /health — `status == ok`, `time`, content-type, auto-generated and **echoed** `X-Request-ID` |

### Mail Service (`epic: Mail_Service`, `suite: Mail_Service`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `MailboxCreateTests.feature` | Mailbox_Create | 18 | POST /mail/create — all 4 domains, custom local_part, boundary 3 / 30 chars, `_` and `-`, validation errors (all with `INVALID_LOCAL_PART` / `INVALID_DOMAIN`), duplicate 409, UUID token format |
| `MailboxGetTests.feature` | Mailbox_Get | 3 | GET /mail/:token — all required fields, non-existent token 404 |
| `MailboxDeleteTests.feature` | Mailbox_Delete | 8 | DELETE /mail/:token — 204 empty body, verify via GET, double-delete 404, messages cascade-deleted (list **and** single message 404) |
| `MailSendTests.feature` | Mail_Send | 7 | POST /mail/:token/send — success, html_body, all 3 required-field errors, non-existent mailbox |
| `MailMessagesTests.feature` | Mail_Messages | 8 | GET /mail/:token/messages(+/:id) — count, list has `body_preview` but **no** `body` / `html_body` / `headers` (typed), newest first, cross-mailbox and fake id → `MESSAGE_NOT_FOUND` |

---

## Total: 181 scenarios / 18 files / 19 endpoints

Not covered: `POST /verify-recaptcha` (needs a live Google reCAPTCHA token).

---

## Scenario Tag Combinations

Each scenario carries a combination of:

```gherkin
@Run              # mandatory — included in default CI run
@Smoke            # fast critical path
@Positive         # or @Negative or @Flow
@allure.label.severity:critical   # or :normal, :minor
@allure.label.story:Positive_Scenario  # or :Negative_Scenario, :End_to_End_Flow
```

## Running a Specific Feature

```bash
# By file
npx cucumber-js features/play_qa_api/TokenSecurityTests.feature

# By subSuite tag
npx cucumber-js --tags "@allure.label.subSuite:Login"

# Smoke only
npx cucumber-js --tags "@Smoke"

# All negative scenarios
npx cucumber-js --tags "@Negative"
```

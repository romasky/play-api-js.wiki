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

---

## Feature File Index

### User Management (`epic: User_Lifecycle`, `suite: User_Management`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `CreateUserTests.feature` | Create_User | ~28 | POST /users/create — positive, negative, Scenario Outlines for gender×4 / employment×5 / theme×3, e2e flow |
| `GetUserTests.feature` | Get_User | 4 | GET /users/get/:id — existing, non-existent, malformed ID outline ×3 |
| `ListUsersTests.feature` | List_Users | 5 | GET /users/list — pagination fields, cache-control header, non-empty check |
| `UserExistsTests.feature` | User_Exists | 6 | HEAD + GET /users/exists/:id — X-User-Exists header true/false |
| `UpdateUserTests.feature` | Update_User | 7 | PUT /users/update/:id — full replace, auth errors, validation, e2e flow |
| `PatchUserTests.feature` | Patch_User | 7 | PATCH /users/patch/:id — partial update, auth errors, e2e flow |
| `DeleteUserTests.feature` | Delete_User | 6 | DELETE /users/delete/:id — success, auth errors, verify via GET + HEAD |
| `OptionsTests.feature` | Options | 2 | OPTIONS /users/options — allowed_methods, Allow header |

### Authentication (`epic: Authentication`, `suite: Authentication`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `LoginTests.feature` | Login | 11 | POST /login — success, token format, previous-token invalidation, all validation errors |
| `LogoutTests.feature` | Logout | 7 | POST /users/logout/:id — success, token revocation, login-logout-login flow |

### System (`epic: System`, `suite: Health_Check`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `HealthTests.feature` | Availability | 3 | GET /health — status field, time field, content-type, x-request-id |

### Mail Service (`epic: Mail_Service`, `suite: Mail_Service`)

| File | SubSuite | Scenarios | Covers |
|---|---|---|---|
| `MailboxCreateTests.feature` | Mailbox_Create | ~13 | POST /mail/create — all 4 domains, custom local_part, validation errors, duplicate 409, UUID token format |
| `MailboxGetTests.feature` | Mailbox_Get | 3 | GET /mail/:token — all required fields, non-existent token 404 |
| `MailboxDeleteTests.feature` | Mailbox_Delete | 7 | DELETE /mail/:token — success, verify via GET, double-delete 404, messages cascade-deleted |
| `MailSendTests.feature` | Mail_Send | 7 | POST /mail/:token/send — success, html_body, all 3 required-field errors, non-existent mailbox |
| `MailMessagesTests.feature` | Mail_Messages | 8 | GET /mail/:token/messages + GET /mail/:token/messages/:id — count, body_preview vs body, cross-mailbox 404 |

---

## Total: ~128 scenarios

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
npx cucumber-js features/play_qa_api/CreateUserTests.feature

# By subSuite tag
npx cucumber-js --tags "@allure.label.subSuite:Login"

# Smoke only
npx cucumber-js --tags "@Smoke"

# All negative scenarios
npx cucumber-js --tags "@Negative"
```

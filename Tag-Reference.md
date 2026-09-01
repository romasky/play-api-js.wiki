# Tag Reference

Tags appear at the Feature level (inherited by all scenarios) and/or the Scenario level.

---

## Execution Tags

These tags control whether a scenario runs under the default tag filter:
`@Run and not @Ignore and not @Bug and not @NotImplemented`

| Tag | Meaning | CI behavior |
|---|---|---|
| `@Run` | Include in standard run | ✅ Runs |
| `@Ignore` | Intentionally skipped | ❌ Excluded |
| `@Bug` | Known failing — tracked | ❌ Excluded |
| `@NotImplemented` | Placeholder scenario | ❌ Excluded |

---

## Test Type Tags

| Tag | Meaning |
|---|---|
| `@Smoke` | Critical path — the minimum set to validate the API is working |
| `@Positive` | Happy path — valid inputs, expected 2xx responses |
| `@Negative` | Error paths — invalid inputs, auth failures, 4xx responses |
| `@Flow` | Multi-step end-to-end scenario — creates, uses, and cleans up resources |

---

## Allure Label Tags

These tags are read by `allure-cucumberjs` and control how results are organized in the Allure report.

### Report Hierarchy

| Tag | Allure panel | Example value |
|---|---|---|
| `@allure.label.epic:X` | Behaviors → Epic | `User_Lifecycle`, `Authentication`, `Mail_Service`, `System` |
| `@allure.label.suite:X` | Suites → Suite | `User_Management`, `Authentication`, `Mail_Service`, `Health_Check` |
| `@allure.label.subSuite:X` | Suites → SubSuite | `Create_User`, `Login`, `Token_Security`, `Basic_Auth`, `Mailbox_Create`, etc. |
| `@allure.label.story:X` | Stories | `Positive_Scenario`, `Negative_Scenario`, `End_to_End_Flow` |

### Severity

| Tag | Meaning |
|---|---|
| `@allure.label.severity:critical` | Must-pass — failure blocks release |
| `@allure.label.severity:normal` | Standard importance |
| `@allure.label.severity:minor` | Nice to have |

> **Note:** `allure-cucumberjs` derives the Suite name from the **`Feature:` name** in the Gherkin file. The `@allure.label.suite:X` tag adds an extra label entry but the Feature name controls the Suites tree. Use descriptive Feature names like `Create User`, not paths.

---

## All Epic / Suite / SubSuite Combinations

| Epic | Suite | SubSuite | Feature file |
|---|---|---|---|
<!-- Token_Security is epic Authentication but suite User_Management so it inherits the 2 s create-user pacing hook -->
| User_Lifecycle | User_Management | Create_User | CreateUserTests.feature |
| User_Lifecycle | User_Management | Get_User | GetUserTests.feature |
| User_Lifecycle | User_Management | List_Users | ListUsersTests.feature |
| User_Lifecycle | User_Management | User_Exists | UserExistsTests.feature |
| User_Lifecycle | User_Management | Update_User | UpdateUserTests.feature |
| User_Lifecycle | User_Management | Patch_User | PatchUserTests.feature |
| User_Lifecycle | User_Management | Delete_User | DeleteUserTests.feature |
| User_Lifecycle | User_Management | Options | OptionsTests.feature |
| Authentication | Authentication | Login | LoginTests.feature |
| Authentication | Authentication | Logout | LogoutTests.feature |
| Authentication | Authentication | Basic_Auth | BasicAuthTests.feature |
| Authentication | **User_Management** | Token_Security | TokenSecurityTests.feature |
| System | Health_Check | Availability | HealthTests.feature |
| Mail_Service | Mail_Service | Mailbox_Create | MailboxCreateTests.feature |
| Mail_Service | Mail_Service | Mailbox_Get | MailboxGetTests.feature |
| Mail_Service | Mail_Service | Mailbox_Delete | MailboxDeleteTests.feature |
| Mail_Service | Mail_Service | Mail_Send | MailSendTests.feature |
| Mail_Service | Mail_Service | Mail_Messages | MailMessagesTests.feature |

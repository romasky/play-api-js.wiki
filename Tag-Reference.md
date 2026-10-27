# Tag Reference

Tags appear on the Feature (inherited by every scenario) and/or on the Scenario.

## Execution Tags

The default filter (`cucumber.js`) is `@Run and not @Ignore and not @Bug and not @NotImplemented`.

| Tag | Meaning | Default run |
|---|---|---|
| `@Run` | include in the standard run | ✅ |
| `@Ignore` | intentionally skipped | ❌ |
| `@Bug` | known failing, tracked | ❌ |
| `@NotImplemented` | placeholder | ❌ |

## Test Type Tags

| Tag | Meaning |
|---|---|
| `@Smoke` | critical path — the minimum set that proves the API works |
| `@Positive` | happy path, 2xx |
| `@Negative` | error path — asserts status **and** `error.code` |
| `@Flow` | multi-step end to end |

## Allure Label Tags

| Tag | Used for | Values |
|---|---|---|
| `@allure.label.epic:X` | report grouping (epic → feature) **and the CI matrix job** | the 10 epics below |
| `@allure.label.suite:X` | Suites label | e.g. `User_Management`, `Authentication`, `Chaos_Engineering` |
| `@allure.label.subSuite:X` | one per feature file | e.g. `Create_User`, `JWT_Refresh`, `Webhook_Capture` |
| `@allure.label.story:X` | scenario kind | `Positive_Scenario`, `Negative_Scenario`, `End_to_End_Flow` |
| `@allure.label.severity:X` | importance | `critical`, `normal`, `minor` |

> A new epic must also be added to a job in `.github/workflows/test.yml` — the lint job fails otherwise, because a missing epic would silently drop its scenarios from CI.

## All Epic / Suite / SubSuite Combinations

| Epic | Suite | SubSuite | Feature file |
|---|---|---|---|
| User_Lifecycle | User_Management | Create_User | CreateUserTests.feature |
| User_Lifecycle | User_Management | Delete_User | DeleteUserTests.feature |
| User_Lifecycle | User_Management | Get_User | GetUserTests.feature |
| User_Lifecycle | User_Management | List_Users_Query | ListUsersQueryTests.feature |
| User_Lifecycle | User_Management | List_Users | ListUsersTests.feature |
| User_Lifecycle | User_Management | Optional_Auth_Reads | OptionalAuthReadTests.feature |
| User_Lifecycle | User_Management | Options | OptionsTests.feature |
| User_Lifecycle | User_Management | Patch_User | PatchUserTests.feature |
| User_Lifecycle | User_Management | Update_User | UpdateUserTests.feature |
| User_Lifecycle | User_Management | User_Exists | UserExistsTests.feature |
| Authentication | Authentication | Basic_Auth | BasicAuthTests.feature |
| Authentication | Authentication | JWT_Decode | JwtDecodeTests.feature |
| Authentication | Authentication | JWT_Login | JwtLoginTests.feature |
| Authentication | Authentication | JWT_Me | JwtMeTests.feature |
| Authentication | Authentication | JWT_Refresh | JwtRefreshTests.feature |
| Authentication | Authentication | Login | LoginTests.feature |
| Authentication | Authentication | Logout | LogoutTests.feature |
| Authentication | Authentication | Store_Login | StoreLoginTests.feature |
| Authentication | **User_Management** | Token_Security | TokenSecurityTests.feature |
| Administration | Administration | Admin_Endpoints | AdminTests.feature |
| Administration | Administration | Create_Admin | CreateAdminTests.feature |
| Mail_Service | Mail_Service | Mailbox_Create | MailboxCreateTests.feature |
| Mail_Service | Mail_Service | Mailbox_Delete | MailboxDeleteTests.feature |
| Mail_Service | Mail_Service | Mailbox_Get | MailboxGetTests.feature |
| Mail_Service | Mail_Service | Mail_Messages | MailMessagesTests.feature |
| Mail_Service | Mail_Service | Mail_Send | MailSendTests.feature |
| Mail_Service | Mail_Service | Mail_Send_To | MailSendToTests.feature |
| File_Storage | File_Storage | File_Access | FileAccessTests.feature |
| File_Storage | File_Storage | File_Upload | FileUploadTests.feature |
| Webhooks | Webhooks | Webhook_Capture | WebhookCaptureTests.feature |
| Webhooks | Webhooks | Webhook_Inbox | WebhookInboxTests.feature |
| Bug_Hunting | Bug_Hunting | Buggy_API | BuggyApiTests.feature |
| Bug_Hunting | Bug_Hunting | Bug_Reports | BugReportTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Cache | ChaosCacheTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Echo | ChaosEchoTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Flaky | ChaosFlakyTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Status | ChaosStatusTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Timing | ChaosTimingTests.feature |
| Chaos_Engineering | Chaos_Engineering | Chaos_Transport | ChaosTransportTests.feature |
| Challenges | Challenges | Challenge_Solving | ChallengeFlowTests.feature |
| Challenges | Challenges | Challenge_Catalog | ChallengesTests.feature |
| System | API_Discovery | API_Documents | ApiDocsTests.feature |
| System | Health_Check | Availability | HealthTests.feature |
| System | Realtime | SSE_and_WebSocket | RealtimeTests.feature |
| System | Recaptcha | Verify_Recaptcha | RecaptchaTests.feature |

`TokenSecurityTests` is epic `Authentication` but suite `User_Management` — a leftover from the old create-user pacing hook; pacing is per endpoint now, so the suite label no longer has any effect on timing.

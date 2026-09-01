# Project Structure

```
play-api-js/
├── package.json                        # Dependencies and npm scripts
├── cucumber.js                         # Cucumber runner config
├── allure.config.js                    # Allure 3 "awesome" UI plugin
├── .env                                # Runtime config (BASE_URL, REQUEST_TIMEOUT) — git-ignored
├── .gitignore
├── README.md
│
├── .github/
│   └── workflows/
│       └── test.yml                    # GitHub Actions CI pipeline
│
├── allure-results/
│   └── categories.json                 # Allure failure categories (committed)
│
├── src/
│   ├── config/
│   │   └── config.js                   # Reads .env via dotenv → { baseUrl, requestTimeout }
│   │
│   ├── api/
│   │   ├── apiPaths.js                 # All endpoint paths (incl. AUTH_BASIC)
│   │   └── restClient.js               # axios wrapper — single request() with Allure step + attachments
│   │
│   ├── utils/
│   │   ├── generator.js                # Random data generators
│   │   └── jsonPath.js                 # getPath / hasPath — typed dotted-path body checks
│   │
│   ├── models/
│   │   ├── createUserReq.js            # Request: POST /users/create, PUT, PATCH (+ profile/contacts/address/employment/settings sub-builders)
│   │   ├── loginReq.js                 # Request: POST /login
│   │   ├── createMailboxReq.js         # Request: POST /mail/create
│   │   ├── sendMessageReq.js           # Request: POST /mail/:token/send
│   │   ├── userResponse.js             # assertCoreFields
│   │   ├── loginResponse.js            # assertSuccessful
│   │   ├── mailboxResponse.js          # assertListItemsHaveNoFullBody
│   │   ├── usersListResponse.js        # assertNotEmpty, assertItemsHaveNoField
│   │   └── errorResponse.js            # assertCode, assertHasRequestId
│   │
│   ├── context/
│   │   └── scenarioContext.js          # Global/local variable store
│   │
│   └── steps/
│       ├── commonSteps.js              # Data generation, Extract, typed field/header/status assertions, debug
│       ├── accountsSteps.js            # Users + login + logout (bearer / raw / no-auth variants) + rate-limit hooks
│       ├── mailSteps.js                # Mailbox + message steps
│       ├── healthSteps.js              # Health check steps
│       ├── basicAuthSteps.js           # GET /auth/basic steps
│       └── optionsSteps.js             # OPTIONS endpoint steps
│
└── features/
    └── play_qa_api/
        ├── CreateUserTests.feature
        ├── GetUserTests.feature
        ├── ListUsersTests.feature
        ├── UserExistsTests.feature
        ├── UpdateUserTests.feature
        ├── PatchUserTests.feature
        ├── DeleteUserTests.feature
        ├── LoginTests.feature
        ├── LogoutTests.feature
        ├── TokenSecurityTests.feature
        ├── BasicAuthTests.feature
        ├── OptionsTests.feature
        ├── HealthTests.feature
        ├── MailboxCreateTests.feature
        ├── MailboxGetTests.feature
        ├── MailboxDeleteTests.feature
        ├── MailSendTests.feature
        └── MailMessagesTests.feature
```

## Key Files Explained

### `cucumber.js`
The main runner config. Sets the tag filter `@Run and not @Ignore and not @Bug and not @NotImplemented`, registers the Allure formatter (and requires `allure-cucumberjs` so `step()`/`attachment()` resolve the runtime), and forces `parallel: 1` (single-threaded) to share `ScenarioContext` safely.

### `src/api/apiPaths.js`
A single source of truth for all API paths. Static paths are constants; parameterized paths (needing `:id` or `:token`) are arrow functions:
```js
usersGet: (id) => `/api/v1/users/get/${id}`
```

### `src/api/restClient.js`
axios instance with:
- `validateStatus: () => true` — never throws on 4xx/5xx
- `request(method, path, { body, params, headers })` — every verb goes through it: one Allure sub-step per HTTP call, parameters + awaited `Request Body` / `Response Body` attachments
- `bearerHeader(token)` — adds `Bearer ` once, throws on null

### `src/utils/jsonPath.js`
`getPath` / `hasPath` used by every typed body assertion. See [Architecture](Architecture#utilsjsonpathjs).

### `src/context/scenarioContext.js`
The shared state store. See [Scenario Context](Scenario-Context) for full documentation.

### `allure-results/categories.json`
Committed to the repo and kept in `allure-results/` for report generation. Defines three failure categories: API Defects, Network & Connectivity Issues, and Test Infrastructure Errors.

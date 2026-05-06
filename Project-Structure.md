# Project Structure

```
play-api-js/
├── package.json                        # Dependencies and npm scripts
├── cucumber.js                         # Cucumber runner config
├── .env                                # Runtime config (base URL, timeouts)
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
│   │   └── config.js                   # Reads .env via dotenv
│   │
│   ├── api/
│   │   ├── apiPaths.js                 # All endpoint paths
│   │   └── restClient.js               # axios wrapper with Allure steps
│   │
│   ├── utils/
│   │   └── generator.js                # Random data generators
│   │
│   ├── models/
│   │   ├── createUserReq.js            # Request: POST /users/create, PUT, PATCH
│   │   ├── loginReq.js                 # Request: POST /login
│   │   ├── createMailboxReq.js         # Request: POST /mail/create
│   │   ├── sendMessageReq.js           # Request: POST /mail/:token/send
│   │   ├── userResponse.js             # Response accessors: user object
│   │   ├── loginResponse.js            # Response accessors: login 200
│   │   ├── mailboxResponse.js          # Response accessors: mailbox + messages
│   │   ├── usersListResponse.js        # Response accessors: GET /users/list
│   │   └── errorResponse.js            # Response accessors: standard error envelope
│   │
│   ├── context/
│   │   └── scenarioContext.js          # Global/local variable store
│   │
│   └── steps/
│       ├── commonSteps.js              # Data generation, assertions, debug
│       ├── accountsSteps.js            # Users + login + logout + rate-limit hooks
│       ├── mailSteps.js                # Mailbox + message steps
│       ├── healthSteps.js              # Health check steps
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
The main runner config. Sets the tag filter `@Run and not @Ignore and not @Bug and not @NotImplemented`, enables the Allure formatter, and forces `parallel: 1` (single-threaded) to share `ScenarioContext` safely.

### `src/api/apiPaths.js`
A single source of truth for all API paths. Static paths are constants; parameterized paths (needing `:id` or `:token`) are arrow functions:
```js
usersGet: (id) => `/api/v1/users/get/${id}`
```

### `src/api/restClient.js`
axios instance with:
- `validateStatus: () => true` — never throws on 4xx/5xx
- Each method wrapped in `allure.step(...)` — creates a step entry in the Allure report
- `attachResponse()` — attaches the response body as JSON to the Allure step

### `src/context/scenarioContext.js`
The shared state store. See [Scenario Context](Scenario-Context) for full documentation.

### `allure-results/categories.json`
Committed to the repo and copied into `allure-results/` before report generation. Defines three failure categories: API Defects, Network & Connectivity Issues, and Test Infrastructure Errors.

# Project Structure

```
play-api-js/
├── package.json                  # scripts: test, test:smoke, test:dry, spec:drift, spec:coverage, docs:steps, allure:*
├── cucumber.js                   # runner config: paths, require (support first), formatters, tag filter, parallel: 1
├── allurerc.mjs                  # Allure 3 config: report name, epic → feature grouping, environment, failure categories
├── spec/openapi.json             # Swagger 2.0 snapshot the expectations are written against (79 operations)
├── .github/workflows/test.yml    # lint → spec-drift → 6-job epic matrix → report → GitHub Pages
├── tools/
│   ├── spec.js                   # shared snapshot loader
│   ├── spec-drift.js             # live Swagger vs snapshot, per operation and response code
│   ├── spec-coverage.js          # operations a run called (from the Allure sub-step names)
│   └── step-reference.js         # generates the Step Definitions Reference wiki page
├── src/
│   ├── config/config.js          # BASE_URL, REQUEST_TIMEOUT, ADMIN_SEED_CODE (dotenv + process.env)
│   ├── http/
│   │   ├── client.js             # request(): the ONE HTTP choke point (see Architecture)
│   │   ├── throttle.js           # per-endpoint rate-limit pacing
│   │   ├── attach.js             # the only Allure attachment path; scrub() / show() mask secrets
│   │   └── paths.js              # every endpoint path (+ BASE = /api/v1)
│   ├── contracts/
│   │   ├── index.js              # ajv registry (method, path) → schema; check(), assertContract(), ContractError
│   │   ├── schema.js             # tiny schema vocabulary: obj(), arr(), nullable(), entry()
│   │   └── <domain>.js           # users, auth, admin, mail, files, webhooks, bugs, challenges, chaos, system
│   ├── services/<domain>.js      # one module per API domain: plain values in, raw response out
│   ├── builders/                 # request bodies: users (incl. admin), mail, bugs (reports, carts)
│   ├── assertions/
│   │   ├── body.js               # lists, ordering, pages, the error envelope
│   │   └── headers.js            # header lookup, RFC 8288 Link parsing
│   ├── support/
│   │   ├── world.js              # per-scenario World: variables, ${key}, query()/bearer()/rawAuth(), defer()
│   │   ├── hooks.js              # 60 s step timeout; failure wrapper (scrub + classify); After → cleanups
│   │   ├── auth.js               # bearer / raw / none / basic Authorization headers
│   │   ├── cleanup.js            # saveCreated(): register deletion, even on a contract violation
│   │   └── session.js            # one shared JWT session per run
│   ├── utils/                    # generator, jsonPath, jwtTools, samples, webhookSign, sse, lookup
│   └── steps/                    # function steps on the World, one folder per domain
│       ├── common/               # data generation, extraction, generic status / header / field / list assertions
│       ├── users/  auth/  admin/  mail/  files/  webhooks/
│       └── bugs/  chaos/  challenges/  system/
└── features/play_qa_api/         # 45 feature files — see Feature Files & Coverage
```

## Where Things Go

| You want to… | Put it in |
|---|---|
| call a new endpoint | its path in `src/http/paths.js`, a function in `src/services/<domain>.js` |
| check its 2xx body | a schema + `entry()` row in `src/contracts/<domain>.js` |
| add a step phrase | `src/steps/<domain>/` — a `function` step using `this.save()` / `this.str()` / `this.query()` |
| assert something reusable | `src/assertions/` |
| delete what a step creates | `saveCreated()` (`src/support/cleanup.js`) or `this.defer(fn)` |
| pace a new rate-limited endpoint | a row in `BUCKETS` (`src/http/throttle.js`) |

Generated output (`allure-results/`, `allure-report/`, `reports/`) and local notes (`docs/`, `.env`) are git-ignored.

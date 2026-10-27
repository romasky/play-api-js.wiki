# Contracts, Builders & Assertions

Three small layers around the HTTP client: **contracts** check every 2xx body, **builders** produce request bodies, **assertions** hold the reusable checks steps call.

---

## Contracts (`src/contracts/`)

Every 2xx JSON response is validated against the JSON Schema registered for its `(method, path)` — automatically, inside `request()`, whatever the scenario asserts afterwards.

```js
// src/contracts/users.js
const UserResponse = obj({ id: str, email: str, username: str, profile: object, metadata: object });

const CONTRACTS_2XX = [
  entry('POST', '/users/create',    'UserResponse',      UserResponse),
  entry('GET',  '/users/list',      'UsersListResponse', UsersListResponse),
  entry('GET',  '/users/get/[^/]+', 'UserResponse',      UserResponse),
  // …
];
```

- **Strict on types, open to new fields.** An integer field rejects `"900"`, a boolean rejects `"true"`; extra properties are allowed — the API may add fields, a contract asserts the documented ones.
- **Vocabulary** (`schema.js`): `obj(required, optional)`, `arr(items)`, `nullable(schema)` (present, value or `null` — for keys that are "always there, maybe null", like `/jwt/decode`'s `signature_valid`), `str`, `int`, `num`, `bool`, `object`, `any`.
- **Registry** (`index.js`): rows are `paths.BASE + regex`, anchored at the end, first match wins — `GET /mail/{token}` can never swallow `/mail/{token}/messages`. Compiled once with ajv (`strict`, `allErrors`).
- **No row** for empty or binary 2xx answers: DELETE 204, HEAD, OPTIONS, downloads, SSE, YAML.
- **A violation** throws `ContractError`, which carries the response (so `saveCreated()` still registers the cleanup) and is reported as **failed** under *Contract violations*.
- **Explicit checks** reuse the same schemas: `assertContract('UserResponse', body)` backs `Assert user response has all core fields in "r"`.

New 2xx endpoint → a schema and a row in `src/contracts/<domain>.js` (and the module in `index.js`).

---

## Builders (`src/builders/`)

camelCase in, snake_case out; undefined fields are dropped, so a builder call sends only what the scenario set.

| Module | Builds |
|---|---|
| `users.js` | `createUserReq` + `profileReq` / `contactsReq` / `addressReq` / `employmentReq` / `settingsReq`; `minimalUser({ country })` (returns `{ email, password, body }`), `adminUser({ seedCode, email })` (`seedCode: null` omits the field), `fullUser()`, random PUT / PATCH bodies |
| `mail.js` | `createMailboxReq({ domain, localPart })`, `sendMessageReq({ from, subject, body, htmlBody })` |
| `bugs.js` | `perfectBugReport(bugId, severity)` (scores 100), `bugReport(variant)` — 14 named broken variants, `cart('10x2, 5.50x3')`, `cartOf(n)` |

Deliberately broken payloads do not need a builder: `… with raw body "{…}"` steps parse the text, and anything that is not valid JSON (`{"items":`) or is `null` is sent **verbatim**.

In-memory test data lives in `src/utils/`: `samples.js` (PNG / PDF / UTF-8 names / exact 5 MiB boundaries for uploads), `jwtTools.js` (broken JWTs crafted from a genuine one), `webhookSign.js` (`t=<unix>,v1=hmac_sha256` signatures), `generator.js`.

---

## Assertions (`src/assertions/`)

| Function | Checks |
|---|---|
| `items(body, path)` | `path` is a list (and returns it) |
| `assertEveryItem(body, path, field, { present })` | every item has / lacks `field` (own property, dotted path) |
| `assertEveryItemEquals(body, path, field, expected)` | every item's `field` renders as `expected` |
| `assertSorted(body, path, key, 'asc' \| 'desc')` | byte order, like the server's sort |
| `assertTotalPages(body)` | `total_pages == ceil(total / per_page)` |
| `assertErrorCode(body, code)` / `assertHasRequestId(body)` | the standard error envelope `{ success, error: { code, … }, request_id }` |
| `header(res, name)` / `link(res, rel)` | header lookup; RFC 8288 `Link` relation URL |

`src/utils/jsonPath.js` underlies them: `getPath(body, 'messages.0.subject')` never throws; `hasPath(body, 'access_token')` is true only for a real own property — so "is absent" is a structural check, not a substring match.

Failure messages that echo a body use `show()` (scrubbed JSON); everything else is scrubbed by the step wrapper anyway — see [Allure Reporting](Allure-Reporting#secret-scrubbing).

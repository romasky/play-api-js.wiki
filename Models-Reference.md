# Models Reference

Models live in `src/models/`. They are split into **request builders** (what you send) and **response assertions** (contracts you check on what comes back).

---

## Request Models

### `createUserReq.js`

Used for POST `/users/create`, PUT `/users/update/:id`, and PATCH `/users/patch/:id`.

```js
const { createUserReq, profileReq, contactsReq, addressReq, employmentReq, settingsReq } = require('./createUserReq');

// Minimal — only required fields
const body = createUserReq({
  email: 'user@example.com',
  username: 'johndoe',
  password: 'Pass_secret123!1',
  profile: profileReq({ firstName: 'John', lastName: 'Doe' }),
});

// Full — with all optional sub-objects
const body = createUserReq({
  email, username, password,
  profile: profileReq({ firstName, lastName, gender: 'male', bio: 'QA engineer', interests: ['coding'] }),
  contacts: contactsReq({ phone: '+12345678901', telegram: '@john' }),
  address: addressReq({ country: 'US', city: 'San Francisco', zipCode: '94105' }),
  employment: employmentReq({ status: 'employed', company: 'Acme', position: 'QA Lead' }),
  settings: settingsReq({ language: 'en', theme: 'dark', notificationsEnabled: true }),
});
```

**Key behavior:** `JSON.parse(JSON.stringify(fields))` strips `undefined` values. Passing `{ firstName: undefined }` to `profileReq` produces `{}` — that field is not sent.

### Sub-builder parameter names

`profileReq` accepts camelCase names and maps them to snake_case JSON keys:

| Parameter | JSON field |
|---|---|
| `firstName` | `first_name` |
| `lastName` | `last_name` |
| `middleName` | `middle_name` |
| `dateOfBirth` | `date_of_birth` |
| `avatarUrl` | `avatar_url` |

Same pattern applies in `addressReq` (`zipCode` → `zip_code`), `employmentReq` (`startDate` → `start_date`), and `settingsReq` (`notificationsEnabled` → `notifications_enabled`, etc.).

---

### `loginReq.js`

```js
const loginReq = require('./loginReq');
const body = loginReq({ email: 'user@example.com', password: 'Pass_secret123!1' });
// → { email: '...', password: '...' }
```

---

### `createMailboxReq.js`

```js
const createMailboxReq = require('./createMailboxReq');

createMailboxReq({})                                    // → {}  (random local part, default domain)
createMailboxReq({ domain: 'temp.play-qa.com' })        // → { domain: 'temp.play-qa.com' }
createMailboxReq({ localPart: 'mytestbox' })            // → { local_part: 'mytestbox' }
```

---

### `sendMessageReq.js`

```js
const sendMessageReq = require('./sendMessageReq');
const body = sendMessageReq({
  from: 'sender@example.com',
  subject: 'Hello',
  body: 'Plain text body',
  htmlBody: '<p>HTML body</p>',  // optional; maps to html_body
});
```

---

## Response Assertions

Response models encode a **response-shape contract** and export only `assert*` functions (getters are private). Steps call them directly; generic field checks go through `src/utils/jsonPath.js` instead.

### `userResponse.js`

```js
const userResponse = require('./userResponse');
userResponse.assertCoreFields(res);   // throws listing any of id / email / username / profile / metadata that is missing
```

### `loginResponse.js`

```js
const loginResponse = require('./loginResponse');
loginResponse.assertSuccessful(res);  // success === true AND access_token, user_id, email, username, expires_at present
```

### `usersListResponse.js`

```js
const usersList = require('./usersListResponse');
usersList.assertNotEmpty(res);                          // users[] is a non-empty array
usersList.assertItemsHaveNoField(res, 'access_token');  // no list item exposes the field (own-property check)
```

### `mailboxResponse.js`

```js
const mailboxResponse = require('./mailboxResponse');
mailboxResponse.assertListItemsHaveNoFullBody(res);
// every messages[] item has body_preview and none of body / html_body / headers
// (a substring check cannot express this — "body_preview" contains "body")
```

### `errorResponse.js`

Standard envelope: `{ success, error: { code, message, details, field, validation }, timestamp, request_id }`

```js
const errorResponse = require('./errorResponse');
errorResponse.assertCode(res, 'VALIDATION_ERROR');  // res.data.error.code
errorResponse.assertHasRequestId(res);              // non-empty res.data.request_id
```

> `GET /auth/basic` does **not** use this envelope (`{ error: "Unauthorized", message }`) — assert its fields with the generic `Assert field … equals …` step.

---

## `utils/jsonPath.js`

Not a model, but the foundation of every typed body check:

```js
const { getPath, hasPath } = require('../utils/jsonPath');
getPath(body, 'metadata.role');      // 'user' | undefined — never throws
getPath(body, 'messages.0.subject'); // array index segments work
hasPath(body, 'profile.bio');        // true only if every segment is an OWN property (Object.hasOwn)
hasPath(body, 'access_token');       // false → the field is genuinely absent, not merely null
```

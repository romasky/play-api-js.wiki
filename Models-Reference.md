# Models Reference

Models live in `src/models/`. They are split into **request builders** (what you send) and **response accessors** (what you read back).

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
  profile: profileReq({ firstName, lastName, gender: 'male', bio: 'QA engineer' }),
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

## Response Accessors

Response models do not transform or validate — they are typed accessors over `res.data`.

### `userResponse.js`

```js
const user = require('./userResponse');

user.getId(res)           // res.data.id
user.getEmail(res)        // res.data.email
user.getUsername(res)     // res.data.username
user.getAccessToken(res)  // res.data.access_token  (only on 201 create response)
user.getProfile(res)      // res.data.profile object
user.getMetadata(res)     // res.data.metadata object
user.assertNoPassword(res)     // throws if 'password' appears in body
user.assertNoAccessToken(res)  // throws if 'access_token' appears in body
```

### `loginResponse.js`

```js
const login = require('./loginResponse');

login.getAccessToken(res)  // res.data.access_token
login.getUserId(res)       // res.data.user_id
login.getEmail(res)        // res.data.email
login.getUsername(res)     // res.data.username
login.getExpiresAt(res)    // res.data.expires_at
```

### `mailboxResponse.js`

```js
const mb = require('./mailboxResponse');

// Mailbox fields
mb.getToken(res)          // res.data.token
mb.getEmailAddress(res)   // res.data.email_address
mb.getDomain(res)         // res.data.domain
mb.getMailboxId(res)      // res.data.id
mb.getExpiresAt(res)      // res.data.expires_at

// Message list fields
mb.getMessages(res)       // res.data.messages array
mb.getCount(res)          // res.data.count

// Single message fields
mb.getMessageId(res)      // res.data.id
mb.getFrom(res)           // res.data.from
mb.getSubject(res)        // res.data.subject
mb.getBody(res)           // res.data.body
mb.getHtmlBody(res)       // res.data.html_body
mb.getBodyPreview(res)    // res.data.body_preview
```

### `usersListResponse.js`

```js
const list = require('./usersListResponse');

list.getUsers(res)       // res.data.users array
list.getPage(res)        // res.data.page
list.getPerPage(res)     // res.data.per_page
list.getTotalPages(res)  // res.data.total_pages
list.assertNotEmpty(res) // throws if users array is empty
```

### `errorResponse.js`

```js
const err = require('./errorResponse');

err.getCode(res)        // res.data.error.code
err.getMessage(res)     // res.data.error.message
err.getDetails(res)     // res.data.error.details
err.getField(res)       // res.data.error.field
err.getValidation(res)  // res.data.error.validation array
err.getRequestId(res)   // res.data.request_id
err.assertCode(res, 'VALIDATION_ERROR')  // throws if code doesn't match
```

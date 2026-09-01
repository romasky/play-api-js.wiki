# Comparison: JS vs Java

This page documents the key differences between **play-api-js** (this project) and [play-api-java](https://github.com/romasky/play-api-java).

---

## Stack Mapping

| Java | JavaScript | Notes |
|---|---|---|
| Maven | npm / package.json | Dependency management |
| JUnit 5 Platform Suite | `@cucumber/cucumber` CLI | Test runner |
| Cucumber 7 (`cucumber-java`) | `@cucumber/cucumber` ^10 | BDD engine |
| Rest Assured 5 | `axios` ^1.6 | HTTP client |
| Jackson (`ObjectMapper`) | `JSON.parse / JSON.stringify` | No serialization library needed |
| Lombok `@Builder @Data` | Factory functions | Request model builders |
| `@JsonInclude(NON_NULL)` | `JSON.parse(JSON.stringify(obj))` | Strips undefined/null fields |
| Allure Cucumber7 JVM | `allure-cucumberjs` ^3 | Report formatter |
| AspectJ `@Step` | `step(name, fn)` + awaited `attachment()` from `allure-js-commons` | One sub-step per HTTP call |
| PropertyHandler | `dotenv` + `process.env` | Config loading |
| `mvn allure:report` (Java CLI) | `allure generate` (pure JS CLI, no Java needed) | Report generation |
| `ScenarioContext.java` | `scenarioContext.js` | Shared state module |
| Typed DTOs (`CreateUserResp`, `ErrorResp`, …) + `Convert … to X` steps | `utils/jsonPath` + generic `Assert field …` steps + `assert*` model helpers | JS keeps responses raw and asserts by dotted path |

---

## Key Behavioral Differences

### No Inheritance in Step Definitions
Cucumber-JS does not support step class inheritance. Java's `AccountsSteps extends BaseSteps` pattern becomes direct imports:

```js
// JS — each step file imports context directly
const ctx = require('../context/scenarioContext');
```

vs

```java
// Java — via inheritance
public class AccountsSteps extends BaseSteps { ... }
```

### Static Map vs Module Singleton
Java uses `static Map<String, Object>` on `ScenarioContext`. JS uses a module-level plain object — same effect since Node.js caches modules as singletons after the first `require()`.

### Thread Safety
Not needed in JS — `parallel: 1` means single-threaded execution. Java's framework is also single-threaded but the `static` maps would need synchronization in a parallel setup.

### Config Priority
Both frameworks give runtime environment variables priority over config files. In Java, this uses `systemVariablesPropertiesPriority=2 > configFilePropertiesPriority=1`. In JS, `process.env` is already merged — vars set in the shell before the process starts simply override `.env` values loaded by `dotenv`.

### Request Models
Java uses `@Builder` + `@JsonInclude(NON_NULL)` — unset fields are omitted from JSON automatically. JS uses `JSON.parse(JSON.stringify(obj))` which achieves the same result by removing `undefined` keys before serialization.

### HTTP Error Handling
Rest Assured never throws on HTTP errors — you always get a `Response` object. `axios` throws by default on non-2xx responses. The JS framework replicates Java behavior with `validateStatus: () => true`.

### Test Count
| | Java | JavaScript |
|---|---|---|
| Feature files | 17 | 18 |
| Scenarios (outlines expanded) | ~147 | 181 |
| Endpoints covered | 18 | 19 |

Both frameworks share the same scenario set (incl. `TokenSecurityTests`); the JS version additionally covers `GET /auth/basic` (`BasicAuthTests.feature`) and carries a few more boundary rows. Neither covers `POST /verify-recaptcha`.

### Step Phrasing
Java uses typed-DTO steps (`Convert create user response "resp" to CreateUserResp and save as "created"`, `Save field id from CreateUserResp "created" as "userId"`). JS uses generic, response-based steps (`Extract "id" from "createRes" and save as "userId"`, `Assert error code is "X" in response "Y"`). Do not port Java step names verbatim.

### Raw Authorization headers
Both have `… with raw auth header "…"` steps. In JS the value goes through axios, which trims surrounding whitespace, so `"Bearer "` is sent as `"Bearer"` — the server strips optional whitespace anyway (RFC 7230), so the outcome (`INVALID_TOKEN_FORMAT`) is identical.

---

## What Was Intentionally Preserved

1. **Gherkin scenario set** — the same scenarios and expected `error.code`s (step phrasing differs, see above)
2. **`_g` / `_l` context scoping** — same convention, same passthrough behavior
3. **Rate-limit pacing** as `Before` hooks, not retries
4. **Allure label hierarchy** — same Epic/Suite/SubSuite/Story structure
5. **`parallel: 1`** — same single-threaded constraint
6. **`bearerHeader()` helper** — prevents double-prefixing `"Bearer Bearer ..."`
7. **`categories.json`** — same failure category definitions

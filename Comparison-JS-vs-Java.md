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
| AspectJ `@Step` | `allure.step(name, fn)` | Step wrapping |
| PropertyHandler | `dotenv` + `process.env` | Config loading |
| `mvn allure:report` (Java CLI) | `allure generate` (pure JS CLI, no Java needed) | Report generation |
| `ScenarioContext.java` | `scenarioContext.js` | Shared state module |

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
| Feature files | 12 | 16 |
| Scenarios | ~124 | ~128 |
| Endpoints covered | 12 | 18 |

The JS version adds Basic Auth and reCAPTCHA coverage that the Java version doesn't have, plus additional mail service scenarios.

---

## What Was Intentionally Preserved

1. **Gherkin step vocabulary** — steps read identically between both frameworks
2. **`_g` / `_l` context scoping** — same convention, same passthrough behavior
3. **Rate-limit pacing** as `Before` hooks, not retries
4. **Allure label hierarchy** — same Epic/Suite/SubSuite/Story structure
5. **`parallel: 1`** — same single-threaded constraint
6. **`bearerHeader()` helper** — prevents double-prefixing `"Bearer Bearer ..."`
7. **`categories.json`** — same failure category definitions

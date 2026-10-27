# Comparison: JS vs Java vs Python

Three sibling projects test the same API. [play-api-python](https://github.com/romasky/play-api-python) is the reference for the whole-Swagger suite: play-api-js runs **the same 45 feature files verbatim**; [play-api-java](https://github.com/romasky/play-api-java) covers the same behaviour (same titles, inputs, status and `error.code`) with its own typed-DTO step vocabulary.

## Stack Mapping

| Concern | play-api-js | play-api-python | play-api-java |
|---|---|---|---|
| Runner | `@cucumber/cucumber` 10 | pytest-bdd | Cucumber-JVM |
| HTTP | axios (one `request()` in `src/http/client.js`) | httpx (`api/client.py`) | RestAssured (`RestHandler`) |
| Per-scenario state | Cucumber World (`this`) | function-scoped `ctx` fixture | `ScenarioContext` |
| Layers | steps → `src/services/<domain>` → client | steps → `services/<domain>` → client | steps → `<Domain>Service` → `RestHandler` |
| 2xx contracts | ajv JSON Schema registry `(method, path)` | strict pydantic models, same registry idea | Jackson DTOs + required-field checks |
| Rate limits | per-endpoint pacing in the client | per-endpoint pacing (`pacing.py`) | per-scenario sleeps (`AccountsSteps`) |
| Cleanup | `After` draining `world.cleanups` | `ctx.defer` | `@After` |
| Report | Allure 3 Awesome (pure JS CLI) | Allure 3 | Allure (Cucumber7 JVM) |
| Epic selection | `--tags "@allure.label.epic:X"` | `--epic X` | `cucumber.filter.tags` |

## Behavioural Notes

- **Step phrases.** JS and Python share phrasing; Python needed a `quoted()` parser so `"{x}"` cannot swallow quotes — Cucumber-JS's `{string}` already cannot, and it unescapes `\"` both in step text and in Examples cells.
- **Raw bodies.** All three send deliberately truncated JSON verbatim. In JS that needs care: axios re-stringifies a JSON-typed *string* body, so the client sends text as bytes.
- **Cloudflare 5xx pages.** Cloudflare substitutes its own 502/504 page only when the client's `Accept` is not JSON-first. httpx sends `*/*`; axios' default (`application/json, text/plain, */*`) gets the origin's JSON instead — so the JS client sends `Accept: */*`.
- **Content-Encoding.** axios strips the header when it decompresses; the JS client decodes itself to keep it.
- **Header whitespace.** axios (like httpx) trims header values, so a raw `"Bearer "` is sent as `"Bearer"` — the server answers `INVALID_TOKEN_FORMAT` either way.
- **Failed vs broken.** pytest reports assertion errors natively; in JS every check throws a plain `Error`, so a wrapper renames them `AssertionError` for Allure.

## Size

| | JS | Python | Java |
|---|---|---|---|
| Feature files | 45 | 45 | own set |
| Scenarios | 799 | 799 | see that repo |
| Spec operations called | 79 / 79 | 79 / 79 | see that repo |
| Serial run | ≈ 21–23 min | ≈ 21 min | — |
| CI wall time (6-job matrix) | ≈ 8 min | ≈ 8 min | — |

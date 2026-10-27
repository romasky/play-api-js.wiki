# play-api-js Wiki

Welcome to the **play-api-js** project wiki — the reference for the JavaScript API test automation framework for [play-qa.com](https://www.play-qa.com): **799 BDD scenarios in 45 feature files, calling all 79 operations of the Swagger spec.**

## Navigation

| Page | Description |
|---|---|
| [Project Overview](Project-Overview) | What is tested, and the design rules behind it |
| [Getting Started](Getting-Started) | Install, configure, run, dry-run, report |
| [Project Structure](Project-Structure) | Directory layout and what each module does |
| [Architecture](Architecture) | Steps → services → one HTTP client; the life of a request |
| [Scenario Context](Scenario-Context) | The per-scenario World: variables, `${key}` interpolation, cleanups, shared sessions |
| [Step Definitions Reference](Step-Definitions-Reference) | All 272 step phrases (generated from the code) |
| [Contracts, Builders & Assertions](Contracts-Builders-and-Assertions) | 2xx JSON Schemas, request builders, typed assertions |
| [Authorization Header Testing](Authorization-Header-Testing) | Bearer / raw / no-auth, 401 vs 403, optional-auth reads, JWT, admin |
| [Feature Files & Coverage](Feature-Files-and-Coverage) | All 45 feature files by epic, with scenario counts |
| [Tag Reference](Tag-Reference) | Execution, type and Allure label tags |
| [Rate Limiting & Pacing](Rate-Limiting-and-Pacing) | Per-endpoint pacing of the server's per-IP token buckets |
| [Allure Reporting](Allure-Reporting) | Report structure, failure categories, secret scrubbing, GitHub Pages |
| [CI/CD](CI-CD) | Lint → spec drift → 6-job epic matrix → report; spec tools |
| [Configuration Reference](Configuration-Reference) | `.env`, `cucumber.js`, `allurerc.mjs` |
| [Comparison: JS vs Java vs Python](Comparison-JS-vs-Java) | How the three sibling projects map onto each other |

---

## Quick Links

- 📊 [Latest Allure Report](https://romasky.github.io/play-api-js/latest/)
- 🔗 [GitHub Repository](https://github.com/romasky/play-api-js)
- 🌐 [play-qa.com](https://www.play-qa.com) · 📖 [Swagger UI](https://play-qa.com/swagger/index.html)
- ☕ [play-api-java](https://github.com/romasky/play-api-java) · 🐍 [play-api-python](https://github.com/romasky/play-api-python) (the reference for the whole-Swagger suite)

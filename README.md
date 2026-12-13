# Playwright QA portfolio

[![Playwright](https://github.com/shlomovyoav-dotcom/qa-playwright-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/shlomovyoav-dotcom/qa-playwright-portfolio/actions/workflows/ci.yml)

A **portfolio sample** of the billing-QA pattern I used at work — catalog of record vs what the customer sees, page objects, CI, API contracts — rewritten against two public demos so no employer code, accounts, or prices appear here. It is not a long-running production suite.

| Layer | Target | What it proves |
|---|---|---|
| E2E (POM) | [Sauce Demo](https://www.saucedemo.com) | Login, locked-out user, cart, checkout money-math |
| Catalog check | Sauce Demo inventory vs `src/data/catalog.ts` | Nightly “page vs system of record” pattern |
| API | [DummyJSON](https://dummyjson.com) | REST contract, status, JSON shape, money fields |
| Known bug | Sauce Demo `problem_user` | Sample bug report. The image 404 is documented, not used as a CI gate — it does not reproduce on every runner |
| Triage | Playwright JSON report | Groups failed and flaky tests by error signature and writes a bug-report skeleton per group; optional Claude summary |

Stack: Playwright Test, TypeScript, Page Object Model, GitHub Actions + GitLab CI, HTML + JUnit reports.

I am not the author of Sauce Demo or DummyJSON. Selectors use their public `data-test` hooks. Nothing here is copied from a private repository.

## Run locally

```bash
npm ci
npx playwright install chromium
npm test                 # e2e + api
npm run test:e2e
npm run test:api
npm run price-check      # scrape the live inventory, diff against the catalog
npm run triage           # group failures from the last run into bug-report skeletons
npm run triage -- --llm  # same, plus a two-sentence draft per group (needs ANTHROPIC_API_KEY)
npm run report           # open the last HTML report
```

Node 22+.

## Layout

```
src/pages/          Login, Inventory, Cart, Checkout — page objects
src/data/           Catalog of record + demo personas
src/fixtures.ts     Extends Playwright with those pages and a `loggedIn` fixture
tests/e2e/          UI journeys
tests/api/          REST checks
tools/price-check/  Standalone catalog vs storefront script (the Slack-alert pattern, minus Slack)
tools/triage/       Failure clustering + bug-report skeletons; the LLM step is optional and never gates CI
tests/unit/         Pure-logic tests for the triage clustering (no browser)
samples/            Bug report, Gherkin, working SQL, Postman collection
```

## What a reviewer should look at

1. `src/pages/` — locators live in one place; specs read like a journey.
2. `tests/e2e/checkout.spec.ts` — totals are *computed* from the catalog and tax rate, not copied from a screenshot.
3. `tests/e2e/problem-user.spec.ts` and `samples/bug-report.md` — the problem_user image defect, written up, and not allowed to flake the suite.
4. `tools/price-check/check-prices.ts` — exit 1 on mismatch; JSON report for CI.
5. `samples/` — how I write a bug, a Gherkin plan, a Mixpanel-style SQL check, and a Postman collection.
6. `tools/triage/cluster.ts` — volatile parts of an error (ids, paths, durations, selectors) are stripped so retries and sibling tests land in one group; `tests/unit/triage.spec.ts` pins that behaviour. CI uploads `triage.md` as an artifact on every run, green or red.

## Test strategy

- **What is covered:** login (valid, locked-out, empty), cart and checkout totals computed from `src/data/catalog.ts`, a catalog-vs-storefront check, and DummyJSON REST contracts (status, content type, JSON shape, 404, cart totals vs line items).
- **Why three Playwright projects** (`unit`, `e2e`, `api`): pure logic runs in milliseconds with no browser, API checks stay independent of UI flakiness, and each can be run alone (`npm run test:unit | test:e2e | test:api`).
- **Locators:** `data-test` hooks exposed through `testIdAttribute`, kept inside page objects.
- **On failure:** trace, screenshot and video are kept (`retain-on-failure`), CI retries twice, and `npm run triage` groups what is left.
- **Not covered, on purpose:** visual regression, accessibility, cross-browser, load. These are public demo targets, so I kept the scope to the money path.
- **Still learning:** SQL and API testing are the areas I am actively building. `samples/funnel-volume.sql` and the Postman collection are the current evidence.

## CI

- GitHub Actions: `.github/workflows/ci.yml` (Chromium, HTML report uploaded on every run). Latest on `main` should be green.
- GitLab CI: `.gitlab-ci.yml` (same jobs; this is the runner I used at work).

## Author

Yoav Shlomov · QA Engineer · Tel Aviv · [yoavshlomov.com](https://yoavshlomov.com)

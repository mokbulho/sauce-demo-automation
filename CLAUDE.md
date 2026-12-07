# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`opencart-playwright-automation` — a Playwright + TypeScript framework testing a local **OpenCart** install across three layers: web UI (Page Object Model), REST API (against `fakestoreapi.com`), and MySQL (`oc_customer` table, via direct queries). Despite the directory name (`sauce-demo-automation`), there is no Sauce Demo test content here.

> **`README.md` is stale and describes a different project** (a "TransPay Merchant Onboarding" framework referencing `tests/merchant`, `pages/merchant`, `config/` — none of which exist in this repo). Do not treat it as documentation for this codebase; it should be rewritten or removed.

## Commands

```powershell
npm run test:master       # tests tagged @master (default grep in playwright.config.ts)
npm run test:sanity       # @sanity
npm run test:regression   # @regression
npm run test:web          # @web (OpenCart UI only)
npm run test:api          # @api (fakestoreapi.com)
npm run test:e2e          # @e2e
npm run test:datadriven   # @datadriven
npm run test:master:headed   # @sanity, headed browser
npm run test:sanity:debug    # @sanity, Playwright inspector

npm run allure:generate   # build Allure HTML report from allure-results/
npm run allure:open       # open the generated Allure report
```

Run a single test or file directly with Playwright's own CLI (bypasses the tag grep):

```powershell
npx playwright test tests/web/valid-login.spec.ts
npx playwright test -g "Valid Login Flow"
```

To run a specific tag combination not covered by an npm script, pass `--grep` directly, e.g. `npx playwright test --grep "@db"`.

Docker: `docker-entrypoint.sh` maps a suite argument (`all|sanity|regression|web|api|master|e2e|datadriven`) to the matching `npm run test:*` script — use via `docker-compose run playwright-tests <suite>`.

CI: `.github/workflows/playwright.yml` runs on push/PR to `master` and via manual dispatch (choice of suite/browser/headless-or-headed), on `windows-latest`.

## Configuration

All environment-dependent values come from `.env` (see `.env.example`): `WEB_APP_URL`/`ADMIN_URL` (OpenCart storefront/admin), `APP_EMAIL`/`APP_PASSWORD` and `ADMIN_USERNAME`/`ADMIN_PASSWORD`, API base URL/test IDs, and DB connection vars for `utils/dbClient.ts`. Tests read these via `process.env.*` with inline fallback defaults (e.g. `process.env.WEB_APP_URL || 'http://localhost/opencart/upload/'`) — `.env` is optional for local runs against the default OpenCart path but required for anything else.

`playwright.config.ts` defaults `grep` to `/@master/` and runs `headless: false`; only the chromium project is currently active (firefox/webkit are commented out or unconfigured — check before assuming cross-browser coverage).

## Architecture

**Page Object Model, fixture-injected, no shared base class.** Every class under `pages/*.ts` takes a `Page` in its constructor and exposes action/assertion methods directly (see `pages/LoginPage.ts`, `pages/HomePage.ts`) — there's no `BasePage`, so don't assume one exists when adding a new page object. `fixtures/pageFixtures.ts` extends Playwright's `test` to auto-instantiate all page objects (including `homePage`, which also auto-navigates to `WEB_APP_URL`); web and DB-combining specs import `test`/`expect` from `../../fixtures/pageFixtures`, not `@playwright/test` directly.

**Tagging is the primary test-selection mechanism.** Tags live in the test title string itself (`test('... @master @sanity @web', ...)`), not in `test.describe` or Playwright's structured tag API — `@master @sanity @regression @web @api @db @e2e @datadriven` are all in active use. A new spec should carry whichever combination of these applies, since `npm run test:*` scripts and the custom reporter's tag matching (`CustomReporter.ts`, via `test.title.match(/@\w+/g)`) both depend on tags appearing in the title.

**API tests** (`tests/api/*.spec.ts`) hit `fakestoreapi.com` through `api/endpoints/routes.ts` (a `Routes` object of URL templates with `{placeholder}` tokens, e.g. `Routes.GET_PRODUCT_BY_ID.replace('{id}', ...)`) and validate payloads against JSON Schemas in `api/schemas/` via `api/schemas/validateSchema.ts` (ajv). Request bodies for POST/PUT are built with `utils/dataGenerator.ts`'s `RandomDataUtil` (faker-based payload generators), not hardcoded literals.

**DB tests** go through the single `executeQuery(sql, params?)` helper in `utils/dbClient.ts`, which opens a fresh `mysql2/promise` connection per call (no pooling) — fine for test-suite scale, don't repurpose it for anything performance-sensitive. The one cross-layer spec (`tests/db/customer-registration-e2e.spec.ts`) registers a customer through the UI, verifies it in OpenCart's Admin portal, then verifies the same row in `oc_customer` directly — this is the pattern to follow for any new UI+DB consistency test: generate the test data once, reuse it across all layers in one test with `test.step()` sections.

**Test data** comes from three places depending on need: static fixtures in `testdata/*.{json,csv,xlsx}` read through `utils/DataReader.ts`'s `DataProvider` (`readJson`/`readCsv`/`readExcel`), synthetic/unique data from `utils/dataGenerator.ts`'s `RandomDataUtil`, and simple hardcoded demo values in `utils/helper.ts`'s `Helper` class (e.g. `getLoginDetails()`) — the latter is inconsistent with the `.env`-driven approach elsewhere, so don't assume `Helper`'s values are environment-configurable.

**Reporting runs three reporters in parallel**, configured in `playwright.config.ts`: Playwright's built-in `list`/`html` (→ `reports/`) and `junit` (→ `reports/results.xml`), a bespoke `utils/CustomReporter.ts` (self-contained HTML dashboard with charts under `custom-report/`, timestamped per run, deriving tag/severity/duration breakdowns straight from `test.tags`/title matches — no external chart data file), and `allure-playwright` (→ `allure-results/`, turned into a report via `npm run allure:generate`).

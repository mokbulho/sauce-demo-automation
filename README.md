# opencart-playwright-automation

[![Playwright Tests](https://github.com/mokbulho/sauce-demo-automation/actions/workflows/playwright.yml/badge.svg)](https://github.com/mokbulho/sauce-demo-automation/actions/workflows/playwright.yml)

Playwright + TypeScript automation framework covering **OpenCart** web UI (Page Object Model), **REST API** (`fakestoreapi.com`), and **MySQL** database checks, with Allure and custom HTML reporting, plus Docker and GitHub Actions support.

> See [CLAUDE.md](CLAUDE.md) for architecture notes aimed at AI coding agents working in this repo.

## Structure

```
fixtures/           Custom Playwright fixtures — auto-instantiates all page objects
pages/              Page Object classes, one per OpenCart page (no shared base class)
tests/
  web/              OpenCart UI tests
  api/              REST API tests against fakestoreapi.com
  db/               Tests that cross UI/Admin/MySQL layers
api/
  endpoints/        Route templates (routes.ts)
  schemas/          JSON Schemas + ajv-based validateSchema.ts
utils/              dbClient (MySQL), DataReader, dataGenerator (faker), helper, CustomReporter
testdata/           Static JSON/CSV/XLSX fixtures
docs/               Framework walkthrough, Docker setup, Git/GitHub notes
prompts/            Original AI-agent prompts this framework was generated from (reference only)
```

## Setup

```powershell
npm install
npx playwright install --with-deps
Copy-Item .env.example .env
```

Fill in `.env` with your OpenCart instance's details. Key variables:

| Variable | Purpose |
|---|---|
| `WEB_APP_URL` | OpenCart storefront URL |
| `APP_EMAIL` / `APP_PASSWORD` | Storefront customer login used by web tests |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | OpenCart Admin login used by DB cross-check tests |
| `API_BASE_URL` | Defaults to `fakestoreapi.com` if unset (see `api/endpoints/routes.ts`) |
| `DB_HOST` / `DB_USER` / `DB_PASSWORD` / `DB_NAME` / `DB_PORT` | MySQL connection for `tests/db/*` |

Most tests fall back to sensible localhost defaults (e.g. `http://localhost/opencart/upload/`) if a variable is missing, so `.env` is only required for a non-default setup.

## Running tests

```powershell
npm run test:master       # tests tagged @master (the default grep in playwright.config.ts)
npm run test:sanity       # @sanity
npm run test:regression   # @regression
npm run test:web          # OpenCart UI only (@web)
npm run test:api          # fakestoreapi.com only (@api)
npm run test:e2e          # @e2e
npm run test:datadriven   # @datadriven
npm run test:master:headed   # @sanity, with a visible browser
npm run test:sanity:debug    # @sanity, Playwright inspector
```

Run a single file or test directly:

```powershell
npx playwright test tests/web/valid-login.spec.ts
npx playwright test -g "Valid Login Flow"
```

### Reports

```powershell
npm run allure:generate   # build Allure HTML report from allure-results/
npm run allure:open       # open it
```

Playwright's own `html`/`junit` reporters write to `reports/`, and a custom dashboard reporter (`utils/CustomReporter.ts`) writes a self-contained, timestamped HTML report to `custom-report/`.

## Docker

```powershell
docker compose run --rm playwright-tests <suite>
```

where `<suite>` is one of `all|sanity|regression|web|api|master|e2e|datadriven`. See [docs/docker_setup_and_commands.md](docs/docker_setup_and_commands.md) for the full setup, prerequisites, and volume layout.

## CI

`.github/workflows/playwright.yml` runs on push/PR to `master`, and can be triggered manually (Actions → Playwright Tests → Run workflow) with a choice of suite, browser, and headless/headed mode. Reports, the custom dashboard, and Allure results are uploaded as workflow artifacts.

## Further reading

- [docs/Framework-Step-By-Step.md](docs/Framework-Step-By-Step.md) — how this framework was built, field-by-field, including the exact config and conventions in use.
- [docs/git_github.md](docs/git_github.md) — Git/GitHub workflow notes for this repo.

# 2026-12-22 - feat/replicate-rubine-framework (eyegen-e2e-tests)

## Summary

EyeGen's Playwright E2E repository previously used an earlier version of the framework without environment-based worker configuration (`LOCAL_WORKERS`), `SINGLE_TAB` shared Chrome support, unified test execution reporting (`TestExecutionReport`), full step/failure/attachment extraction in `make-summary.mjs`, optional dashboard login gating (`Gate.tsx`), or the GitHub Actions remote execution workflow.

This PR replicates the full Playwright testing infrastructure, reporting pipeline, and dashboard UI/backend capabilities from Rubine (`rubine-e2e-tests`) into EyeGen (`eyegen-e2e-tests`), while preserving all EyeGen-specific tests, modules, authentication (`TENANT_EMAIL` / `TEST_TENANT_ID`), and local backend startup (`tools/backend.mjs`).

**n8n webhooks and server deploy configurations (Dockerfile, docker-compose, Caddyfile) are not included on purpose** per task scope.

## What changed

| File | Change |
|---|---|
| `playwright.config.ts` | Added `globalSetup`, `globalTeardown`, `LOCAL_WORKERS` worker configuration, `expect.timeout`, and `use` options (`launchOptions`, `channel`, `actionTimeout`, `navigationTimeout`, `trace`, `screenshot`, `video`). |
| `src/config.ts` | Added `SINGLE_TAB` environment flag. |
| `src/core/fixtures.ts` | Added `sharedTab` worker fixture, `page` fixture with `SINGLE_TAB` / `ownContext` routing and failure screenshot attachment, `splitKnownBugs` annotations, and `test.beforeAll` module guard. |
| `src/core/global-setup.ts` (new) | Added Playwright global setup entry point. |
| `src/core/global-teardown.ts` (new) | Added Playwright global teardown to close shared Chrome in `SINGLE_TAB` mode. |
| `src/core/shared-chrome.ts` (new) | Added `startSharedChrome`, `stopSharedChrome`, `sharedChromeEndpoint`, and `ensureSharedChrome` for `SINGLE_TAB` runs. |
| `src/core/known-bugs.ts` (new) | Added `KNOWN_BUG_ERRORS` and `splitKnownBugs` helper for EyeGen. |
| `.env.example` | Documented `BROWSER_CHANNEL`, `SINGLE_TAB`, `LOCAL_WORKERS`, and `MAX_FAILURES`. |
| `package.json` | Added `test:flow`, `test:scenarios`, `check:bugs`, and `check:perf` scripts. |
| `tools/run.mjs` | Added `--single-tab` CLI flag support. |
| `tools/make-summary.mjs` | Extracted `failure` (`message`, `stack`, `location`, `expected`, `received`), `steps`, `attachments`, `retries`, and `report_id` for all test cases. |
| `tools/decrypt-tenant.mjs` (new) | Added AES-256-GCM decryption helper for encrypted tenant passwords in GitHub Actions. |
| `.github/workflows/e2e-remote.yml` (new) | Added `workflow_dispatch` workflow adapted for `TENANT_EMAIL`, `TEST_TENANT_ID`, `DEPLOYED_API_URL`, summary/report artifact uploads, and `/api/report-upload`. |
| `dashboard/server/index.mjs` | Added `/api/login`, `/api/logout`, `/api/me`, and `/api/report-upload` with `AUTH_OPEN` enabled by default when `AUTH_USER` / `AUTH_PASS_HASH` are unset. |
| `dashboard/server/reports.mjs` | Increased retained reports (`KEEP`) from 2 to 10 and added `receiveReport` for `/api/report-upload`. |
| `dashboard/server/local-runner.mjs` | Increased `KEEP_RESULTS` to 10 and stripped auth/history env vars from child test runs. |
| `dashboard/server/hash-password.mjs` (new) | Added scrypt password hash generator for optional dashboard authentication. |
| `dashboard/src/types.ts` | Added `FailureDetail`, `ExecutionStep`, `TestAttachment`, and `retries`, `failure`, `steps`, `attachments` on `TestCase`. |
| `dashboard/src/components/TestExecutionReport.tsx` (new) | Added unified execution report component (summary, calculation comparison, failure analysis, execution steps, screenshots/video, and trace viewer). |
| `dashboard/src/components/CaseDetailPanel.tsx` | Integrated `TestExecutionReport` for executed tests while keeping `CalcInputs` and `PayloadText`. |
| `dashboard/src/components/CalcResult.tsx` | Updated retained report count message to 10 runs. |
| `dashboard/src/Gate.tsx` (new) | Added optional login gate that passes straight through when `/api/me` reports `auth: false`. |
| `dashboard/src/main.tsx` | Rendered `<Gate />` as root component. |
| `dashboard/src/App.tsx` | Added optional `onLogout` prop and sidebar `Sign out` button when auth is enabled. |

## Why

EyeGen's E2E repository lacked the unified test execution report UI, multi-worker local execution (`LOCAL_WORKERS`), `SINGLE_TAB` browser sharing, full failure/step/attachment metadata in `summary.json`, and the remote GitHub Actions workflow that Rubine already had. Replicating these brings both repositories to feature parity.

## How

**Environment-based workers**: `playwright.config.ts` reads `LOCAL_WORKERS` when `TARGET === 'local'` and defaults to `1` for deployed runs.

**Unified execution report**: `tools/make-summary.mjs` records `failure`, `steps`, `attachments`, `retries`, and `report_id` from Playwright's `results.json`, and `TestExecutionReport.tsx` renders them consistently for passed, failed, flaky, and skipped tests.

**Zero-friction local dashboard auth**: `dashboard/server/index.mjs` sets `AUTH_OPEN = !AUTH_USER && !AUTH_PASS_HASH`, so `npm run dashboard:local` opens directly on `127.0.0.1:8787` without a login prompt, while still supporting scrypt-hashed login if configured.

## Decisions made

**Kept `CalcInputs` in `CaseDetailPanel.tsx`.** Rubine's `CaseDetailPanel.tsx` omitted `<CalcInputs />` when `TestExecutionReport` was added; EyeGen keeps both so testers can still edit calculation inputs and re-run single calculation cases from the panel.

## Bugs found while testing (already there before, not fixed here)

**1. `dashboard` smoke performance budget exceeded.** In `tests/perf/speed.api.spec.ts` (`dashboard answers within 3000 ms`), the median of 3 local calls was `6348 ms` (budget `<= 3000 ms`).

## Test plan

**Automated tests (16 passing, 1 failing on pre-existing perf budget):**
- [x] `npm run typecheck`: `tsc --noEmit` passed with exit code 0.
- [x] `dashboard`: `npm run build` (`tsc --noEmit && vite build`) passed with exit code 0.
- [x] `npm run test:smoke` + `node tools/make-summary.mjs`: 16 passed, 1 failed (`dashboard answers within 3000 ms`); verified `reports/summary.json` includes `failure`, `attachments`, and `report_id`.
- [x] `LOCAL_WORKERS=2 npx playwright test tests/accounts/accounts.api.spec.ts tests/settings/settings.api.spec.ts`: 5 passed across 2 workers in `13.9s`.

**Manual checks (local):**
- [x] Started `dashboard/server/index.mjs` on port `8799` and verified `/healthz`, `/api/me`, `/api/tenant`, `/api/history`, `/api/cases?suite=smoke`, and `/api/calc-inputs` all returned HTTP 200.
- [ ] GitHub Actions `e2e-remote.yml` live run - not triggered locally; requires repository secrets (`TENANT_EMAIL`, `TENANT_PASSWORD`, `TENANT_ENC_KEY`, `REPORT_UPLOAD_KEY`) and vars (`DEPLOYED_API_URL`, `TEST_TENANT_ID`).

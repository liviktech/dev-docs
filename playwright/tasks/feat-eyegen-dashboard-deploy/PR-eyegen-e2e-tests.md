# 2026-12-28 - eyegen-dashboard-deploy (eyegen-e2e-tests)

## Summary

The Eyegen test dashboard only ran on a developer's own computer. There was nothing to deploy it, so it could not be used from the company server. This PR adds the Docker files to deploy the dashboard on the server so that it runs the Playwright tests itself (API and browser tests) against the deployed Eyegen app, with no GitHub Actions and no n8n in the path. It uses the same approach already used for the Rubine dashboard. Only the deploy files are new. I checked that the compose file is valid with dummy values, but I could not build the image here (Docker was not running on this machine) and it has not been run on the server yet.

**Removing the GitHub workflow (`.github/workflows/e2e-remote.yml`) and any change to test or dashboard code are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `dashboard/Dockerfile` (new) | Builds one image with the dashboard page, the dashboard server, the tests, Node and Chromium. |
| `dashboard/docker-compose.yml` (new) | Runs the image as `eyegen-dashboard`, with the settings from `.env`, a volume for run history and reports, and the network Caddy uses. |
| `dashboard/.env.example` (new) | Lists every setting the server `.env` needs, with short comments. |
| `dashboard/Caddyfile.snippet` (new) | The block to add to the server's Caddyfile to give the dashboard a web address. |
| `dashboard/DEPLOY.md` (new) | Short step by step guide for deploying on the server. |
| `.dockerignore` (new) | Keeps secrets, sign-in state, reports and `node_modules` out of the image. |
| `dashboard/server/*`, `dashboard/src/*`, `src/*`, `tests/*`, `tools/*` | no real change |

## Why

The dashboard already knows how to run the tests on the machine it lives on (that is how it works on a developer computer). What was missing was a way to package it with the tests and a browser and run it on the server. Running there avoids GitHub-hosted runner minutes and artifact storage costs. The easy part was the dashboard itself, because it already has the run, history and report code. The real work was the image (Chromium and its system libraries must be inside it) and the settings the deployed run needs.

## How

**One image for dashboard and tests**: the build context is the repo root, not the dashboard folder, because the dashboard server runs `tools/run.mjs` from the repo root and needs the tests next to it. The first stage builds the React page. The second stage installs the test dependencies and Chromium (`npx playwright install --with-deps chromium`), copies the repo, and adds the built page.

**Settings come from `.env`**: the compose file passes `TARGET=deployed`, `DEPLOYED_API_URL`, `FRONTEND_URL`, `TEST_TENANT_ID`, `TENANT_EMAIL` and `TENANT_PASSWORD` into the container. The existing code already reads these. The dashboard's own login uses `AUTH_USER`, `AUTH_PASS_HASH` and `SESSION_SECRET`. All of these are required, so a missing value stops `docker compose up` with a clear message.

**State survives rebuilds**: only `/app/.state` (run history, saved Playwright reports, the tenant chosen in the dashboard) is a named volume. Everything else is rebuilt on each run.

**Safe container settings**: the process runs as the non-root `node` user, with all Linux capabilities dropped, `no-new-privileges`, a 3 GB memory limit, `init: true` to clean up Chromium processes and `ipc: host` so Chromium has enough shared memory.

## Decisions made

**Fixed compose project name `eyegen-e2e`.** The Rubine dashboard also has its compose file in a folder called `dashboard`, so without a name Docker would give both the same project name and one `docker compose up` could replace the other's container. With the name set, the container is `eyegen-dashboard` and the volume is `eyegen-e2e_eyegen-state`.

**`FRONTEND_URL` is required.** Eyegen has browser tests in `tests/ui`. When the target is deployed, they open `FRONTEND_URL`, and the default is `localhost:5175`, which does not exist on the server. I made it required so the `all` run does not fail every browser test silently.

**`SINGLE_TAB` is off and the shared Chrome is headless.** `SINGLE_TAB` starts a visible Chrome as a separate process, which cannot work on a server with no screen. This was the cause of the "Shared Chrome did not open its debugging port" failure when the same setting was first tried on the Rubine dashboard.

**Chromium is installed with Playwright's own command on a plain Node image.** I did not use Playwright's ready made base image, because its tag has to match the Playwright version (`1.64.0`) exactly. Installing it from the project's own lockfile cannot get out of step.

**The GitHub workflow is left in place.** The deploy does not use it, but removing it is a separate decision for after the server run is proven.

## Notes

- The tests sign in as one test company and create data in it when the "Read-only" switch in the dashboard is off. That is expected for the `all` run.
- A free backend host may sleep when idle, so the first call can take about a minute. Run again if sign-in times out.
- `.env` is never committed. `dashboard/.env.example` only has empty settings.
- The new files use LF line endings, the same as the repo's `.gitattributes` (`* text=auto eol=lf`).

## Next steps

- Deploy on the server with `dashboard/DEPLOY.md`, then run `smoke` and the `all` suite and note any failures.
- Once the server run is proven, decide whether to remove `.github/workflows/e2e-remote.yml`.

## Test plan

**Automated tests (no automated tests added, this PR has no test or app code changes):**
- [x] `docker compose config` in `dashboard/` with dummy values for every setting: the file is valid, the project name is `eyegen-e2e` and every setting is passed through.
- [ ] `docker build -f dashboard/Dockerfile .`: not run, Docker was not running on this machine. The server build is the first real check.

**Manual checks (server):**
- [ ] `docker compose up -d --build` finishes and `docker logs eyegen-dashboard` shows "dashboard at http://localhost:8787": not done yet.
- [ ] `docker ps` shows both `rubine-dashboard` and `eyegen-dashboard` running: not done yet.
- [ ] Login to the dashboard through the Caddy address, run `smoke`, then `all` with "Read-only" off: not done yet.

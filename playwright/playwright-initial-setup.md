# Playwright Initial Setup

How to set up the Rubine Glass automated tests, run them, and read the results.

## 1. What is Playwright?

- Playwright is a tool that **opens a real browser and uses the app like a person**: it logs in, clicks buttons, fills forms and checks the screen.
- It also calls the backend API directly and checks the responses.
- Each check is called a **test**. You write it once and run it any time, so nobody clicks through the app by hand.

**How it helps in development**

- Finds broken screens and APIs before the customer does.
- Tells you if your change broke something else (regression).
- Saves hours of manual testing before every release.
- When a test fails it gives a **screenshot, video and trace** of what went wrong.

**How to use it well**

- Run only the module you changed while developing. Run everything before raising a PR or releasing.
- Run it after each deployment to the dev site.
- When a test fails, open the report first. Read the error and the screenshot before changing any code.
- Use a **dedicated test company**, never real data. The tests create enquiries, invoices, stock and so on.
- Never run against production without `READ_ONLY=true`. In that mode only reading tests run and every write is blocked.

## 2. Before you start

- Install **Node.js 20+** (22 LTS recommended) and **Git**.
- On Windows, if PowerShell blocks `npm` or `npx` scripts, run once:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

- Ask an admin for a test login. An admin creates it with `npm run tenant:create`.

## 3. Setup steps

### Step 1. Clone the repo

```powershell
git clone https://github.com/liviktech/rubine-e2e-tests.git
cd rubine-e2e-tests
```

### Step 2. Run the setup

```powershell
npm run setup
```

It installs the packages, installs the test browser (Chromium), and asks a few questions to create the `.env` file. If `.env` already exists, it is kept as it is.

### Step 3. Choose where the tests run

The setup asks: **Deployed dev site** or **Local servers**.

| Choice | Meaning |
| --- | --- |
| `deployed` | Tests the dev site on Vercel. Nothing to start. This is the default. |
| `local` | Tests your own machine (frontend `http://localhost:5173`, backend `http://localhost:5100/api/v1`). Playwright starts the backend and frontend for you. |

**Extra requirements for `local` mode:**
- Both `rubine-toughened-glass-frontend` and `rubine-toughened-glass-backend` must be cloned next to this repo (or set `FRONTEND_DIR` and `BACKEND_DIR` in `.env`).
- Both projects must already have `npm install` run, their own `.env` files configured, and your local **PostgreSQL database + migrations** running.
- Ports `5173` and `5100` must be free before starting Playwright.

To change it later, edit `.env`: `TARGET=local` or `TARGET=deployed`.

### Step 4. Set the test login in `.env`

```
TENANT_MOBILENUMBER=<10-digit mobile number>
TENANT_PASSWORD=<password>
```

- The app logs in with the **mobile number**, not a username.
- Every test signs in as this user, so all test data stays inside this one test company.
- You can fill it during setup or edit `.env` afterwards. `.env` is private and never committed.

**Optional `.env` settings** (see `.env.example` for all options):
- `TENANT_B_MOBILENUMBER` / `TENANT_B_PASSWORD` — second test company admin for `tests/security` tenant-isolation checks (skipped if empty).
- `TEST_COMPANY_ID`, `SUPERADMIN_MOBILENUMBER`, `SUPERADMIN_PASSWORD` — used by admins for `npm run tenant:create` and `npm run cleanup`.
- `READ_ONLY=true` — blocks every write request (safe for production).
- `BROWSER_CHANNEL=chrome` (or `msedge`) — use installed Chrome/Edge instead of Playwright's Chromium.
- `SINGLE_TAB=true` — run all browser tests sequentially in one visible tab.

### Step 5. Run the tests

| What | Command |
| --- | --- |
| Interactive menu (pick any suite) | `npm start` |
| Everything, in one go | `npx playwright test` |
| Safe read-only check (no writes) | `npm run test:readonly` |
| Fast smoke / login / API checks | `npm run test:smoke`, `npm run test:login`, `npm run test:api`, `npm run test:endpoints` |
| One module (example: Sales, UI tests only) | `npx playwright test "sales.*ui\.spec" --project=e2e` |
| One whole folder (example: all Sales tests) | `npx playwright test tests/sales` |
| All UI (screen) tests | `npm run test:ui` |
| Visual test runner (Playwright UI mode) | `npm run watch` |
| Watch the browser while it runs | add `--headed`, for example `npx playwright test --headed` |

How the module command works: the text in quotes is matched against the test file names. `sales.*ui\.spec` means "files with `sales` in the path and ending in `ui.spec`". Change `sales` to another module name to run that one.

**Good to know**

- Modules switched **off** in `modules.json` are **skipped** (shown as "skipped", not failed). To run one, turn it on in `modules.json`.
- Runs on the deployed site share one limit of 300 requests per 15 minutes per IP. If you see "waiting N sec to retry", the test is waiting for that limit to reset. It is not a failure.
- `npm run test:ui` clears the previous report folder before it starts.

### Step 6. See the result

```powershell
npm run report
# or: npx playwright show-report
```

The report opens in your browser. It lists every test as passed, failed or skipped. Click a failed test to see the error, screenshot, video and trace. Press `Ctrl+C` in the terminal to close the report.

A short text summary is also written to `reports/summary.md` after each run.

Each run replaces the previous report.

## 4. Run from VS Code (no commands)

1. Install the extension **Playwright Test for VS Code** (publisher: Microsoft).
2. Open the `rubine-e2e-tests` folder in VS Code.
3. Click the **Testing** icon (the flask) in the left bar. The tests appear in a tree.
4. In the Playwright section at the bottom of that panel, make sure the **`e2e`** project is ticked.
5. Click the **play** button next to a test, a file, a folder, or at the top to run everything.
6. Tick **Show browser** in the same panel to watch the browser while the test runs.

**See the result**

- A green tick or red cross appears next to each test.
- Click a failed test to see the error. The failing line is also marked in the code.
- The **Test Results** tab at the bottom shows the full log.
- Tick **Show trace viewer** before a run to get a step-by-step replay of the test.

## 5. Dashboard (run the tests from a web page)

The dashboard lists every test case with its input and expected output, runs a group of tests with one click, and shows the result, actual output and history. It runs on your own machine and needs no n8n or GitHub.

**Before you start:** finish sections 3 (steps 1 to 4) first. The dashboard uses the same `.env` file.

**What to set in `.env`** (in the `rubine-e2e-tests` folder):

```
TARGET=deployed
TENANT_MOBILENUMBER=<10-digit mobile number>
TENANT_PASSWORD=<password>
```

- `TARGET`: `deployed` tests the dev site, `local` tests your own servers.
- `TENANT_MOBILENUMBER` and `TENANT_PASSWORD`: the test company the dashboard runs against. You can also change them later inside the dashboard (click the **Env** badge).
- Leave `N8N_BASE_URL` empty. Empty means the dashboard runs the tests on your machine.

**Start it.** Run this in the **`rubine-e2e-tests` folder** (the main folder, where `.env` is). Do not run it inside the `dashboard` folder, it will say `Missing script`.

```powershell
npm run dashboard:local
```

Open **http://localhost:8787** in your browser. The first start takes a few minutes because it installs and builds the page. Later starts are quick. Press `Ctrl+C` in the terminal to stop it.

**Using it**

1. Pick a group in the left menu (Overview, Smoke, Sales, Expenses and so on).
2. The cases of that group are listed first, 20 per page. Use the search box to find one.
3. Click **Run Tests**. Turn **Read-only** on to run only the tests that read data. It is off by default.
4. When the run ends, each case shows the actual output. Failed cases show what came back, and skipped cases show the reason.
5. Download the result as CSV or JSON from the same page.

**After you pull new code**, rebuild the page once. Note the extra `--`:

```powershell
npm run dashboard:local -- --rebuild
```

**If the port is busy**, use another one:

```powershell
$env:PORT=8788; npm run dashboard:local
```

## 6. Swagger API Explorer (Interactive API Testing)

To browse and run backend APIs interactively in a local Swagger UI (`http://localhost:4010`):

1. If `TARGET=local`, make sure your local backend is already running first (unlike Playwright tests, the API Explorer does not auto-start it).
2. Sync real IDs and sample payloads from your connected database:

```powershell
npm run api:sync-examples
```

3. Start the Swagger UI:

```powershell
npm run api:explorer
```

Inside the Swagger UI you can test single endpoints with **Execute**, run one module with its **▶** button in the sidebar, or run all endpoints with **▶ Run All** (use **⟳ Reload spec** after re-running `api:sync-examples`).

## 7. Troubleshooting

- **`Missing script: "dashboard:local"`:** you are inside the `dashboard` folder. Run `cd ..` to the `rubine-e2e-tests` folder and try again.
- **Dashboard shows old screens after a pull:** run `npm run dashboard:local -- --rebuild` from the `rubine-e2e-tests` folder.

- **Login fails after changing `TARGET` or `TENANT_MOBILENUMBER`:** Delete the `.auth/` folder and re-run so a fresh session is created.
- **Port `5100` or `5173` already in use (`TARGET=local`):** Stop any already-running local backend/frontend servers before running `npx playwright test`.
- **Rate limit on `deployed`:** Messages like `waiting N sec to retry` are normal — the test pauses automatically until the 300 req / 15 min IP limit resets.
- **PowerShell blocks `npm` scripts:** Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` in PowerShell.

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

- Install **Node.js** (LTS) and **Git**.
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
| `local` | Tests your own machine (frontend `http://localhost:5173`). The tests start the backend and frontend for you. Both projects must be next to this repo. |

To change it later, edit `.env`: `TARGET=local` or `TARGET=deployed`.

### Step 4. Set the test login in `.env`

```
TENANT_MOBILENUMBER=<10-digit mobile number>
TENANT_PASSWORD=<password>
```

- The app logs in with the **mobile number**, not a username.
- Every test signs in as this user, so all test data stays inside this one test company.
- You can fill it during setup or edit `.env` afterwards. `.env` is private and never committed.

### Step 5. Run the tests

| What | Command |
| --- | --- |
| Everything, in one go | `npx playwright test` |
| One module (example: Sales, UI tests only) | `npx playwright test "sales.*ui\.spec" --project=e2e` |
| One whole folder (example: all Sales tests) | `npx playwright test tests/sales` |
| All UI (screen) tests | `npm run test:ui` |
| Watch the browser while it runs | add `--headed`, for example `npx playwright test --headed` |

How the module command works: the text in quotes is matched against the test file names. `sales.*ui\.spec` means "files with `sales` in the path and ending in `ui.spec`". Change `sales` to another module name to run that one.

**Good to know**

- Modules switched **off** in `modules.json` are **skipped** (shown as "skipped", not failed). To run one, turn it on in `modules.json`.
- Runs on the deployed site share one limit of 300 requests per 15 minutes per IP. If you see "waiting N sec to retry", the test is waiting for that limit to reset. It is not a failure.
- `npm run test:ui` clears the previous report folder before it starts.

### Step 6. See the result

```powershell
npx playwright show-report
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

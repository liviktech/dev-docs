# 2026-12-09 - practice-retry-limit (admin)

## Summary

Admins had no way to limit how often a student can retry a practice test. This PR adds a third tab, "Practice tests", to the Exams area, right after Instructions. It shows one card for SAT and one for ACT, where an admin sets the maximum number of retries or turns the limit off. The other two tabs work as before. This is covered by tests, type check and the full test run. I did not open the screen in a browser.

## What changed

| File | Change |
|---|---|
| `src/features/practice-settings/` (new) | The page, one card per exam, the API calls, the query hooks, the types, and a test file. |
| `src/features/practice-settings/schemas/practice-settings.schemas.ts` (new) | The response types and `parseRetryLimit`, which accepts only whole numbers from 1 to 100. |
| `src/features/exams/components/exams-section-tabs.tsx` | Adds the "Practice tests" tab after Instructions. |
| `src/routes/routes.tsx` | Adds the route `/exams/practice-tests`. |

## Why

The product wants the retry cap to be an admin setting, not a fixed number in code. The Exams area already has tabs for exams and instructions, so the setting went there as a tab, as asked.

## How

**The page**: a short note explains how the limit works, then a card for each exam. Each card has a "No limit" checkbox and a number field. The Save button is off until the value changes and the number is valid.

**Validation**: the field only accepts a whole number from 1 to 100, the same range the backend allows. A bad value shows a message under the field and the Save button stays off.

**After saving**: the saved list replaces the cached one, so the card and its text ("up to 10 times") update at once. A success toast shows, and an error toast shows if the backend refuses.

## Decisions made

**It is a tab under Exams, not a new menu item.** This is how it was asked for.

**The tab has its own address.** Refresh and the back button keep you on the same tab, like the other two.

**The note on the page says retries from the Tests tab shortcut are not counted.** That is how the backend works today (see `PR-backend.md`), so the page says it instead of hiding it.

## Notes

- Needs the backend PR deployed first, with migration 0029 applied.
- The first time, both exams show "No limit" because nothing has been saved yet.

## Test plan

**Automated tests (152 passing across 26 files):**
- [x] `src/features/practice-settings/pages/practice-tests-page.test.tsx` "shows each exam and saves a new limit": both cards show, turning off "No limit" and typing 10 sends `PUT /admin/practice-settings/retry-limits/sat` with `{ maxRetries: 10 }`.
- [x] `src/features/practice-settings/pages/practice-tests-page.test.tsx` "blocks a number outside 1 to 100": typing 0 shows the message and turns Save off.
- [x] `src/features/practice-settings/pages/practice-tests-page.test.tsx` "parseRetryLimit": accepts 10 and 100, rejects empty, 0, 101, -1, 2.5 and text.
- [x] `npm run typecheck`: clean.
- [x] `npx vitest run`: all 152 tests pass.
- [x] `npm run lint`: no warnings from the new files. The warnings that exist are in older files.

**Manual checks (local):**
- [ ] Not run: I did not open the tab in a browser against a running backend. The page test covers the form and the request.

# 2026-12-09 - practice-retry-limit (mobile)

## Summary

After finishing a practice test, "Retry incorrect" had no limit. The backend now has a per-exam retry limit that an admin sets (see `PR-backend.md`). This PR makes the result screen use it: the retry now names the test it came from, the screen shows how many retries are left, and when none are left the button is off and says "Retry limit reached". When the admin has not set a limit, nothing new shows. This is covered by Jest tests and the type check. I did not run it on an emulator or a device.

**The Tests tab, hub and study-plan "Retry incorrect" shortcuts are not changed on purpose** - see "Decisions made". They are not counted against the limit yet.

## What changed

| File | Change |
|---|---|
| `src/services/practice-api.ts` | Adds the `RetryStatus` type and `retry` on `PracticeSession`, and `retryOfSessionId` on `StartSessionInput`. |
| `src/app/practice/result/[sessionId].tsx` | "Retry incorrect" sends the current session id. Shows a note with the retries left, and turns the button into a disabled "Retry limit reached" when `canRetry` is false. |
| `src/hooks/use-practice.ts` | After a session starts, the other cached sessions are refreshed so the old result screen shows the new count. Adds `SESSIONS_KEY`. |
| `__tests__/setup/fixtures.ts` | The practice session fixture gets the new `retry` field. |
| `__tests__/screens/practice/practice-screens.test.tsx` | Updates the retry call check and adds a test for the retry limit note and the disabled button. |

## Why

The limit is only useful if the app tells the backend which test a retry belongs to, and tells the student when they have run out. Without that, a student would only see an error message after pressing the button.

## How

**Which test a retry belongs to**: the result screen passes its own session id as `retryOfSessionId`. The backend works out the chain and the count from it.

**What the student sees**: with a limit, a line such as "1 of 10 retries left for this practice test". When none are left, the line says "You have used all 10 retries for this practice test." and the button is off. With no limit, the line is not shown.

**Fresh count after a retry**: starting a retry makes the backend count go up, so the cached result of the source test is refreshed. Going back to it shows the new number.

**Kept the same on purpose**: the answer screen, the review list, and the "Retry incorrect" button text when retries are left.

## Decisions made

**The Tests tab, hub and study-plan retry shortcuts are not changed.** They retry mistakes from all tests, not one test, so they have no source session to send. They still work as before and do not count against the limit. The backend PR lists this as an open decision.

**The button is shown but off at the limit, instead of hidden.** The student can see why they cannot retry, and the line below explains it.

## Notes

- Needs the backend PR deployed first. An older backend does not send `retry`, and the result screen would then fail on `session.retry.canRetry`. Deploy the backend before releasing the app.
- If a retry is refused by the server anyway (for example the limit was lowered while the screen was open), the existing error message under the buttons shows the server text.

## Test plan

**Automated tests (201 passing across 31 suites):**
- [x] `__tests__/screens/practice/practice-screens.test.tsx` "displays score summary, toggles answer review, and launches retry incorrect session": the retry call now includes `retryOfSessionId: 'sess-1'`.
- [x] `__tests__/screens/practice/practice-screens.test.tsx` "shows how many retries are left and disables retry when the limit is reached": shows "1 of 10 retries left" with the button on, then the used-up message with "Retry limit reached" off.
- [x] `npx tsc --noEmit`: clean.
- [x] `npx expo lint`: no output with problems.
- [x] `npx jest`: all 201 tests pass.

**Manual checks (local):**
- [ ] Not run: I did not run the app on an emulator or device against a backend with a limit set. The Jest tests cover the screen with mocked replies.
- [ ] Not run: the shortcut cards on the Tests tab after the limit is reached (they are not counted, see above).

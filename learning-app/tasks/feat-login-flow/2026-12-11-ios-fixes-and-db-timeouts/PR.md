# 2026-12-11 - ios-fixes-and-db-timeouts

## Summary
On the live app, asking for a login code or a parent invite code could hang for about 22 seconds and then fail. The backend now puts time limits on every database transaction and handles dropped connections better, and the mobile app gets a set of screen fixes (onboarding errors, login cursor, Skip button, exam header spacing, profile header, credits card and a new font). The automated checks pass and the new database limits were confirmed against the Neon database, but the failing live requests have not been re-tested after the fix.

**Keeping the server always running is not included on purpose**, see "Next steps" below. It would not fix a stuck database lock by itself.

## What changed

### learning-app (mobile, branch `feat/login-flow`)
| File | Change |
|---|---|
| `src/app/(onboarding)/academic.tsx` | When Continue is tapped with a field missing, the first error also shows as a message at the top of the screen. Before, it could be off screen |
| `src/components/auth/auth-field.tsx` | The text input is shorter, so the cursor is no longer much taller than the text |
| `src/components/onboarding/onboarding-shell.tsx` | The Skip button is darker (dark text on a grey pill) |
| `src/components/practice/question-header.tsx` | Smaller gaps and a smaller section heading, so the question and options get more room |
| `src/components/mock-exam/exam-runner.tsx` | Less padding around the exam header |
| `src/services/api-client.ts` | A request that times out is now always reported as a timeout, not as a network error |
| `src/app/(tabs)/profile.tsx` | Uses the new profile header, and adjusts the photo collapse for the iOS top inset |
| `src/components/profile/profile-header.tsx` (new) | Profile page header. On iOS it floats over the page with a back button to Hub, on Android it is a title bar |
| `src/components/ui/tab-scroll-screen.tsx` | Adds a floating `overlay` slot, and moves tab headers closer to the status bar |
| `src/components/profile/profile-hero-photo.tsx` | The fade under the photo now follows the theme background colour |
| `src/app/(tabs)/hub.tsx` | The credits card always shows (0 while loading or if the request fails), including on the loading and error screens |
| `src/constants/theme.ts` | Font changed from Inter to Google Sans, and the light background is now pure white |
| `src/components/themed-text.tsx` | Comment updated for the new font |
| `src/global.css` | Web display font changed to Google Sans |
| `package.json`, `yarn.lock` | Adds the Google Sans and Outfit font packages, removes Inter |
| `__tests__/screens/onboarding/onboarding-screens.test.tsx` | Checks the new error message on step 2 |
| `__tests__/screens/profile/profile-screen.test.tsx` | Checks the back button and Edit profile |
| `__tests__/setup/jest.setup.ts` | Adds more animation mocks |
| `__tests__/utils/formatters.test.ts` | Expects the Google Sans font names |

### learning-app-backend (commits `68e99bf` and `9ef8a1f`, already on `main`)
| File | Change |
|---|---|
| `src/database/database.service.ts` | Each transaction sets its own limits (statement 10s, lock wait 5s, idle 15s). If `BEGIN` fails, it retries once on another connection |
| `src/database/database.module.ts` | On Vercel, idle connections close after 5s and the function waits for that before pausing |
| `src/modules/mail/mail.service.ts` | Email connections are not reused on Vercel |
| `src/modules/credits/repositories/credit-awards.repository.ts` | Adds a non-waiting lock, and an idle limit on the transaction that holds it |
| `src/modules/credits/services/credit-awards.service.ts` | An award run is skipped if another one is already running |
| `src/modules/credits/services/credits.service.ts` | A failed award run is logged and no longer stops the credits screens from loading |
| `package.json`, `package-lock.json` | Adds `@vercel/functions` |

## Why
The live logs showed `POST /auth/request-otp` and `POST /student/parent-invites` failing with a 500 after about 22 seconds. For the invite, the log showed "Query read timeout" while locking the user's row. The most likely cause is an earlier transaction that was cut off (for example when Vercel paused the function) and kept the lock. The database never cancelled the waiting query, because Neon's connection pooler ignores the timeout sent when connecting.

The mobile changes come from testing the TestFlight and Android builds, where several screens were hard to use.

## How
**Limits inside the transaction**: The timeouts are sent with `BEGIN` using `SET LOCAL`, which works through the pooler. An abandoned transaction is now closed by the database after 15 seconds and frees its locks.

**One retry on a dead connection**: Nothing has run yet if `BEGIN` fails, so it is safe to try again on a new connection.

**Error shown on top**: Step 2 reuses the app's existing toast, so the message is visible wherever the page is scrolled to.

## Decisions made
**Timeouts per transaction, not per connection.** The connection setting was already there and was being ignored by the pooler.

**Fixed values for the new limits.** They are written in `database.service.ts` and do not read `DB_STATEMENT_TIMEOUT_MS`. If that variable is changed, this value must be changed too.

## Bugs found while testing (already there before, not fixed here)
**1. Queries outside a transaction still have no time limit on the database side.** The pooler ignores the connection setting, so only the app's own 11 second limit applies and the query can keep running on the database.

## Notes
- The local `.env` of the mobile app has been switched between `localhost:3000` and the live address. A release build needs the live `https` address.
- When using a local backend with the Android emulator, run `adb reverse tcp:3000 tcp:3000`.
- Mobile changes reach TestFlight users only after a new build or an over-the-air update.

## Next steps
- Confirm Vercel has deployed `9ef8a1f`, then test the login code and parent invite after the app has been idle for a few minutes.
- If the server still goes idle too often, add an uptime ping on `/api/v1/health/ready` or move the backend to an always-on host.
- Check whether the Outfit font package is needed.

PR links: `<mobile PR link>`, `<backend PR link>`

## Test plan
**Automated tests (474 passing):**
- [x] Mobile `jest`: 32 suites, 203 tests passed
- [x] Mobile type check and lint: passed
- [x] Backend unit tests: 271 passed
- [x] Backend type check: passed
- [ ] Backend lint: the type-aware linter crashed on this Windows machine
- [ ] Backend integration tests: not run

**Manual checks (local):**
- [x] Ran a transaction through the built `DatabaseService` against Neon, and the database reported the limits as 10s, 5s and 15s
- [ ] Login code and parent invite on the live server after the fix: not tested yet
- [ ] Mobile screen changes on an iPhone: not tested, needs a new iOS build

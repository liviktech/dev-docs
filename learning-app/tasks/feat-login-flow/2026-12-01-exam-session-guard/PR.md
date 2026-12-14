# 2026-12-01 - exam-session-guard

## Summary
Before this change, a timed mock exam had no proper handling for leaving it. Back just navigated away, closing or killing the app was not recorded, the server did not record why an attempt ended, and on Android and web most confirmation dialogs did not show at all. This PR keeps a running exam alive and visible across the app (Android header badge, iOS Live Activity, a Tests tab badge), records why every attempt ended and every time the app was left mid exam, and adds an in-app dialog system for Android and web. It also adds a score celebration on the exam result screen and a tabbed Profile screen. Verified with the full mobile Jest suite (111 passing) and clean type checks on both repos.

**Ending the exam automatically when the app is backgrounded is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

### learning-app (mobile, branch `feat/login-flow`)
| File | Change |
|---|---|
| `src/utils/exam-session.ts` (new) | One shared store for the running timed exam (id, name, server deadline, section label, `leftAt`). Saved in SecureStore so a killed app still knows about it on the next launch. |
| `src/components/mock-exam/exam-session-guard.tsx` (new) | Mounted once in the root layout. On return to the app it reports the absence to the server, refreshes the deadline, and shows "Time is up" or "Exam submitted" if the attempt ended. Android Back that would close the app asks "Exit Prepify?" and submits with `USER_CONFIRMED_EXIT` on OK. One app-wide timer asks the server when the deadline passes. |
| `src/components/mock-exam/active-exam-badge.tsx` (new) | Android only: small yellow pill at the top of every screen with the time left. Tapping it offers "Resume Exam?". Hidden on the exam screen itself. |
| `src/utils/exam-live-activity.ts`, `src/widgets/exam-live-activity.tsx` (new) | iOS Live Activity (Dynamic Island and Lock Screen) counting down to the server deadline, through `expo-widgets`. Does nothing on Android, web, or builds without the widget. |
| `app.json`, `package.json`, `yarn.lock` | Add `expo-widgets` and its config plugin (widget bundle id and app group). |
| `src/hooks/use-exam-runner.ts` | Leaving the exam screen now asks "Leave Exam?" via `usePreventRemove`. Leaving keeps the exam running. Submitting happens exactly once, waits for in-flight answer saves first, and sends a reason. On time up it asks the server instead of submitting locally. Remembers the open question so Resume lands on it. |
| `src/services/mock-exam-api.ts` | `submitExam` sends `{ reason }`. New `reportInterruption` call. |
| `src/hooks/use-mock-exam.ts` | Submit mutation takes a reason. `useFinishing` exported. |
| `src/utils/dialog.ts`, `src/components/ui/dialog-host.tsx` (new) | `showDialog`, a drop in for `Alert.alert`. iOS keeps the native alert, Android and web use an in-app dialog (the native Android one was not appearing, and web has none). |
| `src/utils/confirm-action.ts`, `src/hooks/use-logout.ts`, `use-delete-account.ts`, `use-export-data.ts`, `src/app/add-child.tsx`, `parent-requests.tsx`, `(tabs)/plan.tsx`, `practice/[sessionId].tsx`, `src/components/plan/plan-item-row.tsx`, `profile/onboarding-details.tsx` | Switched from `Alert.alert` / `window.confirm` to `showDialog` / `confirmAction`. |
| `src/app/_layout.tsx` | Mounts `ExamSessionGuard`, `ActiveExamBadge` and `DialogHost`. |
| `src/hooks/use-pending-tests.ts` (new), `src/components/app-tabs.tsx`, `app-tabs.web.tsx` | Tests tab badge with the number of started but unfinished tests (hidden at zero, "99+" cap), in Prepify yellow. |
| `src/app/mock-exams/result/[attemptId].tsx` | Party popper animation before the score is shown: full above 80%, a smaller one from 50% to 80%, none below 50%. Plays once per attempt per app session. Adds the Exams back bar. |
| `src/components/ui/rive-overlay.tsx` | New `minimal` variant, `onComplete` callback, plays once and unmounts, with a safety timeout. |
| `src/components/practice/exams-back-bar.tsx` (new), `src/app/practice/result/[sessionId].tsx` | Back bar and Android Back on result screens go to Exams with `navigate`, so the finished test is never shown again. |
| `src/app/mock-exams/[attemptId].tsx`, `mock-exams/index.tsx` | Wire in the new runner behaviour and session state. |
| `src/components/mock-exam/question-palette.tsx`, `exam-timer.tsx` | Current question is a larger yellow dot (answered and marked still visible), more room so it is not clipped. Timer styling tweaks. |
| `src/components/ui/segmented-tabs.tsx` (new), `src/components/profile/progress-overview.tsx` (new), `src/app/(tabs)/profile.tsx` | Profile now has "Progress" and "Onboarding Details" tabs in a liquid glass segmented control. Progress shows personal milestones (streak, practice average, best mock, days to exam). |
| `src/components/auth/role-switch.tsx` | Uses the new segmented tabs. |
| `src/app/(onboarding)/welcome.tsx` | Confetti plays once per app session, not on every remount. |
| `src/components/ui/icon-button.tsx`, `tab-scroll-screen.tsx` | no real change (line endings) |
| `__tests__/components/dialog-host.test.tsx`, `exam-session-ui.test.tsx` (new), `__tests__/screens/*`, `__tests__/setup/jest.setup.ts` | New tests for the dialog host and exam session UI, existing screen tests updated for the new dialogs and mocks. |

### learning-app-backend (branch `feat/parent-login`)
| File | Change |
|---|---|
| `src/database/migrations/0021_mock-exam-submit-reason.sql` (new) | Adds `assessment_attempts.submit_reason` (checked list of reasons, NULL for older rows) and the append-only `assessment_attempt_interruptions` table. |
| `src/modules/mock-exams/schemas/mock-exam-request.schemas.ts` | `submitRequestSchema` (optional body, defaults to `MANUAL_FINISH`) and `interruptionRequestSchema` (`kind`, optional `leftAt`). |
| `src/modules/mock-exams/dto/mock-exam.dto.ts` | New DTO types and `SubmitReason`. |
| `src/modules/mock-exams/mock-exams.controller.ts` | Submit accepts the optional reason. New `POST /student/mock-exams/attempts/:attemptId/interruptions`. |
| `src/modules/mock-exams/mock-exams.service.ts` | Passes the reason through. `MANUAL_FINISH` when the last section is finished, `TIME_EXPIRED` when `settle` closes an expired attempt. New `reportInterruption` that logs only and returns the settled attempt. |
| `src/modules/mock-exams/repositories/mock-exams.repository.ts` | `finishAttempt` writes `submit_reason`. New `recordInterruption`. |

## Why
Students could leave a timed exam with no warning, lose track of a running timer, and we had no record of how an attempt ended or whether the app was left during it. Android users also could not see several confirmations (logout, delete account, submit exam) because the native dialog was not appearing.

## How
**The server owns the clock**: the app never decides that time is up. When the deadline passes, the app just asks the server for the attempt, the server closes it as `TIME_EXPIRED` (or opens the next section), and the screen follows.
**One shared session**: the running exam lives in one small store saved in SecureStore. The runner, the guard, the Android badge, the iOS Live Activity and the relaunch check all read it, so they always agree.
**Leaving the screen vs leaving the app**: leaving the exam screen asks "Leave Exam?" and the exam keeps running. Leaving the app (Home, app switcher, being killed) cannot be intercepted, so the time is saved and reported to `/interruptions` when the app comes back. Android Back that would close the app is the one exit we can catch, and it asks before submitting.
**Submit once**: a ref guard plus server side row lock and idempotency mean button, timer and exit confirmation firing together still submit only once, and the first reason is kept. Pending answer saves are awaited first.
**Backwards compatible API**: the submit body is optional, so older app builds keep working and are recorded as `MANUAL_FINISH`.

## Decisions made
**Backgrounding logs, it does not end the exam.** We considered auto submitting when the app goes to the background, but phone calls, notifications and the OS killing the app would end exams unfairly. The interruption is stored with `ended_attempt = false` and the server deadline still applies. `INTERRUPTED_SESSION_POLICY` is allowed in the DB check and the type so a stricter policy can be switched on later without a migration.
**Client `leftAt` is information only.** It is stored but never used to add or remove time.
**iOS keeps the native alert.** Only Android and web use the in-app dialog host.
**Live Activity on iOS, header badge on Android.** Each platform gets the pattern users expect there.

## Bugs found while testing (already there before, not fixed here)
**1. Native `Alert.alert` not showing on Android in this app.** Confirmations like logout silently did nothing. Worked around here by routing all dialogs through `showDialog`. The root cause was not tracked down.
**2. Physical Android device cannot reach the local API.** `EXPO_PUBLIC_API_URL` points at `localhost`, which on a real phone is the phone itself, so login fails with "network error". Fix locally with `adb reverse tcp:3000 tcp:3000` or your PC's LAN IP. Not a code change.

## Notes
- Run migration `0021_mock-exam-submit-reason.sql` before deploying the backend.
- The Live Activity needs a development build on iOS 16.2+ with Live Activities allowed. Expo Go and Android do nothing, by design.
- Adding `expo-widgets` changes native config, so a new dev build / prebuild is needed.
- The two repos are on different branches (`feat/login-flow` and `feat/parent-login`). Merge the backend first. The app sends a body the old backend would reject (strict schema on an endpoint that had none) and calls `/interruptions`, which does not exist yet there.
- The doc comment on `reportInterruption` in `src/services/mock-exam-api.ts` and the comment next to it in the endpoint list still say the server "ends it" / "submits the attempt". That is out of date, it only logs. Worth fixing before merge.
- The `EXIT_APP_MESSAGE` wording ("your active exam will be ended automatically") only applies to the Android Back exit, which does submit. Correct as is.

## Next steps
- Backend tests for submit reasons and the interruptions endpoint.
- An admin or parent view of interruptions per attempt.
- Decide whether to turn on `INTERRUPTED_SESSION_POLICY` (auto end after a long absence).

## Test plan
**Automated tests (111 passing, mobile):**
- [x] `__tests__/components/dialog-host.test.tsx`: dialogs render, queue before mount, buttons fire. Pass.
- [x] `__tests__/components/exam-session-ui.test.tsx`: badge, Leave Exam and Exit Prepify flows. Pass.
- [x] `__tests__/screens/exams/mock-exam-screens.test.tsx`: submit once, reasons sent, result celebration. Pass.
- [x] Other screen suites (onboarding, practice, profile) updated for the new dialogs and tabs. Pass.
- [x] `tsc --noEmit` on mobile: clean.
- [x] `tsc --noEmit` on backend: clean.
- [ ] Backend unit / e2e tests for the new endpoint - none added in this PR.
- [ ] Lint - not run.

**Manual checks (local):**
- [ ] Start a timed exam, leave the screen, confirm the Android badge counts down and Resume returns to the same question.
- [ ] Background the app mid exam, return, confirm a row in `assessment_attempt_interruptions` and the exam still running.
- [ ] Kill the app mid exam, relaunch, confirm a `terminated` report and the session restored.
- [ ] Let time run out on a non exam screen, confirm "Time is up" and `submit_reason = TIME_EXPIRED`.
- [ ] Android Back on the root screen during an exam, OK, End Exam, confirm `USER_CONFIRMED_EXIT`.
- [ ] iOS Live Activity in a dev build - needs a device on iOS 16.2+.

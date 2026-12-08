# 2026-12-08 - exam-profile-feedback (mobile)

**Companion PR**: `learning-app-backend` - `<backend PR link>` (adds `PATCH /auth/me`). Merge and deploy the backend first, otherwise saving a name fails.

## Summary

This PR improves exam and practice screens, lets students edit their name, shows errors as toasts, and changes the invite code button so it only copies (no more share sheet). It also removes "Export my data" and clears a saved exam timer when the account changes. Automated tests, type check and lint pass, but nothing here was checked by hand on a device for this write up.

**Sharing an invite code from the app is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

**A new development build is needed** because `expo-clipboard` has native code. An older build will fail on the parent access and add child screens.

## What changed

| File | Change |
|---|---|
| `src/app/parent-requests.tsx`, `src/app/add-child.tsx` | "Copy / Share code" is now "Copy code" and only copies to the clipboard |
| `package.json`, `yarn.lock` | Adds `expo-clipboard` |
| `src/components/profile/name-editor.tsx` (new) | Name with an Edit button, on the Onboarding Details tab |
| `src/app/(tabs)/profile.tsx` | Shows the name editor |
| `src/hooks/use-onboarding.ts`, `src/services/auth-service.ts` | Save the new name and refresh the profile and home screens |
| `src/components/profile/privacy-actions.tsx` | Removes "Export my data" |
| `src/hooks/use-export-data.ts` (deleted) | No longer used. The export call in `auth-service.ts` is removed too |
| `src/services/auth-service.ts`, `src/hooks/use-email-auth.ts` | Clear the saved exam session on login, logout and account deletion |
| `src/components/mock-exam/exam-session-guard.tsx` | Does not bring the timer back if you logged out while it was loading |
| `src/app/_layout.tsx` | Adds the toast host and the gesture handler root it needs |
| `src/utils/toast.ts` (new) | Error and success toast helpers |
| `src/components/onboarding/onboarding-shell.tsx` | Save errors show as a toast and stay visible above the footer button |
| `src/app/(onboarding)/goals.tsx` | A past exam date shows an error and blocks Next |
| `src/hooks/use-exam-runner.ts`, `src/app/mock-exams/index.tsx`, `src/app/mock-exams/result/[attemptId].tsx` | Leaving an exam or its result goes back to the existing screen instead of stacking a new one. Back on the exam list goes to the Tests tab |
| `src/components/mock-exam/exam-runner.tsx`, `src/components/practice/question-header.tsx` | Section name shows as a heading when the exam has more than one section. Mark button uses the same star as practice |
| `src/app/practice/[sessionId].tsx`, `src/components/mock-exam/exam-runner.tsx` | Each new question starts at the top |
| `src/components/mock-exam/question-palette.tsx`, `src/components/ui/icon-button.tsx`, `src/constants/theme.ts` | Marked questions are now purple |
| `src/utils/exam-sections.ts` (new) | Section names and grouping. The exam review is now grouped by section |
| `src/utils/score-message.ts`, `src/components/practice/score-message-panel.tsx` (new) | A short coloured message under the score |
| `src/components/practice/result-summary.tsx`, `src/app/practice/result/[sessionId].tsx`, `src/app/mock-exams/result/[attemptId].tsx` | Show that message, compare with the previous result, and always show the percentage |
| `__tests__/` | Updated for the changes above, with new tests for score messages and section grouping |

## Why

Tapping "Copy / Share code" opened the share sheet when the user only wanted to copy. The other changes fix navigation that stacked screens, errors that could sit off screen, an exam timer that could carry over to another account, and result pages that gave a score with no feedback. Students also could not change their name.

## How

**Copy**: `Clipboard.setStringAsync` works on iOS, Android and web, so the separate web path is gone. If copying throws, a dialog shows the code so it can still be read.

**Score message**: above 80% is high, 50% to 80% is middle, below 50% is low. Falling out of the high band shows "A small setback", and climbing out of the low band shows "Great comeback!". The colour always follows the current score.

**Leaving an exam**: the leave guard is lifted first, then `router.dismissTo` returns to the exam list.

## Decisions made

**Copy only, no share.** The share sheet was removed for now, as requested. It can come back later as a separate button.

## Next steps

- Check on a real device after making a new development build.

## Test plan

**Automated tests (179 passing in 26 suites):**
- [x] `__tests__/screens/parent/parent-screens.test.tsx`: "Copy code" copies the invite code (covers the add child screen)
- [x] `__tests__/screens/profile/profile-screen.test.tsx`: name edit (error, success, cancel) and no export button
- [x] `__tests__/screens/exams/mock-exam-screens.test.tsx`: the close button returns to the exam list after confirming
- [x] `__tests__/services/auth-service.test.ts`: name update request, and logout clears the exam session
- [x] `__tests__/utils/score-message.test.ts`, `__tests__/utils/exam-sections.test.ts`: message bands and section grouping
- [x] Type check (`tsc --noEmit`) and `expo lint`: no errors

Jest also warned that a worker did not exit cleanly, which points to a test leaving a timer open. All tests still passed.

**Manual checks (local):**
- [ ] Tap "Copy code" on both screens and paste - not done, needs a new development build
- [ ] Leave a mock exam, view results and edit the name on a device - not done, covered only by the automated tests above

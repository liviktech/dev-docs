# 2026-12-08 - student-credits (mobile)

**Companion PR**: `learning-app-backend` - `<backend PR link>` (PR #42, `da7c7d5`, adds `GET /student/credits` and the credit rules). Deploy the backend and its `0028_credits.sql` migration first. If the app ships first, the Hub card stays hidden, Profile shows no credit number and the Credits screen says it could not load.

## Summary

Students had no way to see the credits they earn or how to earn more. This PR adds a Credits screen with the balance, the ways to earn, totals per rule and the full history, plus entry points on the Hub and Profile. Tests, type check and lint were run, but nothing was checked live on a device or against a running backend.

**The mock exam changes in the same commit (`11a2bf3`) are not covered by this document on purpose** - see "Notes" below. This document is about credits only.

## What changed

| File | Change |
|---|---|
| `src/app/credits.tsx` (new) | Credits screen: balance, ways to earn, earned by rule, history with paging, pull to refresh, and loading, error and empty states. |
| `src/services/credits-api.ts` (new) | Types and the `GET /student/credits?page=&pageSize=` call. |
| `src/hooks/use-credits.ts` (new) | `useCredits` hook that loads history 20 items at a time. |
| `src/components/credits/credits-balance-card.tsx` (new) | Hub card with the medal and balance, opens the Credits screen. |
| `src/components/credits/credit-row.tsx` (new) | One row used for ways to earn, rule totals and history. |
| `assets/images/credit-medal.png` (new) | Medal image for the Hub card. |
| `src/app/(tabs)/hub.tsx` | Shows the credits card (both the getting started and the normal Hub), and refreshes it on focus and pull to refresh. |
| `src/app/(tabs)/profile.tsx` | The "Last practice" number is replaced by a tappable "Credits" number. |
| `src/app/_layout.tsx` | Registers the `credits` screen (the removal of the exam badge in this file is not part of credits). |
| `src/components/ui/app-icon.tsx` | Adds the `chevron-right` icon. |
| `src/hooks/use-practice.ts`, `src/hooks/use-mock-exam.ts`, `src/components/mock-exam/exam-session-guard.tsx` | Refresh credits after a practice session or mock exam finishes (the other edits in the guard are not part of credits). |
| `__tests__/screens/credits/credits-screen.test.tsx` (new) | Tests for the Credits screen. |

## Why

Admins can now set up credit rules in the backend. The app needs to show students what they have earned and what they can do to earn more.

## How

**Server owns the rules**: rule names, points and descriptions all come from the API, so a new or changed rule shows up without an app update. The app does no credit maths.

**Staying fresh**: the Hub, Profile and Credits screens refetch when they come into view, and finishing practice or a mock exam marks the credits data as old.

**Cleared on sign out**: the query key starts with `student`, so it is cleared with the rest of the student's data.

## Decisions made

**Profile shows Credits instead of Last practice.** The summary row keeps its three slots, so the last practice score is no longer shown there.

**Hide instead of error on the Hub.** If the balance has not loaded, the Hub card is not shown. The Credits screen is where the error and "Try again" appear.

## Notes

- Commit `11a2bf3` also changes how closing a mock exam works (it now ends and submits the exam), removes the Android exam badge, the iOS Live Activity and `expo-widgets`, and changes `eas.json` and `package.json`. Reviewers of the whole commit should look at these too, and a new native build is needed because a native plugin was removed.
- **Newer UI polish for credits (icons on rows, balance card art, medal twinkle) is not included on purpose**, because it is still uncommitted in `credits.tsx`, `credit-row.tsx` and `credits-balance-card.tsx`.

## Next steps

- Check the Hub card, the Profile number and the Credits screen on iOS and Android against a backend that has active credit rules.
- Add tests for the Hub card and the Profile entry point.

## Test plan

**Automated tests (27 suites, 180 tests passing):**

These ran on the working folder, so they include the uncommitted UI polish and not only `11a2bf3`.

- [x] `__tests__/screens/credits/credits-screen.test.tsx`: shows the balance, rules and history from the server.
- [x] `__tests__/screens/credits/credits-screen.test.tsx`: explains when there are no rules or credits yet.
- [x] `__tests__/screens/credits/credits-screen.test.tsx`: offers to try again when loading fails.
- [x] `npx tsc --noEmit`: no errors.
- [x] `npm run lint`: no errors.

**Manual checks (local):**
- [ ] Open Credits from the Hub and from Profile - not run, no device or live backend was used.
- [ ] Finish a practice session and see the balance update - not run, the backend tests and this screen's tests do not cover the full flow together.

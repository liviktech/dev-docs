# 2026-12-12 - stats-range-practice-profile-fixes

## Summary
The Stats page loaded every incorrect answer a student ever gave, the practice timer restarted from the old time when a session was resumed, and a few screens had small visual problems (red border on the iOS Delete account button, no Student badge on the profile, credits card showing beside the hub loader). This PR adds a date range to the Incorrect list (default last 2 days, with a matching optional `from` and `to` on the backend), fixes the resumed practice timer, adds the question number row to practice, and cleans up the profile, hub and iOS button visuals. Checked with a TypeScript typecheck on both repos only, nothing was run on a device or simulator.

**The Edit profile freeze on the iOS simulator is not fixed on purpose** - see "Bugs found" below. It could not be reproduced on this machine (Windows, no iOS simulator), so nothing was changed for it.

**Custom start and end date pickers are not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

### learning-app (mobile)
| File | Change |
|---|---|
| `src/services/stats-api.ts` | `getReviewQuestions` takes an optional range (`from`, `to`) and sends it as query params. |
| `src/hooks/use-stats.ts` | `useReviewQuestions` takes an optional number of days. The date is worked out when the request is made, and the days value is part of the cache key. |
| `src/components/dashboard/question-lists.tsx` | Range chips on the Incorrect tab (Last 2 days, 7, 30, 90 days, All time). Default is last 2 days. Bookmarked is not filtered. |
| `src/app/practice/[sessionId].tsx` | Waits for a fresh copy of the session before starting the timer. Shows the question number row under the header. |
| `src/hooks/use-practice.ts` | Practice session query refetches every time the screen opens. |
| `src/components/mock-exam/question-palette.tsx` | Takes a small shared question type so practice can reuse it. `markedForReview` is now optional. Mock exam behaviour is the same. |
| `src/components/ui/primary-button.tsx` | The danger (red) border is only applied off iOS, so the iOS Delete account button has no red edge. Android and web look the same as before. |
| `src/app/(tabs)/profile.tsx` | "Student" chip next to the name, name slightly bigger (24pt), the separate Role column removed, tapping Subjects opens the Personal Details tab. |
| `src/app/(tabs)/hub.tsx` | The credits card is no longer shown beside the "Loading your hub" loader. It still shows in the error state. |

### learning-app-backend
| File | Change |
|---|---|
| `src/modules/stats/schemas/stats-request.schemas.ts` | New optional `from` and `to` ISO date-times on the questions query. |
| `src/modules/stats/stats.controller.ts` | API description mentions the new params. |
| `src/modules/stats/stats.service.ts` | Passes the range to the repository for both page mode and cursor mode. |
| `src/modules/stats/repositories/stats.repository.ts` | Review count, page and cursor queries filter on the answer time (Incorrect) or bookmark time (Bookmarked) when a range is given. New `ReviewRange` type. |

## Why
Over time the Incorrect list grows without limit, so the Stats page would get slow and long. Students mostly want to look at what they got wrong recently, and can widen the range when they want more. The practice timer showing the full time again after leaving and resuming was wrong and unfair to the student. The other changes came from review comments on how the screens looked.

## How
**Date range**: The app sends `from` (now minus the chosen number of days) to `GET /student/stats/questions`. The backend filters on the time of the latest answer, after picking the latest answer per question, so a question only shows if its latest answer was wrong and falls inside the range. The tab count follows the range because the count query uses the same filter. Calling the endpoint without `from` or `to` gives the same result as before.

**Practice timer**: The server already sends the correct seconds left. The app cached the session for 30 seconds and built the end time from that old number. Now the screen refetches on open and only starts the timer after that fresh copy arrives.

**Question numbers in practice**: The practice screen reuses the mock exam number row. A number is blue when answered, a yellow ring marks the current question, and tapping a number jumps to it.

**iOS border**: On iOS the button draws its own thin edge, and the red border colour was showing through as a faint red line. The red colour is now skipped on iOS.

## Decisions made
**Preset chips instead of date pickers.** The app has no date picker library, and adding one needs a new native build. Chips cover the common cases. A custom from and to can be added later on top of the same backend params.

**Range applies to Incorrect only.** Bookmarked is a saved list the student built on purpose, so it always shows in full.

**Completed and left text was removed from practice.** It was tried and then taken out on request. Only the question number row stays.

## Bugs found while testing (already there before, not fixed here)
**1. Edit profile can freeze the iOS simulator.** Not reproduced here. When the student has no photo, Edit profile opens the system photo picker straight away (`pickAvatar` in `src/hooks/use-avatar.ts`, with `allowsEditing: true`), and that picker is known to hang the iOS simulator, especially with an empty photo library. This is a guess and still needs checking on a simulator, with and without a photo set.

## Notes
- The practice screen now shows the loading screen for a moment on open because of the refetch.
- Tapping Subjects on the profile switches the tab but does not scroll to the Subjects block.
- The "Stats loading" behaviour was not changed: switching a chip shows "Loading…" in place of the list while the new range loads.

## Next steps
- Add custom from and to date pickers if wanted (needs a dev build).
- Check the Edit profile freeze on a simulator and, if it is the picker, turn off `allowsEditing` on iOS or crop inside the app.
- Add tests for the range params (see test plan).

## Test plan
**Automated tests (none added or run):**
- [x] `npx tsc --noEmit` in `learning-app`: passes
- [x] `npm run typecheck` in `learning-app-backend`: passes
- [ ] Lint, unit tests and backend integration tests: not run
- [ ] New tests for `from` and `to` on the stats questions endpoint and for the range chips: not written yet

**Manual checks (local):**
- [ ] Stats, Incorrect tab: default shows only the last 2 days, each chip reloads the list for that range - not checked on a device
- [ ] Resume a timed practice session after leaving: timer continues from the time left - not checked on a device
- [ ] iOS Delete account button has no red border, Android unchanged - not checked on a device
- [ ] Profile Student chip, hub loader without the credits card, practice question number row - not checked on a device

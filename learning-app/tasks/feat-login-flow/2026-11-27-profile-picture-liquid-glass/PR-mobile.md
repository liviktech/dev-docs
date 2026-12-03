# 2026-11-27 - profile-picture-liquid-glass (mobile)

## Summary

This PR (commit `cd08651`) adds a profile picture that users can pick, crop, upload, replace and remove. Logout now asks for confirmation. On iOS, buttons get a Liquid Glass look that keeps their own colors, and cards get a visible silver grey border. The exam buttons are smaller on both platforms. Login, signup and profile button sizes are unchanged.

Type check, lint and tests pass, and iOS and Android bundles export. **Nothing was checked on a device or simulator**, so the look, the photo picker and a real upload are unconfirmed.

**This PR needs the backend change** (migration `0020` and the `/auth/me/avatar` routes) to be deployed first.

## What changed

| File | Change |
|---|---|
| `src/components/ui/liquid-glass-button.tsx` (new) | One button surface. Native glass on iOS 26 and later, a styled version on older iOS, unchanged styles on Android and web. |
| `src/components/ui/primary-button.tsx` | Uses the glass surface. New `size="compact"` (44 high, fits the label). |
| `src/components/ui/pill-button.tsx`, `icon-button.tsx`, `choice-chip.tsx`, `text-button.tsx` | Use the glass surface. The `link` text button stays plain. |
| `src/components/ui/glass-pressable.tsx` | Tappable cards get a whiter glass, silver edge and shadow on iOS. |
| `src/constants/theme.ts` | New `IosCard` style (border, inner highlight, shadow). Empty on Android. |
| `src/components/dashboard/`, `parent/parent-card.tsx`, `parent/parent-access-row.tsx`, `plan/`, `practice/`, `profile/stat-tile.tsx`, `profile/onboarding-details.tsx`, `onboarding/choice-card.tsx` | Apply `IosCard` to cards and the default answer option border. |
| `src/components/mock-exam/mock-exam-list-card.tsx`, `src/app/mock-exams/result/[attemptId].tsx` | Compact exam buttons. The list card also gets `IosCard`. |
| `src/components/profile/profile-avatar.tsx` (new) | Shows the signed in user's picture, or their initial. |
| `src/components/profile/profile-picture-editor.tsx` (new) | Add or change, preview, save, cancel, remove, progress and errors. |
| `src/hooks/use-avatar.ts` (new), `src/services/avatar-api.ts` (new) | Photo picking and checks, upload with progress, remove. |
| `src/hooks/use-after-auth.ts`, `src/services/email-auth-api.ts` | The user type has `avatar`. The current user is refreshed after login when it is missing. |
| `src/hooks/use-logout.ts` | Asks for confirmation and ignores repeat taps. |
| `src/app/(tabs)/profile.tsx`, `src/app/parent/profile.tsx` | Picture editor. The student page also gets the glass Log out button and card border. |
| `src/app/(tabs)/hub.tsx`, `stats.tsx`, `src/app/(onboarding)/welcome.tsx`, `src/components/hub/getting-started-hub.tsx` | Show the picture. The getting started Hub also uses the glass button and card border. |
| `src/app/(auth)/verify-email.tsx`, `src/components/auth/`, `onboarding/onboarding-shell.tsx`, `parent/parent-screen.tsx`, `profile/onboarding-details.tsx` | Glass buttons. The login sheet has no fade in where native glass is used. |
| `src/components/parent/child-profile-section.tsx` | No real change (comment only). |
| `app.json`, `package.json`, `yarn.lock` | Adds `expo-image-picker` with the photo library permission text. Camera and microphone are off. |
| `__tests__/screens/profile/profile-picture.test.tsx` (new) | 5 tests for the picture and logout. |
| `__tests__/setup/jest.setup.ts`, `__tests__/hooks/hooks.test.tsx`, `profile-screen.test.tsx`, `parent-screens.test.tsx` | New mocks and the logout confirmation. |

## Why

The spec asked for profile picture management, a logout confirmation and an iOS Liquid Glass look. A follow up asked to keep button colors, make iOS card borders easier to see, and shrink the exam buttons without changing other screens.

## How

**Upload**: the app asks the API for a presigned upload, sends the file straight to S3, then confirms. The app holds no AWS keys.

**One source for the user**: every picture reads the shared current user query, so a change shows everywhere. Images are cached by their storage key, because the link changes over time.

**Fallback**: with no picture, or if it cannot load, the initial is shown and the user is refreshed once to get a new link.

**Button colors**: the button keeps its own background and border color, and the reflections sit on top. On iOS 26 the color is drawn at 90 percent over native glass.

**Card borders**: one shared style, applied after any inline border color. It is `null` on Android.

## Decisions made

**No blur library for older iOS.** Older iOS gets reflections, rim and shadows on the solid color, without live blur.

**Cards that are not tappable use styling, not native glass.** Native glass shows little over a white page and can fail to draw inside faded or animated views.

**A compact variant, not a smaller default.** Only the exam list and exam result screens use it.

**Not converted to glass.** Selection cards, list rows, checkboxes, the question number grid and a few small links stay as they were.

**Parents still see a child's initial.** Showing the child's picture would share it with another account.

## Notes

- A new native build is needed because `expo-image-picker` was added.
- `expo-doctor` flagged 9 packages with newer patch versions. They were not upgraded.
- One iOS export failed once with `spawn UNKNOWN` while building bytecode, and passed on retry.
- Test coverage thresholds were not run.

## Test plan

**Automated tests (all 94 passing in 18 suites):**
- [x] `__tests__/screens/profile/profile-picture.test.tsx`: preview and upload update the shared user, a failed upload keeps the photo and shows the message, an unsupported format is rejected, removal needs confirmation, logout asks once and runs once
- [x] `__tests__/hooks/hooks.test.tsx`, `__tests__/screens/profile/profile-screen.test.tsx`, `__tests__/screens/parent/parent-screens.test.tsx`: logout through the confirmation
- [x] Type check (`npx tsc --noEmit`): passes
- [x] `yarn lint`: passes
- [x] `npx expo export` for iOS and Android: both export

**Manual checks (local):**
- [ ] Button colors when normal, pressed and disabled, on iOS 26 and an older iOS - not run, no device
- [ ] Card borders on the Hub and other iOS pages - not run
- [ ] Android cards unchanged, and exam button size on small screens - not run
- [ ] Pick, crop, upload, replace and remove a real photo, and check it after a restart and a new login - not run

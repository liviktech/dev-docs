# 2026-12-10 - profile-badge-section-intro-and-hub (mobile)

## Summary

On the student Profile screen, the round avatar image showed a floating yellow pencil badge even though the screen already has an **Edit profile** pill button for updating or removing the profile photo. Additionally, switching to a new subject section mid-exam did not display that subject's instructions before its first question, the Hub screen placed `CreditsBalanceCard` below `GettingStartedHub` / `ParentAccessRow`, and Android Rive overlays used the default GPU renderer where some devices/emulators draw blank frames.

This PR removes the floating pencil badge from the profile avatar image (leaving **Edit profile** as the edit trigger), shows per-subject instructions once before entering a new subject during a mock exam, moves `CreditsBalanceCard` higher on the Hub screen, and configures Rive on Android to use the `Canvas` renderer. TypeScript (`tsc --noEmit`), ESLint on the modified profile files, and all `32` Jest suites (`202` tests) pass locally; live device/emulator UI checks were not run in this session.

## What changed

| File | Change |
|---|---|
| `src/components/profile/profile-hero-photo.tsx` | Removed the floating yellow `editBadge` button (`AppIcon` `"edit"`), `badgeStyle` animation, and `editLabel` / `editDisabled` / `onPressEdit` props while keeping full-screen photo preview on tap. |
| `src/components/profile/profile-picture-editor.tsx` | Stopped passing `editLabel`, `editDisabled`, and `onPressEdit` to `ProfileHeroPhoto`; **Edit profile** continues to open the photo picker or action sheet. |
| `src/hooks/use-section-intro.ts` (new) | Hook returning section instructions when entering a new subject after the first section with no answered questions yet (skipping repeated modules of the same subject). |
| `src/components/mock-exam/section-intro.tsx` (new) | Displays the upcoming subject's instruction blocks and a **Continue to section** button before showing that section's questions. |
| `src/components/mock-exam/exam-runner.tsx` | Renders `SectionIntro` when `useSectionIntro` returns instructions for the active section, hiding the question palette and navigation until dismissed. |
| `src/app/(tabs)/hub.tsx` | Moved `CreditsBalanceCard` above `GettingStartedHub` in the onboarding view and above `ParentAccessRow` in the main Hub view. |
| `src/components/ui/rive-overlay.tsx` | Configured `RiveRenderer.defaultRenderer(RiveRendererIOS.Rive, RiveRendererAndroid.Canvas)` on Android so `.riv` animations render reliably across Android devices and emulators. |
| `__tests__/components/profile-hero-photo.test.tsx`, `__tests__/screens/profile/profile-picture.test.tsx`, `__tests__/screens/exams/mock-exam-section-intro.test.tsx` (new) | Updated profile avatar tests to verify no edit badge is rendered on the image and **Edit profile** opens photo editing; added mock exam section intro test. |

## Why

Having both a pencil icon on the avatar image and an **Edit profile** button duplicated the same action and cluttered the photo. During mock exams, students also needed subject-level instructions surfaced right before transitioning to a new subject, credits surfaced higher on Hub, and reliable Rive rendering on Android.

## How

**Avatar editing cleanup**: Removed the sibling `Pressable` edit badge from `ProfileHeroPhoto` while leaving the image `Pressable` intact for full-screen preview. `ProfilePictureEditor` retains `showEditButton` on the student Profile tab, keeping all photo upload, crop, replace, and remove behavior wired to **Edit profile**.

**Mid-exam section intros**: `useSectionIntro` checks the previous section's `subjectName`, already-seen `section.id`s in component state, and whether any question in the new section already has a `selectedOptionId`. When a new subject has non-empty instructions from `useExamInstructions`, `ExamRunner` renders `SectionIntro` until the student taps **Continue to section**.

**Android Rive renderer**: At module load on Android, `rive-overlay.tsx` sets `RiveRendererAndroid.Canvas` so animated overlays avoid blank GPU surfaces.

## Decisions made

**Keep photo preview on image tap while removing the pencil badge.** Tapping the avatar itself still previews the picture full-screen, while editing stays explicitly on **Edit profile**.

## Notes

- Changes are currently uncommitted on `feat/login-flow`.
- Running Jest with `--watchAll=false` still exits after printing all results with the existing open-handle notice from prior suites.

## Test plan

**Automated tests (202 passing across 32 suites):**
- [x] `__tests__/components/profile-hero-photo.test.tsx`: `"is the round avatar once scrolled"` verifies `Edit photo` badge button is not rendered.
- [x] `__tests__/screens/profile/profile-picture.test.tsx`: `"tappable layout: has no edit badge on the image or inline links, and Edit profile opens the picker"` and `"tappable layout: Edit profile button triggers image editing"` pass.
- [x] `__tests__/screens/exams/mock-exam-section-intro.test.tsx`: `"shows the next section instructions once, before its first question"` passes.
- [x] `npx tsc --noEmit` (in `learning-app`): exits `0`.
- [x] `npx eslint src/components/profile/profile-hero-photo.tsx src/components/profile/profile-picture-editor.tsx __tests__/components/profile-hero-photo.test.tsx __tests__/screens/profile/profile-picture.test.tsx`: exits `0`.
- [ ] `npm run lint` (`expo lint`): blocked in this Windows sandbox by `EPERM` writing `C:\Users\Livik010\.expo\state.json...`.
- [x] `npm test -- --watchAll=false` (in `learning-app`): `32` test suites, `202` tests passed.

**Manual checks (local):**
- [ ] Check Profile screen avatar without pencil icon, Hub card order, mid-exam section intro, and Rive celebration on an Android/iOS device or emulator - not run in this session.

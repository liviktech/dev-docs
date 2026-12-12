# 2026-11-30 - ui-polish-svg-icons-and-plan-flow (mobile)

## Summary

This PR covers the mobile app work on `feat/login-flow` after PR #22 (`56ba403`) across three commits (`dd76712`, `f113198`, `d973f95`). It introduces the P1-038 category weightage notice (`InfoNotice`) on Custom Practice Setup, replaces manual study-plan checkboxes with automatic plan completion on test finish, makes the Hub avatar tappable to open Profile, brightens the light theme with visible card borders and crisp iOS Liquid Glass buttons without forced white borders, fixes iOS bottom-tab overlap and Android bottom scroll spacing across all tab screens (`TabScrollScreen`), replaces all rendered emojis with reusable SVG icons (`AppIcon`), and ensures every delete/remove action asks for confirmation (`confirmAction`).

TypeScript (`tsc --noEmit`), ESLint (`eslint .`, 0 errors with 1 pre-existing warning in `.expo/types/router.d.ts`), and all 18 Jest test suites (100 tests) pass locally against the final code. Full interactive checks on an iOS and Android simulator or physical device were not run in this session.

## What changed

| File | Change |
|---|---|
| `src/components/ui/info-notice.tsx` (new) | Reusable informational callout (`InfoNotice`) using `GlassView` on iOS 26+ and bordered card styling elsewhere. |
| `src/app/practice/setup.tsx` | Added the P1-038 category weightage notice near topic selection and switched status messages to SVG icons. |
| `src/components/plan/plan-check.tsx` (deleted) | Removed manual plan-item checkbox component. |
| `src/utils/active-plan-link.ts` (new) | Client-side tracker linking a started practice session, quick session, or mock exam back to its `planItemId`. |
| `src/hooks/use-start-plan-item.ts`, `use-quick-session.ts`, `use-practice.ts`, `use-mock-exam.ts`, `src/app/mock-exams/index.tsx`, `src/hooks/use-logout.ts` | Recorded active plan links on start, marked linked plan items as `done` on completion, and cleared links on logout. |
| `src/components/profile/profile-avatar.tsx` | Added optional `onPress` and `accessibilityLabel` so Hub headers can navigate to `/profile`. |
| `src/components/profile/profile-picture-editor.tsx` | Sized **Cancel** and **Save photo** buttons via compact `PrimaryButton` (`size="small"`) matching **Add photo** on iOS and Android, and reused `confirmAction` for photo removal. |
| `src/constants/theme.ts`, `src/components/auth/auth-shell.tsx` | Brightened `Colors.light` (`#FAFBFD` page background, `#FFFFFF` cards, `#DCE3EE` card border, `#475467` secondary text), updated `IosCard` with `#DCE3EE` borders and soft lift without gray inset shading, added `CardShadow`, and removed the hardcoded `BottomTabInset`. |
| `src/components/dashboard/summary-card.tsx`, `subject-performance.tsx`, `test-history.tsx`, `question-lists.tsx` | Added `1px` borders (`theme.border`) on white dashboard cards and kept `borderWidth: 0` on the accent summary card. |
| `src/components/ui/liquid-glass-button.tsx`, `glass-pressable.tsx`, `text-button.tsx`, `primary-button.tsx` | Removed forced white borders and milky gloss washes from iOS buttons, kept `GlassView` for translucent buttons (`tintColor="rgba(21,28,44,0.07)"`), raised `GlassPressable` and `InfoNotice` tint opacity, sharpened `TextButton` ink to `theme.text`, and added `size="small"` and `style` override to `PrimaryButton`. |
| `src/components/ui/tab-scroll-screen.tsx` (new) | Shared tab scroll wrapper using `contentInsetAdjustmentBehavior="automatic"` on iOS and `SafeAreaView` `edges={['top']}` on Android so bottom buttons scroll cleanly above `NativeTabs` without extra whitespace. |
| `src/app/(tabs)/hub.tsx`, `plan.tsx`, `profile.tsx`, `stats.tsx`, `tests.tsx`, `src/components/parent/parent-screen.tsx`, `src/components/hub/getting-started-hub.tsx` | Adopted `TabScrollScreen` across all student tab screens, updated `ParentScreen` bottom padding and `contentInsetAdjustmentBehavior="automatic"`, and reused `PrimaryButton` in `profile.tsx` and `getting-started-hub.tsx`. |
| `src/components/ui/app-icon.tsx` (new), `src/components/plan/time-label.tsx` (new) | Created 32 `react-native-svg` vector icons (`AppIcon`, including custom sunrise and sunset icons for morning and evening) and reusable `TimeLabel` for plan metadata and headers. |
| `src/components/ui/chip.tsx`, `choice-chip.tsx`, `pill-button.tsx`, `icon-button.tsx`, `status-message.tsx`, `coming-soon.tsx`, `src/components/home/section-header.tsx`, `mock-exam-card.tsx`, `src/components/practice/practice-entry-card.tsx`, `explanation-card.tsx`, `src/components/auth/choice-option.tsx`, `src/components/onboarding/choice-card.tsx`, `option-button.tsx`, `option-group.tsx`, `src/components/parent/child-tab.tsx`, `parent-access-row.tsx`, `src/components/plan/today-plan-card.tsx`, `plan-item-info.tsx`, `src/data/onboarding-options.ts`, `src/utils/plan-format.ts` | Replaced all emoji props and labels with `AppIcon` / `TimeLabel` and added `routineParts` while keeping `routineSummary` compatible. |
| `src/app/(auth)/signup.tsx`, `signup-test.tsx`, `signup-experience.tsx`, `src/app/(onboarding)/subjects.tsx`, `learning-goals.tsx`, `welcome.tsx`, `src/app/add-plan-item.tsx`, `src/app/mock-exams/index.tsx`, `[attemptId].tsx`, `result/[attemptId].tsx`, `src/app/practice/setup.tsx`, `[sessionId].tsx`, `result/[sessionId].tsx` | Updated screens to pass SVG `icon` names instead of emojis. |
| `src/utils/confirm-action.ts` (new), `src/components/plan/plan-item-row.tsx`, `src/hooks/use-delete-account.ts`, `src/app/parent/profile.tsx`, `src/app/parent-requests.tsx`, `src/app/add-child.tsx` | Added shared `confirmAction` confirmation dialogs across all delete, remove, revoke, and invite-cancel actions, and set `tone="accent"` on compact Plan `Start` buttons to match **Refresh plan**. |
| `package.json`, `yarn.lock` | Updated Expo SDK 58 patch versions (`expo` `~58.1.0`, `expo-router` `~58.0.33`, `expo-glass-effect` `~58.0.6`, `jest-expo` `~58.0.16`, `@expo/ui` `~58.0.30`). |
| `__tests__/components/ui-components.test.tsx`, `feature-components.test.tsx`, `auth-and-onboarding-components.test.tsx`, `hooks/hooks.test.tsx`, `screens/bookmarks/bookmark-questions.test.tsx`, `screens/dashboard/dashboard-and-plan-screens.test.tsx`, `screens/onboarding/onboarding-screens.test.tsx`, `screens/practice/practice-screens.test.tsx`, `screens/profile/profile-picture.test.tsx` | Updated tests for SVG icons, plan-item delete confirmation, compact photo upload buttons, iOS Liquid Glass button borders, `TabScrollScreen`, `InfoNotice`, and automatic plan completion. |

## Why

Students previously had a manual completion checkbox on study plan items, no explanation of category weightage differences in custom practice, inconsistent button and card contrast on iOS and Android, overlapping bottom tab insets on iOS ("Add your own session") vs oversized empty bottom padding on Android, platform emojis instead of vector icons, and unconfirmed deletion of study plan sessions and invite codes.

## How

**P1-038 notice and automatic plan completion**: Added `InfoNotice` on Custom Practice Setup without changing question-selection or mock exam weightage rules. Removed `PlanCheck` and stored the active `planItemId` in `active-plan-link.ts` when starting a practice session, quick session, or mock exam, marking the item `done` on completion and clearing links on logout.

**Theme, card borders, and iOS buttons**: Brightened `Colors.light` in `theme.ts` and gave both Android and iOS cards `1px` `#DCE3EE` borders against `#FAFBFD` backgrounds. Updated `LiquidGlassButton` so filled buttons render full-strength brand colors with no forced white border or milky gloss wash, while translucent `TextButton`s retain `GlassView` with a subtle `rgba(21,28,44,0.07)` tint. Extended `PrimaryButton` with `size="small"` and a `style` prop so profile photo actions and screen buttons share one primitive.

**Tab scrolling on iOS and Android**: Created `TabScrollScreen`, rendering `ScrollView` with `contentInsetAdjustmentBehavior="automatic"` directly under `ThemedView` on iOS (letting UIKit apply exact `NativeTabs` bar insets) and wrapping with `SafeAreaView` `edges={['top']}` on Android (since `NativeTabs` already bounds the bottom edge on Android).

**Unified SVG icons and delete confirmations**: Built `AppIcon` (`react-native-svg`) and `TimeLabel` to replace all rendered emojis across tabs, onboarding, signup, practice, mock exams, and parent screens. Built `confirmAction` (`Alert.alert` on native, `window.confirm` on web) and wired it into plan item removal, invite code cancellation, photo removal, account deletion, child unlink, and parent revoke flows.

## Decisions made

**Keep plan-session linking in client memory (`active-plan-link.ts`).** Tracking the originating `planItemId` in memory avoids changing backend start/submit contracts while working across today's and future days' sessions.

**Use `react-native-svg` (`AppIcon`) instead of platform-split icon fonts.** `react-native-svg` is already installed and mocked in Jest, lets custom sunrise/sunset artwork render identically on iOS and Android, and avoids adding `@expo/vector-icons` as a new dependency.

## Notes

- Changes are committed on `feat/login-flow` across `dd76712`, `f113198`, and `d973f95`.
- Jest reports an existing open-handle warning after all test suites complete when run without `--forceExit` (the process stays open after printing `18 passed, 18 total`).

## Next steps

- Smoke-test the Plan tab (`Add your own session`, `Start`, `Remove` confirmation modal, morning/evening SVG icons), Profile photo upload (`Cancel` / `Save photo`), and bright card borders on physical iOS (including iOS 26) and Android devices.

## Test plan

**Automated tests (18 suites, 100 tests passing):**
- [x] `node node_modules\jest\bin\jest.js --runInBand`: 18 test suites passed, 100 tests passed across UI components (`ui-components.test.tsx`), feature components (`feature-components.test.tsx`), auth/onboarding components, hooks, profile picture, bookmarks, practice, mock exams, parent, results, and dashboard/plan screens.
- [x] `node node_modules\typescript\bin\tsc --noEmit`: 0 errors.
- [x] `node node_modules\eslint\bin\eslint.js .`: 0 errors (1 pre-existing warning in `.expo/types/router.d.ts`).

**Manual checks (local):**
- [ ] Verify `TabScrollScreen` bottom spacing on Android and iOS (`Add your own session` in Plan, `Log out` footer in Profile) on a simulator or device - not run in this session.
- [ ] Verify `confirmAction` native alert dialogs on plan item removal and invite code cancellation on device - not run in this session.
- [ ] Verify `AppIcon` sunrise/sunset SVGs, `LiquidGlassButton` contrast without white borders on iOS 26+, and card borders on both iOS and Android - not run in this session.

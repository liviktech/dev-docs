# 2026-12-21 - horizon-rise-ui-redesign (mobile)

## Summary

This PR updates the Prepify mobile app (`learning-app`) with the Horizon Rise splash screen (dark and light themes), renames the Hub tab to Home, removes the Stats tab from the bottom navigation bar while keeping `/stats` accessible as a stack screen, redesigns Home, Tests, Plan, Profile, and Results in the Horizon Rise theme with iOS Liquid Glass (`expo-glass-effect`) headers and cards, and adds top and bottom starlight dots across screens.

## What changed

| File | Change |
|---|---|
| `src/constants/theme.ts` | Added `HorizonRise.dark`, `HorizonRise.light`, and `horizonHeaderColor` (pure white `#FFFFFF` on Android headers). |
| `src/app/index.tsx` | Replaced the static splash screen with the Horizon Rise design (top/bottom radial glows, `HorizonStars`, gradient `Prepify` wordmark, hidden status bar, light/dark support via `useColorScheme()`, and 2-cycle animated 3-dot loader that waits until session/user data arrives), and updated `/hub` fallback to `/home`. |
| `app.json` | Set `expo-splash-screen` light background to `#FEF7FF` and dark background to `#0B0910`. |
| `src/components/ui/horizon-surface.tsx` (new) | Added shared `HorizonStars`, `HorizonScreen`, `HorizonHeader` (sticky iOS Liquid Glass header bar with `HORIZON_HEADER_HEIGHT`), `GlassCard`, and `GlassIconButton` using `expo-glass-effect` on iOS 26+ with Horizon Rise dark fallbacks on Android and web. |
| `src/components/app-tabs.tsx` | Renamed `hub` to `home` (`Home`), removed the `stats` tab, and applied Horizon Rise colors while keeping the original `blurEffect="systemChromeMaterial"` Liquid Glass tab bar behavior on iOS. |
| `src/components/app-tabs.web.tsx` | Renamed `hub` tab trigger to `home` (`/home`) and removed the `stats` tab trigger. |
| `src/app/(tabs)/_layout.tsx` | Updated `<StatusBar style="light" />` for the dark Horizon Rise tab screens. |
| `src/app/(tabs)/home.tsx` (new) | Replaced `hub.tsx` with the redesigned Home screen using `HorizonScreen`, `HorizonHeader`, `StudyProgressCard`, `QuickActionsRow`, and `RecommendedTestCard`. |
| `src/app/(tabs)/hub.tsx` (deleted) | Removed old Hub tab route after renaming to Home. |
| `src/components/hub/getting-started-hub.tsx` (deleted) | Removed unused Hub component. |
| `src/components/home/study-progress-card.tsx` (new) | Added the "Your Study Progress" hero card with circular SVG gradient ring, weekly session count, streak trend, and ambient violet wave. |
| `src/components/home/quick-actions-row.tsx` (new) | Added the 4-tile "Quick Actions" strip (Start Practice, Take Mock Test, View Analytics, Earn Credits). |
| `src/components/home/recommended-test-card.tsx` (new) | Added the "Recommended for you" card with violet gradient exam badge. |
| `src/app/(tabs)/tests.tsx` | Redesigned Tests with `HorizonHeader`, category filter tabs (`All`, `Exams`, `Practice Tests`), `HorizonTestCard` items, and Recent Results filtered by `Last 7 days` (default), `Last 15 days`, `Last 30 days`, or `All`. |
| `src/components/tests/horizon-test-card.tsx` (new) | Added `HorizonTestCard` with top purple glow, starlight dots, `↗` action circle, metadata row, and luminous violet capsule progress bar. |
| `src/app/test-details.tsx` (new) | Added Exam/Test Details stack screen opened when tapping a card on the Tests tab. |
| `src/app/(tabs)/plan.tsx` | Redesigned Plan with `HorizonHeader`, "Ace Your Exam" hero banner, scheduled day cards with completion checkboxes, and "Earn & Unlock Credits" promo card. |
| `src/app/(tabs)/profile.tsx` | Redesigned Profile with `HorizonHeader`, centered avatar/name/email, "Overall Progress" card, and grouped menu list (`My Study Plan`, `My Tests`, `Credits & Rewards`, `Parent Access`, `Study Routine & Exam`, `Sign Out`). |
| `src/components/results/horizon-result-view.tsx` (new) | Shared "Your Results" screen layout with circular score ring, `Correct / Incorrect / Total` summary card, `Performance Overview` bar chart, insight tip, and `Review Answers` / secondary action buttons. |
| `src/app/practice/result/[sessionId].tsx` | Updated Practice Result screen to use `HorizonResultView`. |
| `src/app/mock-exams/result/[attemptId].tsx` | Updated Mock Exam Result screen to use `HorizonResultView` while preserving Rive celebration gating. |
| `src/app/stats.tsx` (moved from `(tabs)/stats.tsx`) | Moved Stats out of `(tabs)` into the root stack and added `HorizonHeader`. |
| `src/app/_layout.tsx` | Registered `stats` and `test-details` stack screens. |
| `src/app/credits.tsx`, `src/app/add-plan-item.tsx`, `src/app/mock-exams/index.tsx`, `src/app/practice/setup.tsx` | Added sticky `HorizonHeader` with back/close `GlassIconButton`. |
| `src/hooks/use-after-auth.ts`, `src/app/(onboarding)/resume.tsx`, `src/app/(onboarding)/welcome.tsx` | Updated `/hub` navigation targets to `/home`. |
| `__tests__/setup/jest.setup.ts` and screen/hook tests | Added `react-native-reanimated` (`withRepeat`, `Easing.inOut`, `Easing.bezier`) and `react-native-svg` (`Defs`, `LinearGradient`, `RadialGradient`, `Stop`, `Text`) mocks, updated `/hub` to `/home` and `(tabs)/stats` to `stats`, and updated assertions for the redesigned screens. |

## Why

The app needed a cohesive visual refresh matching the Stitch Horizon Rise splash designs (dark and light), a streamlined 4-tab bottom bar (`Home`, `Tests`, `Plan`, `Profile`) using native iOS Liquid Glass headers and surfaces, tighter vertical spacing without double-counted iOS safe area insets, and days-based filtering (`Last 7 days`, `Last 15 days`, `Last 30 days`, `All`) for recent test results.

## How

**Shared Horizon Rise backdrop and Liquid Glass primitives**: `HorizonScreen` renders the `#0B0910` base, top and bottom atmospheric violet radial glows, and `HorizonStars` (shared with `src/app/index.tsx` so star coordinates are not duplicated). `HorizonHeader`, `GlassCard`, and `GlassIconButton` use `GlassView` from `expo-glass-effect` when `hasNativeGlass()` is true on iOS 26+, and fall back to translucent dark Horizon Rise surfaces on Android and web.

**Splash screen loader gating**: `SplashRoute` runs the 3-dot `LoaderDot` animation continuously on a `1100ms` cycle and uses `Promise.all([resolve(), delay(2200)])` so the loader always completes at least two full cycles and continues running if session or user fetching takes longer.

**Tighter iOS and Android spacing**: Removed `contentInsetAdjustmentBehavior="automatic"` on scroll views that already apply `useSafeAreaInsets().top` plus `HORIZON_HEADER_HEIGHT`, preventing double top inset padding on iOS.

## Decisions made

**Moving `stats.tsx` out of `(tabs)` instead of hiding a tab.** Placing `stats.tsx` in the root stack (`src/app/stats.tsx`) keeps `/stats` working from Home ("Your Study Progress", "View Analytics") and Profile ("Overall Progress") while removing it cleanly from the bottom tab bar.

**Creating `src/app/test-details.tsx` for card drill-down.** Splitting the card-based Tests overview (`src/app/(tabs)/tests.tsx`) from the detailed test view (`src/app/test-details.tsx`) lets users browse Exams and Practice Tests as cards first and inspect duration, question count, and instructions when tapping a card.

## Test plan

**Automated tests (all checked suites passing):**
- [x] `tsc --noEmit`: 0 TypeScript errors across `learning-app`.
- [x] `eslint` on modified and newly created files (`src/constants/theme.ts`, `src/components/ui/horizon-surface.tsx`, `src/components/tests/horizon-test-card.tsx`, `src/components/results/horizon-result-view.tsx`, `src/components/home/*`, `src/components/app-tabs*.tsx`, `src/app/index.tsx`, `src/app/(tabs)/*`, `src/app/stats.tsx`, `src/app/credits.tsx`, `src/app/add-plan-item.tsx`, `src/app/test-details.tsx`, `src/app/mock-exams/index.tsx`, `src/app/practice/setup.tsx`): 0 errors, 0 warnings.
- [x] `__tests__/screens/auth/auth-screens.test.tsx`: passes, including splash 2-cycle minimum wait and slow-data waiting behavior.
- [x] `__tests__/screens/dashboard/dashboard-and-plan-screens.test.tsx`: passes for redesigned `HomeScreen`, `TestsScreen` (cards, `/test-details` navigation, and `Last 7/15/30 days` + `All` filter), `PlanScreen`, and `AddPlanItemScreen`.
- [x] `__tests__/screens/profile/profile-screen.test.tsx`: passes for redesigned `ProfileScreen` menu navigation, photo picker trigger, and `Sign Out` confirmation.
- [x] `__tests__/screens/practice/practice-screens.test.tsx`, `__tests__/screens/exams/mock-exam-screens.test.tsx`, `__tests__/screens/credits/credits-screen.test.tsx`, `__tests__/screens/results/results-stats-screen.test.tsx`, `__tests__/screens/bookmarks/bookmark-questions.test.tsx`: all pass after updates.

**Manual checks (local):**
- [ ] Live iOS Simulator / physical iPhone and Android emulator visual check - not run in this terminal session; automated Jest, ESLint, and TypeScript checks cover logic, routing, and component rendering.

# 2026-12-23 - horizon-rise-redesign-polish (mobile)

## Summary

This PR brings the Horizon Rise redesign to the Prepify mobile app (`learning-app`) and then cleans it up. The redesign itself is described in `../2026-12-21-horizon-rise-ui-redesign/PR-mobile.md`; it is still uncommitted, so it ships in this PR too. Before the cleanup, the redesigned screens looked flat and washed out in light theme, the Home progress ring appeared instantly with no loading animation, every screen had a lot of extra space at the bottom, and much of the new UI was copy-pasted between screens with hard-coded colours. This PR makes light theme a plain background with white shadowed cards, animates the progress ring and bars, removes the extra spacing, moves all icons to SF Symbols on iOS and Material Symbols on Android, and splits repeated UI into shared components. It also fixes several bugs from the redesign (lost Plan Skip/Remove, fake progress numbers, a "0" tab badge, wrong "This Week" count). Checked live on the Android emulator in light and dark theme. No backend changes.

**iOS was not checked on a device or simulator on purpose** - see "Test plan" below. Only a Windows machine was available, so it could not be run there.

## What changed

| File | Change |
|---|---|
| `src/constants/theme.ts` | Rewrote `HorizonRise.light` / `HorizonRise.dark` with new tokens (`surfaceDeep`, `cardShadow`, `accentTint`, `onAccent`, `danger`, `sealStops`, `progressStops`, `headerGlassTint`, `headerFallback`, `starOpacity`). Light palette is now a plain `#F7F3FC` background with white surfaces and soft violet borders. Removed unused `horizonHeaderColor`, `glyphCut`, `glowTop`, `glowBottom`. Added `HorizonPalette` type and `HorizonRadius`. `FontFiles` now loads the Material Symbols font on Android. Softened `Colors.light` borders and secondary text. |
| `src/constants/icon-symbols.ts` (new) | One map from each app icon name to its SF Symbol (iOS) and Material Symbol (Android) name. |
| `src/constants/symbol-font.android.ts` (new), `src/constants/symbol-font.ts` (new) | Preloads the Material Symbols font on Android only. Empty on other platforms. |
| `src/hooks/use-theme.ts` | `useHorizonTheme()` now returns a precomputed theme object (`scheme`, `isDark`, `p`, `headerColor`) instead of rebuilding it every render. |
| `src/hooks/use-study-progress.ts` (new) | One place that works out study progress percent, recent activity and sessions this week, so Home and Profile show the same numbers. |
| `src/state/theme-preference.tsx` (new) | Light / Dark / System theme preference, saved in SecureStore. |
| `src/utils/stats-format.ts` | Added `overallAccuracy`, `weekStart`, `isThisWeek`, `weekActivityMask`. |
| `src/utils/practice-format.ts` | Added `practiceActivity` to turn recent practice into activity rows. |
| `src/utils/plan-menu.ts` (new) | Shared Skip / Put back / Remove menu and the remove confirmation for plan items. |
| `src/components/ui/horizon-page.tsx` (new) | Shared scroll page: header, correct top and bottom padding per platform, pull to refresh, max width and gap. Every redesigned screen uses it. |
| `src/components/ui/horizon-screen.tsx`, `horizon-stars.tsx`, `horizon-header.tsx`, `glass-card.tsx`, `glass-icon-button.tsx` (new) | The old single `horizon-surface.tsx` split into one component per file. Glows and stars now only draw in dark theme. `GlassCard` uses white surface plus shadow in light theme and can be pressable. |
| `src/components/ui/progress-ring.tsx` (new) | Animated ring with a count-up number, runs on the UI thread, replays each time the screen is focused, skips the animation when Reduce Motion is on. |
| `src/components/ui/gradient-progress-bar.tsx` (new) | Gradient bar that slides in. Has `progressbar` role and value for screen readers. |
| `src/components/ui/horizon-status.tsx`, `horizon-section.tsx`, `menu-row.tsx`, `grouped-card.tsx`, `error-text.tsx`, `exam-badge.tsx`, `arrow-chip.tsx` (new) | Shared loading/error state, section title with action link, menu row, grouped list card, inline error, exam badge and arrow chip. These replace markup that was repeated across about 10 screens. |
| `src/components/ui/starry-backdrop.tsx` (new) | Starry violet fill used by `PrimaryButton` and the Tests filter pills. |
| `src/components/ui/app-icon.tsx`, `src/components/ui/app-icon-glyph.tsx` (new) | `AppIcon` now renders native symbols through `expo-symbols`. The old SVG drawings moved to `app-icon-glyph.tsx` and are used only as the fallback (for example rocket and atom on iOS, which have no SF Symbol). |
| `src/components/ui/primary-button.tsx` | Primary variant uses the theme button colours and starry backdrop. |
| `src/components/ui/glass-pressable.tsx` | Glass now follows the current colour scheme and theme tint, so it is not stuck light in dark mode. |
| `src/components/ui/dialog-host.tsx` | Uses theme colours. The shared dialog was a white card with near-white text in dark mode. |
| `src/components/home/*` (new) | Home cards: `home-greeting`, `study-progress-card` (animated ring), `daily-streaks-card` (days pop in), `quick-actions-row`, `recommended-test-card`. |
| `src/components/tests/*` (new) | `horizon-test-card`, `animated-star-tab`, `filter-tabs`, `recent-results`. |
| `src/components/plan/plan-hero.tsx` (new), `plan-schedule-row.tsx` (new), `plan-item-row.tsx` | Plan hero banner and schedule row with checkbox, start action and a "More options" menu. `plan-item-row` now uses the shared `plan-menu` util. |
| `src/components/profile/overall-progress-card.tsx` (new), `src/components/settings/theme-picker.tsx` (new) | Profile progress card and the Light / Dark / System radio picker. |
| `src/components/results/horizon-result-view.tsx` (new), `result-bars-chart.tsx` (new), `result-stats-card.tsx` (new) | Shared result screen built from `HorizonPage`, `ProgressRing` and `PrimaryButton`. The chart hides itself when there is no data instead of showing made up Q1 to Q5 bars. |
| `src/components/app-tabs.tsx`, `src/components/app-tabs.web.tsx` | Hub renamed to Home, Stats tab removed. The Tests badge now only renders when there are pending tests (Android showed "0" before). |
| `src/components/auth/auth-shell.tsx`, `src/components/onboarding/onboarding-shell.tsx`, `src/components/profile/profile-picture-editor.tsx` | Glow only in dark theme, status bar follows theme, danger colour from theme. |
| `src/app/(tabs)/home.tsx` (new, replaces `hub.tsx`) | Home built from the shared components and `useStudyProgress`. |
| `src/app/(tabs)/tests.tsx` | Uses shared filter tabs, sections and recent results. Removed fake default progress (35 / 32 / 40 / 50 / 12). Exam cards show "Last score: X%" or "Not taken yet". The "All" filter is no longer capped at 5. |
| `src/app/(tabs)/plan.tsx` | Uses `PlanHero` and `PlanScheduleRow`. Skip and Remove are back (they were lost in the redesign). |
| `src/app/(tabs)/profile.tsx` | Uses `useStudyProgress` and a better name fallback, so it matches Home. Menu built from `GroupedCard` and `MenuRow`. |
| `src/app/settings.tsx` (new), `src/app/edit-profile.tsx` (new), `src/app/test-details.tsx` (new), `src/app/stats.tsx` (moved from `(tabs)`) | Stack screens on `HorizonPage`. Settings has the theme picker and account links. |
| `src/app/credits.tsx`, `add-plan-item.tsx`, `mock-exams/index.tsx`, `practice/setup.tsx`, `practice/result/[sessionId].tsx`, `mock-exams/result/[attemptId].tsx` | Use the shared `HorizonHeader` and `HorizonStatus`. |
| `src/app/_layout.tsx` | Wraps the app in `ThemePreferenceProvider`, picks the navigation theme from it, registers the new stack screens. |
| `src/app/(tabs)/_layout.tsx` | Removed the fixed light status bar. Each screen sets its own through `HorizonScreen`. |
| `src/app/index.tsx`, `app.json` | Horizon Rise splash screen and splash background colours for light and dark. |
| `src/app/(onboarding)/resume.tsx`, `src/app/(onboarding)/welcome.tsx`, `src/hooks/use-after-auth.ts` | `/hub` changed to `/home`. No other change. |
| `src/components/hub/getting-started-hub.tsx` (deleted) | No longer used. |
| `__tests__/setup/jest.setup.ts` | Added an `expo-symbols` mock (renders the SVG fallback) and the extra Reanimated APIs the new components use. |
| `__tests__/**` (updated) | Assertions updated for the new screens: "Hello, Alex", percent ring labels like "33 percent", theme options as radio buttons, `/home` routes. |
| `__tests__/components/horizon-components.test.tsx` (new), `__tests__/hooks/use-study-progress.test.tsx` (new), `__tests__/utils/stats-format.test.ts` (new), `__tests__/utils/plan-menu.test.ts` (new), `__tests__/screens/profile/settings-screen.test.tsx` (new) | Tests for the new shared components, hook and utils. |

## Why

Feedback on the redesign: light theme did not look good, the Home progress should visibly load with an animation, there was too much empty space on every page, light theme should be a plain background with no gradient, and icons should be SF Symbols on iOS with a proper equivalent on Android. The redesign code was also written by another agent and did not follow the project's `reusable-ui-components` rules (repeated markup, hard-coded colours, hand-made buttons), so it was cleaned up at the same time. The real work was the spacing (each platform handles safe areas and the tab bar differently) and getting the progress animations smooth on Android.

## How

**One shared page layout**: `HorizonPage` owns the header, padding, pull to refresh and content width. On iOS it uses `contentInsetAdjustmentBehavior="automatic"` so the system adds exactly the safe area and tab bar space. On Android it adds the top inset plus header height, and the bottom inset only outside the tabs, because the Android tab bar already sits outside the content. Before, every screen added a fixed 64pt plus the inset at the bottom.

**Light theme is plain**: `HorizonScreen` draws the glows and stars only when `isDark`. Light theme is a flat `#F7F3FC` background with white cards and a soft violet shadow, all from theme tokens.

**Progress animation**: `ProgressRing` animates the ring's `strokeDashoffset` and a count-up number with `useAnimatedProps`, so nothing re-renders React during the animation. `useFocusEffect` replays it every time Home is opened. The progress bar slides in with `translateX`.

**Native icons**: `AppIcon` keeps the same props and names, so no screen had to change how it asks for an icon. It looks the name up in `ICON_SYMBOLS` and renders `SymbolView`, which draws SF Symbols on iOS and Material Symbols on Android. The old SVG is passed as the fallback.

**Same numbers everywhere**: `useStudyProgress` builds progress from both practice and mock exam history, so Home and Profile can no longer disagree.

**Pull to refresh**: `HorizonPage` tracks its own `pulling` state, so the spinner only shows when the user pulls, not when a screen refetches on focus.

## Decisions made

**Material Symbols on Android instead of Arcticons.** Arcticons is an Android launcher icon pack of app logos (Gmail, WhatsApp and so on), not interface icons like bookmark or clock. `expo-symbols` was already installed and covers Android with Material Symbols, so no new package was added.

**Slide the progress bar with `translateX`, not by animating `width`.** Animating a percentage width on Fabric stalled at about 20% on the Android emulator. The bar now renders at its final width and slides in.

**Removed fake progress numbers instead of keeping placeholders.** Cards and results that had no real data showed invented values (35%, 32%, Q1 to Q5 bars). They now show "Not taken yet", 0, or hide the element.

**Kept the splash screen glow in light theme.** It is part of the intro animation, not a page background.

**Recent results "All" is uncapped, day windows show up to 10.** "All" used to stop at 5, which made it look like the same list as "Last 7 days".

## Notes

- The grey gear button in Android screenshots is the Expo dev client tools button. It is not app UI and does not appear in release builds.
- Light theme was restored as the selected theme on the emulator after testing dark mode.

## Next steps

- Delete components that are no longer used anywhere in `src`: `src/components/ui/tab-scroll-screen.tsx` (still imported by `__tests__/components/ui-components.test.tsx`), `src/components/home/mock-exam-card.tsx`, `src/components/plan/plan-day-section.tsx`, `src/components/profile/progress-overview.tsx`. Also `home/section-header` and `plan/today-plan-card`, which only tests use. Left in place so this PR stays focused.
- Check the layout and SF Symbols on an iOS 26 device or simulator.

## Test plan

**Automated tests (37 suites, 232 tests, all passing):**
- [x] `__tests__/components/horizon-components.test.tsx`: `MenuRow` press, badge label and disabled state, `GroupedCard` dividers, `HorizonSection` action link, `ErrorText` hidden when empty, `ProgressRing` and `GradientProgressBar` values, `GlassCard` press, `HorizonHeader` back button, `HorizonPage` title, `HorizonStatus` loading and retry, `AppIcon` fallback, `FilterTabs` selection, `HorizonTestCard` with and without progress, `PlanScheduleRow` check, start, skipped and menu.
- [x] `__tests__/hooks/use-study-progress.test.tsx`: merges practice and mock history into 80%, orders activity, counts this week, returns zeros when the API fails.
- [x] `__tests__/utils/stats-format.test.ts`: accuracy, week start, this-week check, week activity mask, `practiceActivity`, uncapped `mergeActivity`.
- [x] `__tests__/utils/plan-menu.test.ts`: Skip vs Put back options, no skip option for done items, remove asks for confirmation.
- [x] `__tests__/screens/profile/settings-screen.test.tsx`: theme options render as radio buttons.
- [x] Updated screen tests (`dashboard-and-plan-screens`, `mock-exam-screens`, `practice-screens`, `profile-screen`, `auth-screens`, `onboarding-screens`, `results-stats-screen`, `bookmark-questions`): all pass.
- [x] `npx tsc --noEmit`: 0 errors.
- [x] `npx expo lint`: 0 errors, 0 warnings.

**Manual checks (local, Android emulator):**
- [x] Home in light theme: plain background, white cards with shadow, no glow or stars.
- [x] Opened Home several times: the ring sweeps up from 0 and the number counts up each time.
- [x] Icons render as Material Symbols across Home, Tests, Plan and Profile.
- [x] Tests tab: no "0" badge, progress bars fill to the right value (40% bar checked).
- [x] Home and Profile show the same name and progress percent (15%).
- [x] Plan: the "More options" button opens Skip, Remove, Cancel.
- [x] Settings and Test Details screens render correctly, and switching to dark theme works across the tabs.
- [ ] iOS (SF Symbols, Liquid Glass header, automatic insets) - not run, only a Windows machine was available. The jest tests cover rendering logic but not native layout.

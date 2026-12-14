# 2026-12-08 - dashboard-rbac-and-ui (frontend)

## Summary

Makes the dashboard dynamically adapt to each logged-in user's RBAC permissions without showing blank placeholder cards, adds standalone cards for Quality, Purchase, and Quotations, and keeps the dark-teal Insight card pinned to the top-right for every role. Also adds a scroll-collapse animation for the header role pill and replaces the native desktop reporting-period `<select>` with a custom popover matching `NotificationPopover`.

**No backend or other module changes are included on purpose** - the backend `GET /api/v1/dashboard` endpoint already filters sections by role rights, so all work here is confined to `src/features/dashboard/`.

## What changed

| File | Change |
|---|---|
| `src/features/dashboard/dashboard-page.tsx` | Added scroll-collapse animation for the user role pill, replaced the native desktop period `<select>` with `PeriodPopover`, removed `PlaceholderCard` usage, added fallbacks in `HeadlineTrendCard` and `InsightFor`, added `resolveRoleDomain` priority ordering, promoted standalone cards into Column 3 when Inventory is hidden, and fixed grid column sizing when fewer than 3 columns are active. |
| `src/features/dashboard/components/period-popover.tsx` (new) | Desktop reporting-period pill dropdown replicating `NotificationPopover`'s `600ms` fade/scale transition, dimmed backdrop, top-right notch, and outside-click / `Escape` handling. |
| `src/features/dashboard/components/quality-card.tsx` (new) | Standalone Quality & NCRs card for users with `quality` rights (`QUALITY.INSPECTION.VIEW` or `QUALITY.NCR.VIEW`) who do not have `production` view rights. |
| `src/features/dashboard/components/purchase-card.tsx` (new) | Standalone Purchase Overview card showing committed PO value, awaiting approval count, open POs, GRNs waiting on QC alert strip, and top suppliers. |
| `src/features/dashboard/components/quotations-card.tsx` (new) | Standalone Quotations & Funnel card showing quoted value, open quotes, expiring soon count, and the 5-step sales conversion funnel. |

## Why

The dashboard API already restricted data by role permissions, but the frontend layout assumed a full-access Director user. Users with partial permissions saw empty white placeholder boxes (`PlaceholderCard`), missed cards for Quality, Sterilization, Purchase, or Quotations when they lacked Production rights, and saw empty grid gaps when columns had no desktop cards. In addition, the header role pill blocked cards from scrolling closer to the greeting text, and the desktop period dropdown used the browser's unstyled native `<select>` menu.

## How

**Scroll-collapsing role pill**: `DashboardPage` listens to `onScroll` on `<Scrollbar>` with hysteresis (collapses when `scrollTop > 16`, restores when `scrollTop <= 4`) to animate a CSS grid row collapse (`grid-rows-[1fr]` to `grid-rows-[0fr]`) and tighten header bottom padding so cards move up beneath the greeting text without boundary flicker.

**Custom desktop period popover**: `PeriodPopover` mirrors `NotificationPopover` using `open`, `closing`, and `shown` state with `requestAnimationFrame` and a `600ms` timeout so the `duration-600 ease-in-out` popup and `bg-slate-900/55` backdrop animate smoothly on both open and close without calling `setState` synchronously in `useEffect`.

**Auto-flowing RBAC grid**: `DashboardCards` removes `PlaceholderCard`, computes `executiveGridClass` from the actual count of visible summary columns (1, 2, or 3), and promotes available single-column detail cards (`QuotationsCard`, `PurchaseCard`, `QualityCard`, `SterilizationCard`, `ActionQueueCard`) into the bottom of short-card columns when `ShareCard` or `InventoryCard` is absent.

**Role-aware ordering with fixed top-right Insight**: `resolveRoleDomain` detects the user's primary domain from the role name (falling back to the returned `sections` for custom role names) to order detail cards, while keeping `executiveGrid` at the top and `'insight'` as the rightmost column so the dark-teal `InsightCard` always appears at the top-right.

## Decisions made

**Kept standalone `QualityCard` and `SterilizationCard` hidden when `production` is visible.** `ProductionDetailsCard` already embeds both `PassRateBlock` and `SterilizationFlowBlock`, so hiding the standalone duplicates avoids showing the same charts twice for Directors and Production users.

**Promoted single-column detail cards into short-card columns instead of using a single flat grid.** `HeadlineCard` and `InsightCard` are short landscape cards while donut and list cards are taller; pairing them in stacked columns prevents short cards from stretching vertically to match taller neighbors.

## Test plan

**Automated tests:**
- [x] `npx tsc -b` in `eyegen-tool-frontend`: Passed with exit code `0` after the final edit.
- [x] `npx eslint src/features/dashboard/dashboard-page.tsx` in `eyegen-tool-frontend`: Passed with exit code `0` after the final edit.
- [x] `npx eslint src/features/dashboard/components/period-popover.tsx src/features/dashboard/components/quality-card.tsx src/features/dashboard/components/purchase-card.tsx src/features/dashboard/components/quotations-card.tsx` in `eyegen-tool-frontend`: Passed with exit code `0` on each file after its final edit.

**Manual checks (local):**
- [x] Tested `SALES.SO.VIEW` only, `SALES.SO.VIEW` + `SALES.QUOTATION.VIEW`, and `SALES.QUOTATION.VIEW` + `INVENTORY.STOCK.VIEW` under a custom `Tester` role (checked via live screenshots; earlier empty-column and card-stretching bugs were reproduced and then fixed).
- [ ] Re-verify in the browser after the final top-right Insight card adjustment across `Director`, `Quality`, `Purchase`, `Inventory`, `Sterilization`, `Production`, and zero-rights roles.
- [ ] Verify the header role pill scroll-collapse animation and `PeriodPopover` open/close animation live in the browser.

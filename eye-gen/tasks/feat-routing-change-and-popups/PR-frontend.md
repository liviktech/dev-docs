# 2026-12-31 - routing-change-popups (frontend)

## Summary

The buttons on routing change requests had names that were hard to tell apart, a taken-back change still looked like it was being edited, and adding or cloning a routing used one side panel. This PR renames the buttons, shows "Taken Back", adds Delete Draft to the routing page, turns Add Routing and Clone Routing into popups, and gives three list popups a clearer layout. It needs the matching backend PR for the new request fields.

**The Rename (Update Routing) side panel is not changed on purpose** - only adding and cloning a routing moved to popups. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/master-data/routing-changes/change-status.ts` | New labels (Taken Back, Sent Back, Cancelled) and `changeStatusLabel`, which shows Taken Back for a draft that was taken back. |
| `src/features/master-data/routing-changes/queries.ts` | Toast messages use the new wording. |
| `src/features/master-data/routing-changes/routing-change-review-page.tsx` | Buttons renamed. Send Back is hidden on your own request when you can take it back. |
| `src/features/master-data/routing-changes/routing-change-bar.tsx` | Delete Draft button before Continue Editing, with a confirmation. |
| `src/features/master-data/routing-changes/routing-change-history.tsx` | Change Requests popup has the new layout and shows the latest step of each request. |
| `src/features/master-data/routing-changes/types.ts` | New request fields from the backend. |
| `src/features/master-data/types.ts` | `openChange` has `lastAction`. |
| `src/features/master-data/routing/routings-page.tsx` | Clone button in the filter bar, the two new popups replace the side panel, badge uses `changeStatusLabel`. |
| `src/features/master-data/routing/create-routing-dialog.tsx` (new) | Add Routing popup. |
| `src/features/master-data/routing/clone-routing-dialog.tsx` (new) | Clone Routing popup. The source is found by typing, and draft routings are left out. |
| `src/features/master-data/routing/routing-dialog-parts.tsx` (new) | Fields, footer and error shared by the two popups. |
| `src/features/master-data/routing/routing-drawer.tsx` (deleted) | The old side panel. |
| `src/features/pwa/admin/mobile-routing-list.tsx` | Phone list uses the same popups and has its own Clone button. |
| `src/components/ui/popup-list.tsx` (new) | Shared parts for list popups: fixed height frame, bordered body, footer, chips and row details. |
| `src/features/master-data/sterilization-cycles/cycles-dialog.tsx` | New layout, cycle limits in a grid. |
| `src/features/quality/templates/components/sterilization-template-card.tsx` | New layout for the Sterilization QC Template popup. |
| `src/features/quality/templates/components/template-badges.tsx` | The status badge can show an icon. |
| `src/features/quality/templates/components/item-templates-page.tsx` | Clone button removed from the header of an item's QC templates page. |
| `src/features/quality/templates/components/clone-templates-dialog.tsx` | Removed the preset source that only that button used. |

## Why

Users found Withdraw, Return and Discard confusing, and someone who could both edit and approve saw two of them on their own request. The popups make Manufacturing Setup match the clone popup already used in QC Templates.

## How

**Names**: a change request now has Take Back, Send Back and Delete Draft. An activation request has Cancel Request and Send Back.

**Taken Back**: the status is still `DRAFT`. The label comes from the last history step, so no new status was added.

**Popups**: the dialog body is mounted only while open, so the form resets by itself. Clone from a row's menu opens the popup with the source and name filled in, and the product is left for the user to pick.

## Decisions made

**Clone is still on the QC Templates list page.** Only the button inside an item's page was removed.

**Phone list now hides inactive and discontinued products**, the same as desktop, because both use the same popup.

## Test plan

**Automated tests (all passing):**
- [x] `npm run build`: passes
- [x] `npx eslint` on the changed and new files: no errors

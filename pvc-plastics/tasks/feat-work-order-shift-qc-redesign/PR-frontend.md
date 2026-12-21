# 2026-12-18 - work-order-shift-qc-redesign (frontend)

## Summary

New screens for the work order, shift entry and QC design, in the app light and dark theme. The QC list is now one row per work order, with a QC code in the first column that opens the QC page. The QC page shows a card for every shift batch with checklist, hold, approve and move to stock. A new work order detail page and shift entry page replace the old finish and select stock popups. A Production Setup page holds recipes, lines, reject reasons and the wastage limit.

**Photo upload is not included on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/production/pages/ProductionQcWorkOrderPage.tsx` (new) | QC page for one work order: batch queue, checklist chips, batch cards |
| `src/features/production/components/QcBatchCard.tsx` (new) | One batch card: pipe fields or coil table, Hold, Release hold, Approve, Move to stock, result line |
| `src/features/production/pages/ShiftEntryPage.tsx` (new) | Add or edit shift entry, sections A to D, recipe pre-fill, coil list, submit confirm, read only when locked |
| `src/features/production/pages/WorkOrderDetailPage.tsx` (new) | Work order tiles, shift entries table (edit, view, submit, delete), raw material used, Add shift entry, Finish work order |
| `src/features/production/pages/ProductionSetupPage.tsx` (new) | Tabs for recipes, extrusion lines, reject reasons and wastage limit |
| `src/features/production/pages/ProductionQcPage.tsx` | One row per work order, new QC code column (clickable), Batches column, Open QC action, QC code search. Old rows keep the approve and move popups |
| `src/features/production/types.ts`, `api.ts` | New types and API calls for QC batches, entry options, shift payload, masters and recipes. Old stock types removed |
| `src/features/production/index.ts` | New exports |
| `src/routes/AppRoutes.tsx` | Routes for work order detail, shift entry, QC work order page and production setup |
| `src/components/layout/Sidebar.tsx`, `src/config/appConfig.ts` | Production Setup menu item and permission mapping |
| `src/components/commercial/StatusBadge.tsx` | New `HELD` status shown as On Hold |
| `src/features/production/components/ApproveWorkOrderModal.tsx` | Extrusion line dropdown, required to approve |
| `src/features/production/components/WorkOrderTab.tsx` | "Update" replaced by "Open work order" |
| `src/features/production/components/FinishWorkOrderModal.tsx`, `SelectStockModal.tsx` (deleted) | Old model, no longer used |
| `ProductionPage.tsx`, `ViewWorkOrderModal.tsx`, `WorkOrderProgress.tsx` | No real change besides type fixes |

## Why

The team needs one QC per work order that opens like the design, and a shift entry that records what was really used and made. The old popups could not show coils, holds or per batch results.

## How

**QC list**: each work order shows once, with its QC code, number of batches and how many are on hold. Clicking the code or Open QC goes to the QC page.

**QC page**: every submitted shift is a card. Pipe batches take accepted pieces. Coil batches show a table of coils with good metres. The checklist has 5 fixed items. Hold only pauses that batch.

**Shift entry**: picking a product and line pre-fills raw materials from the recipe, and the user can change them. Wastage and expected kg are shown but calculated by the backend. Submit asks for a confirm first, then locks the entry.

**Approve**: choosing an extrusion line is required. The shift entry then shows that line and cannot change it.

**Theme**: all new screens use the app tokens (`bg-app-surface`, `border-app-border`, `text-app-text`, brand accent) so light and dark both match.

## Decisions made

**No photo upload in QC for now.** Left out on request.

**A failed submit stays on the saved draft.** A new entry that saves but fails to submit (for example not enough stock) opens the saved draft, so a second click does not create a duplicate.

**Old QC rows are not hidden.** They are shown with a plain code badge and keep their old popups.

## Next steps

- Show downtime on the work order detail page.
- Add own permissions for the production setup page.

## Test plan

**Automated tests (build and type checks):**
- [x] Frontend `npm run typecheck`: passing
- [x] Frontend `npm run build`: passing

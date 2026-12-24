# 2026-12-22 - item-stock-controls (frontend)

**Companion PR**: `eyegen-tool-backend` - `<backend PR link>` (rules, endpoint and migration 130). Merge and deploy both together, backend first. These screens need the new fields and endpoint.

## Summary

A "QC Required" item could be approved without a QC template, draft items could not change type, stock did not show what needs reordering, and purchase lines gave no minimum order warning. This PR updates the item screens, adds reorder status to the Stock page, warns below the minimum order quantity and tidies the item Inventory section. It also keeps only one sidebar section open at a time. It builds and lints, but most of the new screens were not opened while signed in.

**Track Inventory is not shown on purpose** - the checkbox is commented out for now. Each item keeps its saved value, and new items stay tracked.

## What changed

| File | Change |
|---|---|
| `src/features/master-data/items/item-details-tab.tsx` | Type change on drafts, unit decimal check, QA template save, Activate Template button |
| `src/features/master-data/items/item-type-change-dialog.tsx` (new) | Confirms a type change and lists what will be removed |
| `src/features/master-data/items/item-details.ts` | Builds the update from the new type, and skips fields it does not have |
| `src/features/master-data/items/quick-add-fields.tsx` | Editable type with a new code preview, final QC warning, "GRN Requirements" column with an info tooltip, Track Inventory commented out |
| `src/features/master-data/items/item-qc-activation.tsx` (new) | Activates a draft QC template from the item page |
| `src/features/master-data/items/item-detail-page.tsx`, `item-primary-action.tsx` | Banner and blocked approval while the template is missing or in draft |
| `src/features/master-data/items/iqc-status.ts`, `iqc-missing-dialog.tsx`, `item-create-page.tsx` | Missing template warning covers final QC for finished goods |
| `src/features/master-data/items/api.ts`, `queries.ts`, `types.ts` | QC template save call and new fields |
| `src/features/inventory/inventory-stock-page.tsx` | Reorder Status column and Below Reorder filter |
| `src/features/inventory/reorder-status.tsx` (new) | Reorder status badge |
| `src/features/inventory/api.ts`, `types.ts`, `stock-item-detail-sheet.tsx` | New reorder fields, and a message for items with no stock |
| `src/features/pwa/inventory/mobile-stock-list.tsx` | Same status and filter on mobile |
| `src/features/master-data/items/min-order-warning.tsx` (new) | Warning under a quantity below Min Order QTY, keeps the input aligned |
| `src/features/master-data/types.ts` | `minOrderQty` on the item lookup |
| `src/features/purchase/purchase-orders/components/purchase-order-create-page.tsx` | Uses the warning |
| `create-general-indent-page.tsx`, `create-manufacturing-indent-page.tsx` | Use the warning |
| `src/components/layout/admin-sidebar.tsx` | One open section at a time, smooth close, guide line beside the items |

## Why

The backend now blocks approval without an active template, so the screen has to say why and let QA fix it in place. Draft items should be correctable. People buying stock need to see what is low and how little they can order.

## How

**Approval**: the item page reads `qcTemplateGap`. While it is set, a banner explains it and approval is not offered. QA can edit only the QC template and activate it (needs `QUALITY.TEMPLATE.APPROVE`).

**Type change**: saving a draft with a new type opens a confirm dialog first. After a unit change, quantities with too many decimals show an error and are not rounded.

**Min order**: a warning only. Saving is not blocked.

**Sidebar**: the open section follows the page that finished loading, so the close animation is not cut off.

## Decisions made

**Warning only for minimum order.** A hard block was not asked for.

**Comment out Track Inventory instead of removing it.** The saved value and the logic that depends on it stay, so it can come back easily.

## Notes

- The "Triggers MRP auto-PR" hint on the reorder level field does not match what the app does. It was left as is.
- The sidebar change is desktop only. The phone menu is not changed.

## Next steps

- Add the minimum order warning to purchase orders raised from RFQ quotations, and to the RFQ and Generate PR screens.

## Test plan

**Automated tests (no test suite in this repo):**
- [x] `npm run build`: passed
- [x] `eslint` on the files changed from `dev`: 0 errors, 1 warning (React Compiler skips `form.watch` in `purchase-order-create-page.tsx`)

**Manual checks (local):**
- [x] Draft editing tried in the app: worked
- [x] Sidebar checked in a headless browser with a fake API, not a real sign-in
- [x] Min order warning and GRN Requirements alignment checked on a copy of the markup on the login page: rows were level
- [ ] QC banner, Activate Template and blocked approval - not opened signed in, covered only by build and lint
- [ ] Stock page column, filter and mobile card - not opened signed in, the query behind them was checked in the backend
- [ ] Min order warning on the real indent and purchase order screens - not opened signed in

# 2026-12-12 - reports-module (frontend)

## Summary

The app had very few report screens and no single place to find them. This PR adds a Reports home page and the screens for 34 new reports, plus the entry screens and fields some of them need. The build passes. I have not opened the new screens in a browser.

**Gross Margin, Division Profitability, Sales vs Target, GSTR-3B Summary and Customer-owned Stock are not included on purpose** - see "Next steps" below. They need data the system does not record yet. This was a choice, not a miss.

## What changed

All paths are under `src/`.

| File | Change |
|---|---|
| `features/reports/` | A page and columns file per report, the Reports home page, and shared export buttons, refresh button and summary strip. API calls, query hooks and types for every report |
| `routes/reports/` (new) | One route file per report |
| `features/sales/outward/register-pages.tsx` (new), `routes/sales/complaints*`, `courier-bills*`, `recall-drills*` (new) | List, entry and detail screens for complaints, courier bills and mock recall drills |
| `features/sales/outward/note-pages.tsx`, `api.ts` | Reason code is required on a credit note |
| `features/party/party-details-card.tsx`, `form-values.ts`, `party-options.ts` | Supplier "TDS Section" and "Agreed Payment Days" fields |
| `features/purchase/suppliers/`, `features/sales/customers/form-mapping.ts` | Mapping and types for those two fields |
| `features/purchase/purchase-bills/` | "TDS Section" on the bill form, and the new MSME payment limit rule |
| `features/purchase/types.ts` | Types for the new supplier fields |
| `features/master-data/items/` | "Minimum Price" on the item sales section |
| `components/layout/nav-items.ts`, `admin-sidebar.tsx`, `header-breadcrumbs.tsx` | Reports menu with groups, and top level entries without icons |
| `features/pwa/mobile-shell.tsx` | Menu key fix for the new top level entry |
| `features/auth/route-permissions.ts` | Route rights for the new pages |
| `routeTree.gen.ts` | generated file, no hand changes |

## Why

The business report list was mostly missing from the app. The screens mirror the backend report endpoints in the matching backend PR.

## How

**One pattern for every report**: a server side table with search, filters, header date range, refresh, and CSV, XLS and PDF export. Export reads every matching row, not only the page shown.

**Reports home page**: cards are grouped automatically from the menu entries, so a new report only needs a menu entry.

**Daily Dashboard is the exception**: it has a single date field, five figure cards and short lists instead of one table. Its export holds the headline figures only.

**MSME limit**: 15 days when there is no written agreement, otherwise the agreed days up to 45, and only for Micro and Small suppliers. Before this it was a flat 45 days.

## Decisions made

**Price History search takes several words.** Each word must match, so a customer name plus an item code narrows to one pair. I did not add separate customer and item pickers.

**Daily Dashboard lists stop at 10 rows per section.** The card shows the full count.

## Bugs found while testing (already there before, not fixed here)

**1. Lint error in `features/purchase/purchase-bills/purchase-bill-form-page.tsx` near line 383.** It sets state inside an effect. It was there before this change and affects only lint.

## Notes

- The branch also contains merged work from `feat/new-order-flow` (dispatches, packing lists, challans and more). That work is not described here.
- This needs the matching backend PR and its migrations.

## Next steps

- Open each new page in a browser with real data and check columns, filters and exports.
- Add the screens for the five reports left out, if they are still wanted.

## Test plan

**Automated tests (none for these screens):**
- [x] `npm run build`: passes
- [ ] `eslint` on the files changed by this PR: one error, the older one listed above

**Manual checks (local):**
- [ ] Open the new report pages and entry screens in a browser - not done, only the build and lint cover them

# 2026-12-22 - feat/e2e-suite-phases-1-6 (eyegen-e2e-tests)

## Summary

Added end-to-end Playwright API and UI test coverage for Eyegen ERP across Phases 1 through 6: Purchase (material indents, GRN with IQC, purchase returns, purchase bills/payments, supplier CRUD/control/TDS), Users/Roles/Permissions, Inventory lifecycle, Production & Quality depth, Reports reconciliation, and UI forms. All Phase 1, 4, and 5 specs pass; Phase 2 and Phase 3 each uncovered one pre-existing application bug (`EYEGEN-009`, `EYEGEN-010`); Phase 6 UI forms are partially complete and stopped mid-run at user request.

**Phases 7–10 (Expenses, remaining sales edge cases, settings/notifications/mobile, integrations refusal, and final full-suite run) are not included on purpose** — work was paused after Phase 6 to continue in the next session.

## What changed

| File | Change |
|---|---|
| `tests/purchase/material-indent.api.spec.ts` (new) | Material indent lifecycle (GENERAL & MANUFACTURING), MO consolidation, stock snapshot, partial approval, return/reject/cancel, PR generation, and status/quantity refusals |
| `tests/purchase/goods-receipt-qc.api.spec.ts` (new) | GRN into `RM_QUARANTINE`, IQC approve/reject, auto `QC_COMPLETED`, `move-to-stock`, `move-rejected`, over-receipt/location refusals, and stock balance checks |
| `tests/purchase/purchase-return.api.spec.ts` (new) | `QC_REJECTED` & `ACCEPTED_STOCK` returns, `eligible-grns`, approve/reject/dispatch/cancel, quantity limits, and stock balance effect |
| `tests/purchase/purchase-bills.api.spec.ts` (new) | `PUT bills/:id`, 3-way match, mismatch approval, bill payments & cancel, and independent subtotal/GST/TDS/roundOff calculation |
| `tests/purchase/supplier-control-tds.api.spec.ts` (new) | Supplier CRUD, duplicate GSTIN/PAN, approval & `reviewBy`, activate/deactivate, balance, `supplier-control`, and TDS/RCM calculation |
| `tests/auth/users-roles.api.spec.ts` (moved from `drafts-unfinished/`) | Role CRUD & permission matrix, user create/deactivate, restricted-member 403/200 checks, live permission updates, password reset & anonymous 401 checks |
| `src/core/aes-helpers.ts` (moved from `drafts-unfinished/`) | Helper utilities for auth/expense/settings specs |
| `tests/inventory/inventory-lifecycle.api.spec.ts` (moved from `drafts-unfinished/`) | Opening stock, lot generation, tracking details, balances, movement trail, and reservations |
| `src/core/invprod.ts` (moved from `drafts-unfinished/`) | Helper utilities for inventory/production/quality/report specs |
| `tests/production/production-quality-depth.api.spec.ts` (new) | MO lifecycle & refusals, material issue, stage execution, scrap/rejection, machine assignment & `ON_HOLD`, IPQC & FQC templates/inspections |
| `tests/reports/reports-reconciliation.api.spec.ts` (new) | Independent reconciliation of sales, receivables, purchase, payables, and inventory reports against created documents, `dateFrom`/`dateTo` empty ranges, and pagination |
| `tests/ui/master-forms.ui.spec.ts` (moved from `drafts-unfinished/`) | UI form validation, create, list, edit, duplicate, and deactivate for 6 master forms |
| `src/core/ui-forms.ts` (moved from `drafts-unfinished/`) | UI form/table helpers (`searchFor` updated with debounce settle wait) |
| `tests/ui/main-forms.ui.spec.ts` (new) | UI form validation, create, list, and edit for Supplier, Item, Purchase Order, Quotation, Sales Order, and Invoice |

## Why

To close the remaining ~40% E2E coverage gaps in Eyegen ERP, verify business rules directly against the backend/frontend code, and record any real application bugs without modifying application source code.

## How

- **Independent calculations**: All expected totals (purchase bills, TDS/RCM, report reconciliations) are computed independently in the tests rather than copying API responses.
- **Dynamic test data**: Every spec creates its own `RUN_TAG`-prefixed records dynamically and runs only against the dedicated `Playwright Testing` tenant.
- **Single-spec runs**: Each spec was typechecked with `npx tsc --noEmit` and run individually against the suite's own backend (`:5055`) and Vite (`:5175`) servers.

## Bugs found while testing (already there before, not fixed here)

**1. EYEGEN-009 (auth / director — `PATCH /director/users/:id`).** Reassigning a user's role does not revoke their old permissions on an active session because `auth.middleware.ts:36,95` reads `payload.role` from the JWT without checking `app_user` or revoking active tokens.
**2. EYEGEN-010 (inventory — `POST /inventory/reservations`).** Creating a reservation with an unknown `manufacturingOrderId` returns HTTP 500 `INTERNAL_SERVER_ERROR` because `inventory-reservation.service.ts:75-87` does not validate the MO or catch foreign-key violations.

## Next steps

- Fix remaining selector/409-error handling in `tests/ui/master-forms.ui.spec.ts` and finish running `tests/ui/main-forms.ui.spec.ts` (Phase 6).
- Complete Phases 7–10 (Expenses, remaining sales edge cases, settings/notifications/mobile, integrations refusal, and final full-suite run).

## Test plan

**Automated tests:**
- [x] `tests/purchase/material-indent.api.spec.ts`: 8 passed (`signin` + 7)
- [x] `tests/purchase/goods-receipt-qc.api.spec.ts`: 6 passed (`signin` + 5)
- [x] `tests/purchase/purchase-return.api.spec.ts`: 6 passed (`signin` + 5)
- [x] `tests/purchase/purchase-bills.api.spec.ts`: 6 passed (`signin` + 5)
- [x] `tests/purchase/supplier-control-tds.api.spec.ts`: 6 passed (`signin` + 5)
- [ ] `tests/auth/users-roles.api.spec.ts`: 69 passed, 1 failed (`EYEGEN-009`), 6 did not run (serial abort)
- [ ] `tests/inventory/inventory-lifecycle.api.spec.ts`: 26 passed, 1 failed (`EYEGEN-010`), 5 did not run (serial abort)
- [x] `tests/production/production-quality-depth.api.spec.ts`: 6 passed (`signin` + 5)
- [x] `tests/reports/reports-reconciliation.api.spec.ts`: 6 passed (`signin` + 5)
- [ ] `tests/ui/master-forms.ui.spec.ts`: 19 passed, 6 failed, 12 did not run (selector/409 fixes needed)
- [ ] `tests/ui/main-forms.ui.spec.ts`: Supplier form passed; stopped mid-rerun on Item form
- [x] `npx tsc --noEmit`: passed before each run

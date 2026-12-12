# 2026-11-30 - sales-dispatch-and-invoice-fixes (backend)

## Summary

Fixes six backend issues across Sales, Dispatch, Proforma Invoice, Final Invoice, Order Booking, and Currency master data:
- Validates Dispatch date query/body parameters and UUID path parameters with Zod, and switches `todayIso()` to `Asia/Kolkata` (IST) instead of UTC.
- Locks non-Draft Proforma Invoices from direct overwrite unless an approved change request is open.
- Re-checks Final Invoice remaining balance and status under the `FOR UPDATE` row lock before adding `collected_amount` to prevent concurrent overpayment.
- Adds a database migration ensuring `INR` exists and is active in `master.currency`.
- Matches Fabrication by either `work_center_code` (`FAB`) or `work_center_name` (`FABRICATION`, case-insensitive) in `assertFabricationSizeRules`.

## What changed

| File | Change |
|---|---|
| `src/modules/dispatch/dispatch.schema.ts` | Added `isValidIsoDate` calendar check, `optionalQueryDateField` for `fromDate`/`toDate`, and `.uuid()` validation on `dispatchIdParamSchema`, `gatePassIdParamSchema`, and `postponeRequestIdParamSchema`. |
| `src/modules/dispatch/dispatch-progress.ts` | Added shared `todayIso(now)` using `Asia/Kolkata` timezone. |
| `src/modules/dispatch/dispatch.service.ts` | Switched to shared `todayIso` from `dispatch-progress.ts`. |
| `src/modules/dispatch/dispatch-shipment.service.ts` | Switched to shared `todayIso` from `dispatch-progress.ts`. |
| `src/modules/dispatch/dispatch-validation.test.ts` (new) | Added unit tests for Dispatch date/UUID Zod validation and `todayIso()` IST behavior. |
| `src/modules/proforma-invoice/pi-change-request.service.ts` | Updated `savePiEdit` to reject any non-`DRAFT` PI without an open approved change request (`ConflictError`). |
| `src/modules/final-invoice/final-invoice.repository.ts` | Updated `insertFinalInvoicePaymentInTx` to re-check status and `REMAINING_SQL` under `FOR UPDATE OF fi` before incrementing `collected_amount`. |
| `src/modules/order-booking/order-booking.service.ts` | Updated `assertFabricationSizeRules` to match Fabrication by `work_center_code` or `work_center_name`. |
| `src/database/migrations/213_ensure_inr_currency_active.sql` (new) | Idempotent migration to insert `INR` or set `is_active = TRUE` in `master.currency`. |

## Why

- Unvalidated date strings and non-UUID IDs in Dispatch triggered PostgreSQL 500 errors, and UTC `todayIso()` rejected same-day dispatches between 00:00 and 05:30 IST.
- `savePiEdit` only checked `status === "CONFIRMED"`, allowing `PUT /:id` to overwrite `CLOSED`, `CANCELLED`, or `DECLINED` PIs.
- `recordFinalInvoicePayment` checked remaining balance before opening the transaction, allowing concurrent payment requests to overpay the invoice.
- Local/reset databases without active `INR` in `master.currency` failed Order Booking creation with `Unknown or inactive currency: INR`.
- `assertFabricationSizeRules` relied strictly on `work_center_code === "FAB"`, which failed when `master.work_center.code` differed across databases.

## How

**Dispatch validation & IST**: `isoDateField` validates `YYYY-MM-DD` format and calendar validity (`Date.parse` + ISO round-trip). `todayIso()` formats `new Date()` with `Intl.DateTimeFormat("en-CA", { timeZone: "Asia/Kolkata" })`.

**PI edit lock**: `savePiEdit` checks `existing && existing.status !== "DRAFT" && !existing.change_open` before running `createProformaInvoice`.

**Concurrent payment guard**: `insertFinalInvoicePaymentInTx` selects `REMAINING_SQL AS remaining_amount` with `FOR UPDATE OF fi` and throws `BadRequestError` (`FINAL_INVOICE_AMOUNT_EXCEEDS_REMAINING`) if `amount > due + 0.005`.

**Fabrication name fallback**: `assertFabricationSizeRules` checks `work_center_code?.trim().toUpperCase() === "FAB" || work_center_name?.trim().toUpperCase() === "FABRICATION"`.

## Test plan

**Automated tests (50 passing):**
- [x] `src/modules/dispatch/dispatch-validation.test.ts`: 7/7 tests passing (invalid query dates, empty query dates, non-UUID params, invalid calendar dates, `todayIso()` between 00:00 and 05:30 IST).
- [x] `node --import tsx --test --test-concurrency=1 "src/**/*.test.ts"`: 50/50 tests passing across 6 suites.
- [x] `.\node_modules\.bin\tsc.cmd --noEmit`: exited with code 0.

**Manual checks (local):**
- [ ] Run `npm run migrate` to apply `213_ensure_inr_currency_active.sql` and verify Order Booking creation with `INR`.

# 2026-12-08 - invoice-approval-remarks-and-enquiry-view-rights (backend)

## Summary

This PR adds a dedicated `approval_remarks` column on `invoice.final_invoice` so Final Invoice approval remarks no longer overwrite payment remarks, and updates `GET /api/enquiries/:id` so users with `ORDER_BOOKING_VIEW` rights can open linked enquiry details from Order Booking without needing `ENQUIRY_VIEW`.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/229_final_invoice_approval_remarks.sql` (new) | Adds `approval_remarks VARCHAR(500)` column to `invoice.final_invoice`. |
| `src/modules/final-invoice/final-invoice.repository.ts` | Updates `recordFinalInvoiceApproval` to write `$2` into `approval_remarks` instead of overwriting `remarks`. |
| `src/modules/final-invoice/final-invoice.types.ts` | Adds optional `approval_remarks` field to `FinalInvoiceRow`. |
| `src/modules/enquiry/enquiry.routes.ts` | Changes `GET /:id` permission middleware from `requireRight(Permission.ENQUIRY_VIEW)` to `requireAnyRight([Permission.ENQUIRY_VIEW, Permission.ORDER_BOOKING_VIEW])`. |
| `tests/enquiry-route-rights.test.ts` | Adds assertion verifying `GET /:id` accepts both `ENQUIRY_VIEW` and `ORDER_BOOKING_VIEW`. |

## Why

Approving a Final Invoice previously updated `remarks = COALESCE($2, remarks)`, which replaced the payment remarks recorded during invoice creation. Storing approval remarks in their own column keeps both remarks intact. On Order Booking, users opening the linked enquiry detail popup received 403 Forbidden if they lacked `ENQUIRY_VIEW`, even though they only needed read access to that single linked enquiry.

## How

**Separate approval remarks column**: Migration `229_final_invoice_approval_remarks.sql` adds `approval_remarks` to `invoice.final_invoice`, and `recordFinalInvoiceApproval` writes the approver's remarks to `approval_remarks` while leaving `remarks` untouched.

**Scoped enquiry read access**: `GET /api/enquiries/:id` uses `requireAnyRight([Permission.ENQUIRY_VIEW, Permission.ORDER_BOOKING_VIEW])`. The enquiry list route (`GET /`) and all write routes stay restricted to `ENQUIRY_*` permissions.

## Test plan

**Automated tests:**
- [x] `npx tsx --test tests/enquiry-route-rights.test.ts`: Passed (1 suite, 1 test passing), verifying `GET /:id` metadata includes both `ENQUIRY_VIEW` and `ORDER_BOOKING_VIEW`.
- [x] `npx tsc --noEmit`: Passed with 0 errors.

**Manual checks (local):**
- [ ] Run migration `229_final_invoice_approval_remarks.sql` against the target database and verify approving a Final Invoice preserves `remarks` and populates `approval_remarks`.
- [ ] Verify a user with `ORDER_BOOKING_VIEW` (and without `ENQUIRY_VIEW`) can fetch `GET /api/enquiries/:id` while `GET /api/enquiries` still returns 403.

# 2026-12-24 - pi-exception-approval (backend)

## Summary

Before, Admin could not approve a PI until the advance was paid. This PR adds Exceptional Approval: Admin approves with a reason, and the customer pays the advance later. Final Invoice payment is blocked until that advance is recorded. Editing a PI also no longer overwrites the stored advance. The type check passes, but the flow was not tried against a running server.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/322_pi_exception_approval.sql` (new) | Adds who approved, when, why and the amount due to `invoice.proforma_invoice`. |
| `src/modules/proforma-invoice/proforma-invoice.schema.ts`, `.service.ts`, `.repository.ts` | Takes `exceptionReason` on Admin approval, and allows the advance to be recorded after approval. |
| `src/modules/proforma-invoice/pi-change-request.service.ts` | Saving a PI edit no longer saves the advance from the form. |
| `src/modules/final-invoice/final-invoice.repository.ts`, `.service.ts`, `.types.ts` | Returns `advance_pending` and rejects payment while it is true. |

## How

**Same approval, one extra field**: when `exceptionReason` is sent, the PI is approved without a payment. The agreed advance stays as it is, so the Final Invoice still bills only the balance.

**Later payment**: once the advance is fully recorded in PI Status, `advance_date` is set and Final Invoice payment opens.

## Notes

- This branch also carries Pravin's `feat/indent-purchase` commits (delivery surcharge, vehicle and driver ownership, migrations 323 to 325). They are not described here.
- The unpaid advance is not part of the Final Invoice balance. It is collected from PI Status.

## Test plan

**Automated tests (not run):**
- [x] `npx tsc --noEmit -p .`: passes

**Manual checks (local):**
- [ ] Exceptional Approval, then record the advance, then pay the Final Invoice - not tried
- [ ] Edit a PI and confirm the advance is unchanged - not tried

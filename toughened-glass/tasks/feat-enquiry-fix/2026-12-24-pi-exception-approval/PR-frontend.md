# 2026-12-24 - pi-exception-approval (frontend)

## Summary

Before, Admin could not approve a PI until the advance was paid. This PR adds an Exceptional Approval action for customers who will pay later. Final Invoice payment stays disabled until that advance is recorded. The type check passes, but the screens were not checked live.

## What changed

| File | Change |
|---|---|
| `src/features/pi-status/components/pi-status-table.tsx` | New Exceptional Approval action. Record Payment stays available after it. |
| `src/features/pi-status/components/approve-party-modal.tsx` | Exception mode: reason is required and the payment section is hidden. |
| `src/features/pi-status/pi-status-page.tsx`, `api.ts`, `queries.ts`, `types.ts`, `components/record-pi-payment-modal.tsx` | Sends the reason and lets the later advance be recorded. |
| `src/features/final-invoices/api.ts`, `types.ts`, `components/final-invoices-table.tsx` | Payment is disabled while the PI advance is pending. |
| `src/features/pwa/final-invoices/mobile-final-invoice-detail.tsx` | Same rule on mobile. |
| `src/features/invoices/create-proforma-invoice.tsx` | A saved PI again loads the advance terms cached in the browser. |

## Notes

- Exceptional Approval is on the desktop PI Status page only.
- This branch also carries Pravin's `feat/indent-purchase` commits (delivery surcharge, vehicle and driver ownership). They are not described here.

## Test plan

**Automated tests (not run):**
- [x] `npx tsc -b --noEmit`: passes

**Manual checks (local):**
- [ ] Exceptional Approval from PI Status, then Record Payment - not tried
- [ ] Final Invoice payment button disabled, then enabled after the advance - not tried

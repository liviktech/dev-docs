# 2026-12-07 - payment-record-fields (frontend)

## Summary

The PI, Final Invoice and Purchase payment screens had an "+ Add Payment Mode" button, Card asked only for "paid by" and "received by", and UPI IDs had to be typed. This PR removes the button, makes Card ask for bank details, turns the company UPI ID into a dropdown, adds remarks and UPI app to purchase payments, and removes Payment Terms from the Master Data menu (commit `9a99e57d`, which also holds some other changes, see "Other changes in the same commit").

Checked with `npx tsc -b` (clean). The screens were not walked through in the running app for this write-up.

**The Payment Terms page itself is not deleted on purpose** - see "Decisions made" below. This was a choice, not a miss.

## What changed

| File | Change |
|---|---|
| `src/features/payment-details/payment-details-fields.tsx` | PI and Final Invoice (web and mobile): "+ Add Payment Mode" removed. Sender account is optional, not preselected, and its empty card says to use Remarks if there is no bank account. Card shows the sender and receiver bank cards. Receiver UPI ID is a dropdown, with the receiver account card shown when the ID belongs to a company account. Remarks is a textarea. |
| `src/features/inventory/components/purchase-payment-dialog.tsx` | "+ Add Payment Mode" removed. Card asks for bank details. Remarks textarea and Remarks history column. UPI App dropdown with "+ Add UPI App". Sender UPI ID is a dropdown of company UPI IDs with the default preselected. |
| `src/features/pwa/inventory/purchase-payment-sheet.tsx` | The same Card, Remarks and UPI changes for mobile. |
| `src/features/inventory/purchase-types.ts` | Types for remarks, UPI app and the new payment options. |
| `src/features/inventory/components/purchase-edit-requests-dialog.tsx` | Labels for "Remarks" and "UPI App". |
| `src/features/bank-accounts/types.ts` | `upiId` added to the bank account types and payload. |
| `src/features/company/company-bank-accounts.tsx` | UPI ID field, shown and required when UPI is ticked. |
| `src/components/layout/nav-items.ts`, `src/features/auth/accessible-routes.ts` | Payment Terms removed from the menu and from the list of landing pages. |

## Other changes in the same commit

These are in `9a99e57d` but were not part of the payment work. They are listed from the diff only and were not tested for this write-up. Please review them separately.

| File | Change |
|---|---|
| `src/features/company/company-page.tsx`, `company-section-heading.tsx` | Company Profile basic details redesigned into cards. The UPI QR uses the primary account's UPI ID first. A registered address can be opened in a details dialog. |
| `src/features/company/company-bank-accounts.tsx` | Account details dialog, "Make Primary" moved into the row menu, UPI column shows Enabled or Disabled. |
| `src/features/pwa/master/mobile-company.tsx` | Mobile UPI QR uses the primary account's UPI ID first and prints the ID under it. |
| `src/features/inventory/customer-material-tab.tsx`, `src/features/pwa/inventory/customer-material-tab.tsx` | "Customer" wording changed to "Party", plus formatting. |
| `src/components/ui/multi-code-cell.tsx`, `src/features/inventory/stock-tab.tsx`, `src/features/pi-status/components/pi-status-table.tsx`, `src/features/production-plan/production-plan-panel.tsx` | Long code lists in the popover now scroll. |

## Why

The user asked for these on the Record Payment screens. Parties often have no bank account saved, so a payment must be savable with only a note in Remarks.

## How

**Card reuses the bank layout**: the server says which field set a mode uses, so the forms show the bank cards for Card without a separate Card layout.

**UPI ID choices**: the UPI IDs of the company bank accounts come first, then the one on the Company Profile, with repeats removed.

**Add UPI App**: the purchase screens use the same UPI app dialog and list as PI and Final Invoice.

## Decisions made

**Payment Terms is only hidden.** It is gone from the menu, but `/admin/payment-terms` still opens by URL.

**Sender account is not preselected on PI and Final Invoice.** The user wants the "Select bank" text until one is picked. The purchase Sender UPI ID is the opposite, it preselects the primary one, also as asked.

## Notes

- Needs the backend of this branch with migrations 226 to 228 (see `PR-backend-payment-modes.md`).
- The Receiver UPI ID and Sender UPI ID dropdowns are empty until a UPI ID is added under Company Profile (bank account or profile).
- In the mobile Customer Material lot sheet one label still says "Customer" while the rest now says "Party".
- A later commit on the branch (`96ca1c3a`, `booking-header-form.tsx`) is not covered by this document.

## Test plan

**Automated tests:**
- [x] `npx tsc -b`: clean
- [ ] Unit or UI tests - none were written or run for this change

**Manual checks (local):**
- [ ] PI and Final Invoice: save a Bank Transfer and a Card payment with no sender account - not tried
- [ ] PI and Final Invoice: pick a Receiver UPI ID and see the receiver card - not tried
- [ ] Purchase payment on web and mobile: Card, UPI (app and sender ID) and Remarks, then check the history - not tried
- [ ] Company Profile: add a UPI ID to a bank account and see it offered on the payment screens - not tried
- [ ] Master Data menu no longer shows Payment Terms - not tried

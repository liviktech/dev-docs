# 2026-12-07 - payment-record-fields (backend)

## Summary

On the PI and Final Invoice payment forms a sender bank account was forced for a bank transfer, and Card recorded only "paid by" and "received by". Purchase payments had no remarks and no UPI app, and a bank account could say it accepts UPI but had nowhere to keep the UPI ID. This PR adds the data and API support for all of these (commit `1d21e34`).

Checked with `npx tsc --noEmit -p .` (clean). The migrations and endpoints were not run for this write-up.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/226_bank_account_upi_id.sql` (new) | Adds `upi_id` to `master.bank_account`. |
| `src/database/migrations/227_purchase_payment_remarks.sql` (new) | Adds `remarks` to `inventory.inventory_purchase_payment_txn`. |
| `src/database/migrations/228_purchase_payment_upi_app.sql` (new) | Adds `upi_app` to the same table. |
| `src/modules/master/bank-account/bank-account.{schema,types,repository}.ts` | `upiId` is accepted (max 100), saved and returned. |
| `src/modules/payment-detail/payment-detail.schema.ts` | Card now records the Bank Transfer fields. |
| `src/modules/payment-detail/payment-detail.service.ts` | Sender account is no longer required for Bank Transfer or Card (receiver still is). Company accounts return `upiId`. Old Card rows with "paid by" still show as cash fields. |
| `src/modules/inventory-purchase/inventory-purchase.schema.ts` | Card records the Bank Transfer fields. New `remarks` and `upiApp`. `upiApp` is required for UPI. |
| `src/modules/inventory-purchase/inventory-purchase.service.ts` | Payment options now return `upiApps`, `companyUpiIds` and `defaultUpiId`. History returns remarks and the UPI app. |
| `src/modules/inventory-purchase/inventory-purchase.repository.ts` | Saves and reads `remarks` and `upi_app`. Company accounts return their UPI ID only when UPI is enabled. |
| `src/modules/inventory-purchase/inventory-purchase.types.ts` | New `PurchasePaymentOptions` type and the new fields. |
| `src/modules/inventory-purchase/purchase-edit-request.{repository,service}.ts` | Payment edit requests carry `remarks` and `upiApp`. |
| `src/modules/proforma-invoice/proforma-invoice.routes.ts` | People who can add or edit purchase payments can also add a UPI app. |

## Why

These were asked for on the Record Payment screens of PI, Final Invoice and Purchase. Many parties have no bank account saved, so the sender had to become optional.

## How

**Card follows Bank Transfer**: one mapping function per module turns `CARD` into the `BANK_TRANSFER` field set, so validation, saving and history all follow it.

**Old Card payments stay readable**: a saved Card payment that holds "paid by" is still returned with the cash details.

**UPI ID is not wiped by old forms**: when a bank account update does not send `upiId`, the stored value is kept.

**Which UPI ID is preselected on a purchase payment**: the primary bank account's UPI ID, and if it has none, the one on the Company Profile.

## Decisions made

**UPI ID is stored per bank account.** The user chose this over a separate list of UPI IDs.

**Purchase Card is stricter than PI and Final Invoice Card.** On a purchase it follows the purchase bank transfer rules, including the reference / UTR number. The optional sender change was made only for PI and Final Invoice.

## Notes

- Run `npm run migrate` before using this. It applies 226 to 228 and any other pending migrations.
- `upiApp` is now required for a UPI purchase payment, so the frontend of this branch must be deployed with it.
- The server does not check the format of a UPI ID.
- Editing an old Card purchase payment will ask for the bank transfer details, since Card now needs them.

## Test plan

**Automated tests:**
- [x] `npx tsc --noEmit -p .`: clean
- [ ] Unit or API tests - none were written or run for this change

**Manual checks (local):**
- [ ] Run migrations 226 to 228 - not run for this write-up
- [ ] Record a PI and a Final Invoice bank transfer with no sender account - not tried
- [ ] Record a purchase payment in Card and in UPI, then open the history - not tried
- [ ] Save a bank account with a UPI ID, then update it from a screen without that field and check the ID stays - not tried

# 2026-11-30 - feat-bug-fixes (frontend)

## Summary

Adds reusable validation helpers and input components for Account Number, SWIFT Code, Phone/Mobile Number, and Pincode, and integrates them across Customer, Supplier, and Company Profile forms. Also normalizes global typography in `index.css` so table cells, amount columns, and form fields match the Sales Orders customer column style at `0.8125rem` (`font-weight: 500`, `#0f172a`), while keeping the side navbar and status badges unchanged.

## What changed

| File | Change |
|---|---|
| `src/lib/validation/contact-bank-validation.ts` (new) | Reusable validation functions and regex patterns for account number (9–18 digits), SWIFT code (8 or 11 chars), phone number (10 digits), and pincode (6 digits starting with 1–9 for India, postal fallback for other countries). |
| `src/components/ui/validated-inputs.tsx` (new) | Reusable `AccountNumberInput`, `SwiftCodeInput`, `PhoneInput`, and `PincodeInput` components wrapping `Input` with input sanitization, `maxLength`, and `inputMode`. |
| `src/features/party/party-form.tsx` | Replaced inline `PHONE_PATTERN` with `PhoneInput` and `validatePhoneNumber` for `phone` and `workPhone`; added `validatePincode` to `validateBilling`. |
| `src/features/party/party-fields.tsx` | Replaced `Input` with `PincodeInput` for `pinCode` in `AddressFields`. |
| `src/features/party/party-bank-tab.tsx` | Used `AccountNumberInput`, `SwiftCodeInput`, `validateAccountNumber`, and `validateSwiftCode` with inline field errors. |
| `src/features/master-data/company-profile/company-profile-form.ts` | Added `validatePhoneNumber`, `validatePincode`, and `validateAccountNumber` checks in `validateProfile`. |
| `src/features/master-data/company-profile/profile-parts.tsx` | Wired `PhoneInput` and `PincodeInput` into `Item` for `phone` and `pincode` fields. |
| `src/features/master-data/company-profile/bank-accounts-card.tsx` | Used `AccountNumberInput` and `validateAccountNumber` in `AccountEditor` for `accountNo`. |
| `src/index.css` | Added unlayered global typography rules for `body`, table cells, form controls, and amount/monospace elements (`0.8125rem`, `font-weight: 500`, `--app-font`), excluding side navbar and status badges. |

## Why

Customer, Supplier, and Company Profile forms lacked consistent validation and input restrictions for account numbers, SWIFT codes, phone numbers, and pincodes. Additionally, font size, weight, and color varied unevenly across tables, amount columns, and forms.

## How

**Shared validation utilities**: `contact-bank-validation.ts` centralizes format rules so both `react-hook-form` (`PartyForm`) and custom state/form validators (`PartyBankTab`, `validateProfile`) use the exact same rules.

**Sanitized input components**: `validated-inputs.tsx` strips disallowed characters on input (digits-only for account numbers and Indian pincodes, letters-only for the first 6 characters of SWIFT codes and alphanumeric for characters 7–11, and no alphabets in phone/mobile fields).

**Unlayered typography rules**: Placed the global font rules outside `@layer base` in `index.css` so they override Tailwind utility classes on table cells and form elements, while keeping amount colors intact and excluding `aside`, `nav`, `[data-sidebar]`, `[data-slot="badge"]`, and `.badge`.

## Test plan

**Automated tests:**
- [x] `npx tsc --noEmit` in `eyegen-tool-frontend`: Passed with exit code `0`.

**Manual checks (local):**
- [ ] Verify Customer, Supplier, and Company Profile forms reject invalid account numbers, SWIFT codes, 10-digit phone numbers, and pincodes starting with `0`.
- [ ] Verify table columns, amount columns, and forms render with unified `0.8125rem` `font-medium` styling while side navbar and status badges remain unchanged.

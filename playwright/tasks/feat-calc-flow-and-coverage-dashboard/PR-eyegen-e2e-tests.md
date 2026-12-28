# 2026-12-28 - calc-flow-and-coverage-dashboard (eyegen-e2e-tests)

## Summary

The Eyegen sales calculation tests stopped at the quotation and the plain invoice. Invoices whose prices include GST, invoices with several GST rates, foreign currency invoices, an advance set against an invoice, an order billed in two parts and the proforma amount had no test. The same was true for a mixed GST quotation, a consignment challan and the transporter bill. Also, the dashboard listed calculation tests with no sign of where they sit in the business flow, and no way to see which money figures of each document are not tested yet. This PR adds the nine missing calculation tests and a shared helper that builds the order, pick, pack and invoice chain, and adds a flow view and a coverage view to the dashboard.

## What changed

| File | Change |
|---|---|
| `src/core/invoice-chain.ts` (new) | Helper that builds what an invoice test starts from: a customer (rupee or foreign currency), stocked items, a confirmed sales order (price includes GST, charges, several lines), and part by part picked, packed and verified packing lists. Also makes the invoice and records an advance receipt. |
| `tests/calculations/calc-invoice-gaps.api.spec.ts` (new) | CALC-IINC (price includes GST), IMIXL (three lines at three GST rates), IFX (dollar invoice and exchange rate), IADV (advance set against the invoice), IPART (order billed in two parts), IPRO (proforma by share or exact amount). |
| `tests/calculations/calc-sales-documents.api.spec.ts` (new) | CALC-QMIX (three line quotation), CHAL (consignment challan settled by invoicing and returning), TBILL (transporter bill totals the dispatch amounts). |
| `dashboard/server/calc-inputs.json` | Inputs and help text for the new cases (IINC, IMIXL, IFX and the rest). |
| `dashboard/server/calc-flow.json` (new) | Where each calculation test sits in the Sales and Purchase flows (stage, document, where the values are typed). |
| `dashboard/server/calc-coverage.json` (new) | Which money and GST figures of each document have a calculation test, and which do not. |
| `dashboard/server/cases.json` | Regenerated case list (a single line file, so the diff is one line). |
| `dashboard/server/index.mjs` | Reads `calc-flow.json`, adds `/api/coverage`, adds a `doc` filter and flow ordering to `/api/cases`, and sends flow info with `/api/calc-inputs`. |
| `dashboard/src/App.tsx` | Keeps the chosen document per group and passes it to the case list request. |
| `dashboard/src/SuitePage.tsx` | Shows the coverage table on the invoice group and passes the document filter down. |
| `dashboard/src/components/CaseTable.tsx` | "Filter by document" dropdown and a flow chip under each case title. |
| `dashboard/src/components/CalcInputs.tsx` | Shows the flow stepper above the calculation panel. |
| `dashboard/src/components/CoverageMatrix.tsx` (new) | The coverage table, with an "only gaps" switch. |
| `dashboard/src/components/FlowStepper.tsx` (new) | The flow chip ("Proforma Invoice, Step 2 of 6") and the stepper. |
| `dashboard/src/lib/flow.ts` (new) | Loads the flow data once and gives helpers to read it. |

## Why

The calculation tests are the check that the money figures are right, so every document in the sales flow needs one. These nine were the missing ones. The dashboard changes help the person reading the list: they can see at a glance which document and which step a calculation belongs to, and which figures still have no test. The same dashboard work was done for the Rubine repo.

## How

**One helper for the whole chain**: `invoice-chain.ts` creates the order and packs it in parts, so each test only says what is special about it (price includes GST, dollars, an advance, two parts).

**Figures are worked out by hand in the test**: each test rounds each line first and then adds, the same way the app does, and compares every stored figure (goods, GST, round off, total) to its own result.

**Flow data lives in a JSON file**: `calc-flow.json` is read by the dashboard server and sent to the page, so a new case only needs one entry there. A case with no entry is listed last and shows no chip.

**Same case ids**: the dashboard finds a case by the `CALC-<ID>:` start of its title, so the new tests keep that format.

## Notes

- The dashboard files are the same change as in the Rubine repo (`PR-rubine-e2e-tests.md`), only with Eyegen inputs and flow data.
- `git` reports line ending warnings for `dashboard/server/index.mjs` and `dashboard/src/SuitePage.tsx` (CRLF would become LF on the next git touch). The files were not converted here.

## Test plan

**Automated tests (not run while writing this document):**
- [ ] `tests/calculations/calc-invoice-gaps.api.spec.ts`: CALC-IINC, IMIXL, IFX, IADV, IPART, IPRO. Every stored invoice figure should match the hand worked figure.
- [ ] `tests/calculations/calc-sales-documents.api.spec.ts`: CALC-QMIX, CHAL, TBILL.
- [ ] Type check and build of the dashboard: not run.

**Manual checks (local):**
- [ ] Open the dashboard, Invoice group: the coverage table shows, the "Filter by document" dropdown lists the documents in flow order, and each case row shows its flow chip. Not checked yet.

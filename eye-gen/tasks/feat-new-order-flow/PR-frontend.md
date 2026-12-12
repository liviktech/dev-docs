# 2026-12-12 - new-order-flow (frontend)

## Summary

The screens only knew the old flow (lots fixed at confirm, delivery orders, a bill before goods arrive) and the Sales menu had grown to twelve items. This PR adds the screens for the new sales and purchase flows from the backend PR, and reorganises the menu. Sales is now Order, optional proforma and advance, Pick List, Packing List, Invoice, Dispatch, Delivered, with new pages for Packing Lists, Dispatch, Delivery Challans, Free Samples, and Returns and Notes. Purchase gets a Put-away list, PO approval, departments on indents, a reason when the lowest quote is not chosen, QC sample, and over-delivery.

The menu is now two sections. **Sales** has Customers, Quotations, Sales Orders, Invoices (tabs Invoices and Returns and Notes) and Receipts. **Delivery** has Pick and Pack (tabs Pick Lists and Packing Lists), Sales Dispatch (tabs Shipments and Old Delivery Orders) and Non-Sale Dispatch (tabs Delivery Challans and Free Samples). Old links and bookmarks keep working because every tab is still its own route.

I checked the screens in the browser against the local app. A full click through of every new screen was not done (see the test plan).

**Tally entries and e-invoice for credit and debit notes are not included on purpose** - see "Notes" below. This was a choice, not a miss.

## What changed

### Menu and layout
| File | Change |
|---|---|
| `src/components/layout/nav-items.ts` | New Delivery section, `tabs` on a menu entry, and `visibleNavSections()` so a tabbed entry shows when any tab is allowed and opens the first allowed one. |
| `src/components/layout/module-tabs.tsx` (new) | The tabs line shown above the list page of a tabbed entry. Each tab is its own route, so filters, date pickers and Create buttons keep working. |
| `src/components/layout/admin-sidebar.tsx`, `src/features/pwa/mobile-shell.tsx` | Use `visibleNavSections()`. |
| `src/components/layout/header-breadcrumbs.tsx` | The module crumb goes back to the tab you came from, not always the first tab. |

### Sales
| File | Change |
|---|---|
| `src/features/sales/sales-orders/sales-order-advance-card.tsx`, `sales-order-reserve-body.tsx` (new) | Advance card (needed amount, received, release for picking with a reason, create proforma) and the reserve step of a new-flow order. |
| `src/features/sales/sales-orders/*` (8 existing files) | Order stages Invoiced, Dispatched, Delivered, action buttons by stage, confirm dialog for the new flow. |
| `src/features/sales/status.ts` | `DISPATCHED` added, and the status pill reads the whole order so it can tell the stage. |
| `src/features/sales/pick-lists/*` (4 files) | Lots are chosen on the pick list, Create Packing List and Create Invoice buttons by flow. |
| `src/features/sales/packing-lists/*` (8 new files) | Packing list list, form, detail, box cards, couriers and cartons dialog. The Director can verify their own packing. |
| `src/features/sales/dispatches/*` (3 new files) | Dispatch list and detail, status moves, tracking link, proof of delivery. |
| `src/features/sales/invoices/*` (2 new, 9 existing) | Packing list picker on the invoice form, lots card, Create Dispatch button, Return or Note button. |
| `src/features/sales/outward/*` (6 new files) | Delivery challans, free samples, and returns and notes: list, create and detail pages. `helpers.tsx` holds the shared column and lot picker helpers. |
| `src/features/sales/components/print-button.tsx`, `shipment-link.tsx`, `use-goods-tax-charges.ts` (new) | Print button for PDFs, a link from a shipment to its source (delivery order, invoice, challan or sample), and the hook that splits freight across the goods GST rates while typing. |
| `src/features/sales/quotations/quotation-form-totals.tsx`, `invoices/invoice-totals-panel.tsx` | Freight GST split shown while typing. |
| `src/features/sales/delivery-orders/*` (3 files), `src/features/sales/customers/*` (2 files), `src/features/party/*` (2 files) | Old delivery orders stay usable for old orders. Default advance % on the customer. |
| `src/features/master-data/charges/*` (3 files) | "Takes the Goods' GST Rate" checkbox on a charge. |
| `src/routes/sales/*` (16 new) | Routes for packing lists, dispatches, challans, samples and notes (list, new, detail, edit where it applies). |

### Purchase
| File | Change |
|---|---|
| `src/features/purchase/controls/*` (6 new) | API calls, Department field, Approval Limit dialog, Put-away page, Approve Order button, QC sample dialog. |
| `src/features/purchase/purchase-orders/*` (4 files) | Orders waiting for approval show as "Waiting for Approval", with an Approve Order button. Action menu for Draft orders. |
| `src/features/purchase/goods-receipt-new-page.tsx`, `goods-receipt-detail-page.tsx`, `src/routes/purchase/goods-receipts_.new.tsx` | Receiving more than ordered asks for confirmation for users who have the right. QC sample action on a receipt line. |
| `src/features/purchase/material-indents/*` (3 files) | Department is required, past required dates are blocked. |
| `src/features/purchase/rfqs/*` (3 files) | Reason box when the accepted quote is not the lowest. |
| `src/features/purchase/purchase-bills/*` (1 new, 5 existing) | `billable.ts` loads what can still be billed from the receipts. The bill form works with the new flow. |
| `src/routes/purchase/put-away.tsx` (new) | Put-away route. |

### Shared
| File | Change |
|---|---|
| `src/features/auth/permissions.ts`, `route-permissions.ts` | New right codes and the right each new page needs. |
| `src/features/traceability/*` (3 files) | Challans and samples appear in the trace. |
| `src/routeTree.gen.ts` | Generated by the router plugin. Not edited by hand, no real change to review. |

## Why

The backend PR changes the flow, so the screens have to follow. The menu change was asked for after the first build: twelve Sales items were too many, so related pages became tabs and delivery related pages moved into their own menu.

## How

**Tabs without a new page**: each tab keeps its own route and page, and `ModuleTabs` is added at the top of those pages. I did not merge them into one `?tab=` page like Business Partners, because these pages have their own date pickers, header buttons and detail pages. A merged page would have lost them.

**One source for the menu**: `nav-items.ts` has the tabs for each entry, the sidebar, the phone menu and the breadcrumbs all read from it. A user only sees the tabs they have rights for, and an entry opens the first tab they can open.

**New-flow screens follow the order's flow**: buttons are chosen from the order's `flowVersion`. Old orders keep Delivery Order buttons, new orders get Pick List, Packing List, Invoice and Dispatch.

**Freight GST while typing**: the goods GST rate split is computed on the page with `use-goods-tax-charges.ts` from the same rule the backend uses, so the total shown matches the saved total.

## Decisions made

**Menu names.** Dispatch became "Sales Dispatch" with tabs Shipments and Old Delivery Orders, Sample Notes became "Free Samples", and challans plus samples became "Non-Sale Dispatch". The printed document titles (Delivery Challan, Sample Issue Note) did not change.

**Old Delivery Orders is kept as a tab.** It is only for orders made before the new flow. Once those are finished the tab is just history, so I did not remove it.

**Prefix match for the active tab.** My first version matched the exact path, so on `.../new` the tabs lost their selection, picked the first tab and sent you back to the list. Every Create button and every row click on the tabbed pages was broken. It now matches the path by prefix and always has a selected tab. I found this after the first build and fixed it in this PR.

## Bugs found while testing (already there before, not fixed here)

**1. The pick list new page shows an empty "Lots to Pick" table with no message when there is no stock.** It looks like it is still loading. This is the existing page layout.

**2. Server paged tables can look empty while the browser pane is hidden.** In the in-app preview pane, tables showed "1 - 3 of 3" but no rows until the pane was shown. It looked like a bug in my pages, but an older page I did not touch (Pick Lists) did the same. It looks tied to a timer in `DataTable` that does not run in a hidden pane. I did not confirm the cause in code.

## Notes

- Lint shows 80 problems (44 errors, 36 warnings). The same count as before this work, so nothing new was added.
- The users that should see the new pages need the new rights granted on the Roles screen: Challan, Returns and Notes (including QA), Samples, Departments, Over Receipt, Packing, Dispatch, Proforma and Release Picking. The Director has them.
- **Tally entries for returns, notes and samples are not included.** Credit and debit notes also still need an e-invoice for business customers. **Do not use the notes for real invoices until that is built.**
- A "FG Rejected Area" location set up as a normal finished goods location still shows up as a lot you can pick or sample. That is Master Data set up, not code.

## Next steps

- Add the e-invoice for credit and debit notes and the Tally entries.
- Add a clear "no stock available" message on the pick list new page.
- Click through every new screen once with a non-Director role.

## Test plan

**Automated tests (none added to the repo):**
- [x] `npx tsc -b`: clean.
- [x] `npm run lint`: 80 problems (44 errors, 36 warnings), same as before this work, so no new ones.
- [x] `npm run build`: passes.
- [ ] Component or end to end tests: none added, I did not write any.

**Manual checks (local, browser pane against the local app, Director login):**
- [x] Sidebar shows Sales (5 items) and Delivery (3 items). Each of the 8 tabs opens the right page and the header title matches the menu entry.
- [x] Create button opens its form on Pick Lists, Packing Lists, Delivery Challans, Free Samples, Invoices, Returns and Notes, and Old Delivery Orders (checked after the prefix match fix). Opening a challan and a note from their lists also works.
- [x] Delivery challan: created and issued from the screen. Returns and Notes list shows the three notes made by the tests. Put-away page lists the received lines. The general indent page shows the Department field. The PO list shows the Approval Limit button.
- [x] Sales order SO260001 detail shows the advance card with "Release for Picking", and after release the Create Pick List button is enabled. The pick list new page opens with the order chosen.
- [x] Quotation, invoice and customer forms load, and the customer form has Advance (%).
- [ ] Packing, invoice, dispatch and delivered screens for SO260001: the steps were done through the API, not by clicking through these screens in the browser.
- [ ] A login that is not the Director: not checked, so what each role sees in the tabs is untested.
- [ ] Freight GST split preview while typing and the rate switch: not clicked through on screen.
- [ ] Phone layout of the new menu and tabs: only a quick look at a phone width on the Pick Lists page, where the tabs showed correctly. The rest of the phone menu was not checked.

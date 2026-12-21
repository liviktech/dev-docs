# 2026-12-18 - sellable-packing (backend)

## Summary

Only finished goods could be sold, the packing list had no labels or settings, and item packing data did not exist. This PR lets OEM and Trading items be sold from the stock they are bought into, adds packing settings, item packing data and packing list labels, and allows the compliance fields on Trading items. The sales flow for a traded item and the packing flow were checked with real service calls on the local database, inside a transaction that was rolled back.

**Packing location and scan-to-pack are not included on purpose** - see "Next steps" below. The location changes how stock moves and needs the client's confirmation.

## What changed

| File | Change |
|---|---|
| `src/database/migrations/122_packing_settings.sql` (new) | `sales.packing_setting` table, transporter default service, unit weight and preferred carton on the item sales view. |
| `src/shared/constants/sellable.ts` (new) | Sellable item types (FG, OEM, TRD) and where their stock may be sold from. |
| `src/modules/master-config/item/item.schema.ts` | Item lookup takes `sellable=true`. |
| `src/modules/master-config/item/item.repository.ts` | Filters on the sellable types. |
| `src/modules/master-config/item/item-view.config.ts` | Unit weight and preferred carton fields. Regulatory section now applies to Trading items too. |
| `src/modules/sales/quotation/quotation.repository.ts` | Sellable check accepts OEM and Trading. |
| `src/modules/sales/quotation/quotation.service.ts`, `sales-order/sales-order.service.ts` | Error message only. |
| `src/modules/sales/sales-order/sales-order.repository.ts` | OEM and Trading stock can also be sold from approved raw material locations. |
| `src/modules/sales/sales-order/sales-order.picking.ts`, `invoice-exception/invoice-exception.service.ts` | Wording of "not sellable" errors. |
| `src/modules/sales/sample-issue/sample-issue.ts`, `shared/stock-out.ts` | Sample notes offer the same sellable stock. |
| `src/modules/production/material-issue/material-issue.repository.ts` | Does not take lots already picked for a sales order. |
| `src/modules/purchase/purchase-return/purchase-return.repository.ts` | Does not count picked lots as free to return. |
| `src/modules/sales/packing-master/packing-settings.ts` (new) | Read and save packing settings. |
| `src/modules/sales/packing-master/packing-master.ts` | Transporter default service. |
| `src/modules/sales/packing-list/packing-labels.ts` (new) | Address labels and box labels of a packing list. |
| `src/modules/sales/packing-list/packing-list.routes.ts` | `GET /:id/address-labels` and `GET /:id/box-labels`. |
| `src/modules/sales/packing-list/packing-list.service.ts` | Handling marks checked against settings, second-person rule follows the setting, estimated box weight. |
| `src/modules/sales/packing-list/packing-list.repository.ts`, `.schema.ts`, `.types.ts` | Item packing data on picked lines, free text handling mark names. |
| `src/modules/sales/delivery-order/address-labels.pdf.ts` | Extra label sizes, handling marks and transporter line. Delivery order labels keep the 100 x 150 size. |
| `src/shared/pdf/label-pages.ts` (new) | Places labels on 100 x 150, 100 x 100 or A4 four per sheet. |
| `src/modules/sales/sales.routes.ts` | Mounts `/sales/packing-settings`. |
| `src/shared/constants/handling-marks.ts` (removed) | The fixed list is replaced by the settings. |

## Why

These come from the client's item type sheet (Traded Goods and own-brand bought-out goods are sold) and the packing settings sheet.

## How

**Where stock is sold from**: finished goods only from finished goods locations. OEM and Trading items also from approved raw material, which is where a goods receipt puts them.

**Picked lots are protected**: because that location is shared with production and purchase returns, both now leave picked quantities alone.

**Settings**: one row per company. With no row, defaults apply (second-person check on, 100 x 150 labels, four starter marks).

**Estimated box weight**: empty carton plus packaging plus each item's unit weight. It is blank if any item in the box has no unit weight.

## Decisions made

**Packing list labels have their own builder.** The older box labels are built per manufacturing order and cannot label bought-in items.

**Second-person setting stays in the API.** It was removed from the screen on request and the screen sends the saved value back.

## Notes

- Run `npm run migrate` on deploy. Migration 122 is applied to the local database.
- OEM and Trading items made before this change may have "In Sales" unticked, so they will not appear until it is ticked.
- Device class, sterilisation and licence number still lock after approval, so existing approved items cannot fill them without a new revision.

## Next steps

- Packing location and scan-to-pack, after the client confirms.
- Decide whether blank locked fields can be filled once on approved items.

## Test plan

**Automated tests (no test suite in this repo):**
- [x] `npm run build`: passes
- [x] `npm run check:permissions`: no new unguarded packing routes

**Manual checks (local, service calls, rolled back):**
- [x] A stocked consumable temporarily made Trading went through sales order, confirm, pick, pack and invoice, stock 1600 to 1598
- [x] Trading item saved device class, sterilisation, licence and a country registration; changing class after approval was refused
- [x] Settings saved, unknown handling mark refused, estimated box weights 0.7, 0.7 and 0.45 kg, packer verified with the check off
- [x] Address and box labels generated in all three sizes and looked at
- [ ] Direct invoice and sample issue with OEM or Trading stock - not run
- [ ] Material issue and purchase return with a picked lot through their screens - only the queries were exercised

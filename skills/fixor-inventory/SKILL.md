---
name: fixor-inventory
description: Run a company's stock and warehouse work in Fixor. Check stock, reserve and release it, receive purchase orders, move stock between places and warehouses, count it, track lots and serials, set up locations, and release and pick dispatch orders. Load for any question about stock, inventario, almacén, ingreso or recepción de mercadería, transferencias, traslados, conteos, ajustes, lotes, series, ubicaciones, picking or bultos.
compatibility: "Requires the Fixor MCP server. Uses the erp_inventory_* and erp_fulfillment_* tools, with erp_queries_run and erp_commands_run for the inventory.* reads and commands no tool covers. Also uses the generic erp_batches_* tools."
metadata:
  author: Fixor
  version: 0.2.2
---

# Running inventory with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change, and a decision only the person's roles allow.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What inventory holds

Inventory is the stock ledger of a company whose stock Fixor keeps. Stock changes only through posted **movements** (movimientos), which never change afterwards. An approver approves a **correction** (corrección) to undo a mistake. A **warehouse** (almacén) is `simple`, where all stock sits at the `DEFAULT` place, or `located`, where it sits at **locations** (ubicaciones) of type `receiving`, `storage`, `quarantine`, `staging` or `dispatch`. Every warehouse also has a `TRANSIT` place, of type `transit`, for transfers on the way. Every unit has a **stock status**: `available`, `quarantine`, `blocked`, `damaged`, `expired`, `return_pending` or `in_transit`. A **reservation** (reserva) commits stock to a sales order or a manual reference. A **goods receipt** (recepción de compra, ingreso) brings in a purchase order. A **transfer** (traslado interno, `TRF`) moves stock between two warehouses of one company. A **stock count** (conteo, `CNT`) compares what counters find with the ledger. A **lot** (lote) and a **serial** (serie) tell the units of a tracked product apart.

**Fulfillment** prepares a dispatch order in a located warehouse that uses it. A **release** (liberación de preparación, `REL`) authorizes the preparation. A **picking task** (tarea de picking, `PCK`) tells a picker what to take from which shelf to the **staging place** (ubicación de preparación). A **package** (bulto, `PKG`) holds what was verified. A person picks, verifies, packs and hands over. Dispatch's departure takes the stock out.

Six quantities, often confused:

| Field | Means | Not the same as |
|---|---|---|
| `physical` (stock físico) | Every unit on hand, in every status | What can be sold |
| `usable` (stock utilizable) | `available` units at receiving and storage places | `by_status.available`, which also counts staging |
| `reserved` (stock reservado) | What active reservations still hold | What was requested: a reservation can be partial |
| `free` (stock libre) | `usable` minus `reserved`: what a new reservation or transfer can take | `usable` |
| `shortfall` (faltante) | Requested minus reserved on a reservation line | Out of stock: a receipt may still cover it |
| `incoming` | Units on issued purchase order lines and transfers shipped here, not yet received | Projected stock |

Quantities are decimal strings in the product's base unit, such as `"12.5"`.

## Flows

### Check stock

1. Find product ids with `erp_catalog_search_products`.
2. Read stock with `erp_inventory_availability`: up to 100 products, in one warehouse or all. Answer "how much can I sell" with `free`.
3. An item with `source` `connector` comes from the company's ERP and has only `free`. `error` `not_mapped` or `connector_unavailable` means no number. Say so, never zero.
4. For a date, call `erp_inventory_projected_stock` with one warehouse and `projected_at`. Its `incoming` counts unreceived purchase order lines and transfers on the way. Report `overdue_incoming` apart.

### Reserve and release

1. Fixor reserves a confirmed sales order itself. Check it with `erp_sales_read_order`. Reserve by hand only for a manual reference or when the person asks.
2. Read `free`, then reserve with `erp_inventory_reserve_stock`: one warehouse, a `source` (`sales_order` or `manual`, with its id), one line per source line. A partial reservation is not an error. Report each line's `reserved` and `shortfall`.
3. Keep the reservation's id, `version` and line ids from the result. No tool reads a reservation. Without them, tell the person.
4. Give stock back with `erp_inventory_release_reservation`: with lines for part, without lines to release all and close it.
5. Take reserved stock out with `erp_inventory_issue_goods`, with a `manual` source and a new id per issue. A shipment leaves only through Dispatch's departure, which a person records (`fixor-dispatch`).

### Receive goods

1. Read the order with `erp_procurement_get_purchase_order`: each line's `line_id` and what is pending.
2. Confirm per line what arrived: `accepted`, `quarantined` and `rejected` (`"0"` when none), and the delivery note (guía de remisión) as `supplier_reference`. For a tracked product, split the units by lot in `captures`, with their serials.
3. Record it with `erp_inventory_receive_goods`. Accepted units fill the reservations they were bought for first.
4. `exceeds_tolerance` means more arrived than the line allows. Offer `erp_inventory_request_over_receipt` with the extra quantity and a reason. A buyer decides it within seven days (`inventory.decide_over_receipt`). When the person you act for is that buyer and asks you to, run the decision through `erp_commands_run`. Otherwise tell the person and stop. An approved excess is consumed only by a receipt on a line that still has open quantity. Do not receive the line in full before the approval. Once the buyer approves, record the whole delivery for that line in one receipt.
5. For damage or a wrong product, upload the photos with `erp_organization_upload_attachment`. Its result's `id` is the attachment's id. Send it as `attachment_id` to `erp_organization_link_attachment` to link it to the goods receipt (purpose `evidence`). Then call `erp_inventory_record_receipt_discrepancy` with those ids in `attachment_ids`. It changes no stock and opens a task for the buyers.

### Move stock and transfers

1. Within one warehouse, read stock per place (`by_location`) with `erp_inventory_availability`. `by_location` is keyed by location code. Take the `location_id` of each place from `erp_inventory_list_locations`. Move the stock with `erp_inventory_relocate_stock`, with those ids as `from_location_id` and `to_location_id`: a `reference` unique in the company, lines from one place to another in one status.
2. Between two warehouses, draft with `erp_inventory_draft_transfer`. Someone whose role authorizes transfers authorizes it (`inventory.authorize_transfer`) before it ships. When that is the person you act for and they ask, run it through `erp_commands_run`. Otherwise say so and stop.
3. Find transfers with `erp_inventory_list_transfers` and read one with `erp_inventory_read_transfer` for its `version` and line ids.
4. Replace a draft's lines with `erp_inventory_change_transfer_lines`. Send every line: one left out is removed.
5. Ship an `authorized` transfer with `erp_inventory_ship_transfer`. Its units leave free stock for the origin's `TRANSIT` place, usable nowhere until they arrive.
6. Record each arrival with `erp_inventory_receive_transfer`: `received` into available stock, `damaged` into quarantine. A person returns what never arrived, or closes the transfer (`inventory.close_transfer`).

### Counts

1. List counts with `erp_inventory_list_counts`. Open one with `erp_inventory_open_count` for `location_ids` or `product_ids`. Under the company's `block` policy, no movement touches those places until approval. Warn the person first.
2. Read it with `erp_inventory_read_count` for its `version`. Start it with `erp_inventory_start_count`, which records the cut-off (corte) and the lines.
3. Record what the counters found with `erp_inventory_record_counted_quantities`, `"0"` for an empty place. Never record the expected quantity.
4. Read the count again and reconcile it with `erp_inventory_reconcile_count`. A flagged line needs a recount entry and another reconcile.
5. An approver approves the count (`inventory.approve_count`), which posts the differences. When the person you act for may approve it and asks, run it through `erp_commands_run`. Otherwise tell the person and stop.

### Adjustments and corrections

1. Propose found, lost or damaged stock, or a status change, with `erp_inventory_request_adjustment`: a `reason_code`, a `note` for the approver, and lines with `from_status`, `to_status` or both.
2. Propose undoing a movement whose goods never moved with `erp_inventory_request_correction`: the `movement_id` and line ids from the result that posted it, and a `note`.
3. Neither changes stock. Each waits as `pending_approval` until an approver approves (`inventory.approve_adjustment`) or rejects (`inventory.reject_adjustment`) it, in Fixor or through `erp_commands_run`. The requester usually may not decide their own request: Fixor answers `self_approval` when it refuses. When the person you act for may decide it and asks, run the decision. Otherwise tell the person and stop.

### Opening stock

A company whose Inventory is already Fixor's and whose accounting is not opens a warehouse's stock (stock inicial) with `inventory.post_opening_balance`, through `erp_commands_run`, one call per warehouse. It is the first movement of each position, with a unit cost on every line when the company values stock. Put every line of a product in one call: a second call for the same product is refused (`opening_balance_not_first`), and tell the person to dry-run the load through the HTTP batch first, since a held call has no dry run. Its `source` has type `external_ref` and the id `{system}:{id}` of the warehouse's stock in the old system. A person decides it: the call answers `held_for_person` and the person approves it in Fixor. `erp_batches_run` refuses it. Fixor answers `opening_needs_cut_over` when the company keeps its accounting in Fixor or a cut-over plan for its inventory is open: the stock then opens in the cut-over, which `fixor-cut-over` teaches. `fixor-migrate-erp` has the whole sequence.

### Stock costs

Valuation (valorización) keeps a value and an average cost (costo promedio) on each stock position of a company that activated it. Reading costs needs `inventory:view_costs`; without it, value fields come back absent.

1. Read valued stock (stock valorizado) with `erp_queries_run` and `inventory.list_valued_stock`, now or `as_of` a date, and a position's valued movements (movimientos valorizados) with `inventory.list_valued_movements`. Receipts waiting for a price or a rate are in `inventory.list_receipt_valuations` with `status` `physical_confirmed`. The statutory register of the company's country, if it keeps one, is `inventory.read_valuation_register` for a period; a company whose country keeps none lists no `registers`. The company average of products for a quote's estimate is `inventory.read_stock_costs`.
2. Draft a landed cost (costo de importación) over receipt lines with `erp_commands_run` and `inventory.draft_landed_cost`: the `targets` by `goods_receipt_line_id` and the `charges`, each with its `kind` (`freight` flete, `insurance` seguro, `duty` derechos de aduana, `handling` manipuleo, `other`) and its `basis` (`by_value`, `by_quantity` or `manual`). Change it with `inventory.revise_landed_cost` or drop it with `inventory.cancel_landed_cost` while it is a draft.
3. Request a price difference (diferencia de precio) or a revaluation (revalorización) with `inventory.request_cost_adjustment`, with a `reason` and a `note` for the approver. It waits as `pending_approval`.
4. Applying or reversing a landed cost (`inventory.apply_landed_cost`, `inventory.reverse_landed_cost`), deciding a cost adjustment (`inventory.decide_cost_adjustment`), activating valuation and valuing a receipt by hand are decisions. When the person you act for asks for one and confirms it, run it through `erp_commands_run`. Fixor decides by their permissions: when it answers `missing_permission` or `self_approval`, name who may decide and stop. When it answers `approver_not_human`, the command needs a person to run it in Fixor directly: tell them to decide it on the Valuation page of Warehouse (Almacén › Valorización) and stop.

### Lots and serials

1. List lots with `erp_inventory_list_lots` and read one with `erp_inventory_read_lot`. Register one before its units arrive with `erp_inventory_register_lot`.
2. Choose lots with `erp_inventory_recommend_lots` (`fefo` by default, or `fifo`). It reserves nothing. Pass its lot as `pinned_lot_id` when reserving or `lot_id` when issuing.
3. Find one unit with `erp_inventory_read_serial`. Serials compare exactly: `SN-a` and `SN-A` differ.
4. Blocking a lot, assembling a kit and changing a product's tracking are commands (`inventory.block_lot`, `inventory.assemble_kit`, `inventory.migrate_product_tracking`) for a person whose role allows them, in Fixor or through `erp_commands_run`. Read them with `erp_inventory_read_kit_assembly` and `erp_inventory_read_tracking_migration`. No tool lists them, so ask the person for the `assembly_id` or `migration_id` from Fixor.

### Locations

1. Read a warehouse's locations with `erp_inventory_list_locations`, each with its `version`.
2. Switch the warehouse to `located` with `erp_inventory_change_location_mode`. Back to `simple` needs no stock outside `DEFAULT`, no open transfer or count, and a warehouse that does not use fulfillment (`warehouse_uses_fulfillment`).
3. Define locations with `erp_inventory_define_location`: zones, aisles and racks with `is_stock` false, shelves with `is_stock` true.
4. Change one with `erp_inventory_change_location`, sending every field. Activate or deactivate one with `erp_inventory_change_location_status`. Both need a `reason` (`reason_required`). Only an empty location deactivates.
5. Set where receipts land with `erp_inventory_set_receipt_default`.
6. The mode and receipt default tools need the warehouse's `version`, which no read returns. Use the one the last warehouse write returned. Without it, the person makes the change in Fixor.

### Release, picking and packing

1. Find the dispatch order with `erp_dispatch_list_orders` and read it with `erp_dispatch_read_order`: lines, shippable quantities, delivery policy.
2. Look for an open release with `erp_fulfillment_list_releases`. Release with `erp_fulfillment_release_order`, leaving out lines to release everything releasable.
3. Read the release with `erp_fulfillment_get_release`. If it has no picking task, create one with `erp_fulfillment_create_picking_task`, for a picker or the `warehouse_pickers` queue. A person picks. Follow it with `erp_fulfillment_get_picking_task`.
4. For a problem at the shelf, wait until the picker has started the task (`in_progress`). On an `open` task Fixor answers `picking_not_in_progress`, so wait for the picker, who starts it. Upload a photo with `erp_organization_upload_attachment`, then call `erp_fulfillment_record_picking_exception` with the kind, quantity, shelf and the upload's `id` in `attachment_ids`. It moves no stock and opens a supervisor's task.
5. A person verifies, packs and hands over. Read a package with `erp_fulfillment_get_package` and the path from reservation to exit with `erp_fulfillment_get_trail`.

## Tools

| Tool | Does |
|---|---|
| `erp_inventory_availability` | Read stock per warehouse |
| `erp_inventory_projected_stock` | Project free stock at a date |
| `erp_inventory_reserve_stock` | Reserve stock for a source document |
| `erp_inventory_release_reservation` | Give reserved stock back to free stock |
| `erp_inventory_issue_goods` | Take reserved stock out of the warehouse |
| `erp_inventory_receive_goods` | Receive goods against a purchase order |
| `erp_inventory_request_over_receipt` | Ask a buyer to allow receiving beyond tolerance |
| `erp_inventory_record_receipt_discrepancy` | Record damage or a wrong product on a receipt line |
| `erp_inventory_request_adjustment` | Propose an adjustment for an approver |
| `erp_inventory_request_correction` | Propose a correction for an approver |
| `erp_inventory_relocate_stock` | Move units between two places of one warehouse |
| `erp_inventory_draft_transfer` | Draft a transfer between two warehouses |
| `erp_inventory_change_transfer_lines` | Replace a draft transfer's lines |
| `erp_inventory_ship_transfer` | Ship an authorized transfer into transit |
| `erp_inventory_receive_transfer` | Receive a transfer's arrival |
| `erp_inventory_list_transfers` | List transfers |
| `erp_inventory_read_transfer` | Read a transfer with its lines |
| `erp_inventory_open_count` | Open a stock count |
| `erp_inventory_start_count` | Start a count at its cut-off |
| `erp_inventory_record_counted_quantities` | Record what counters found |
| `erp_inventory_reconcile_count` | Compare a count with the ledger |
| `erp_inventory_list_counts` | List counts |
| `erp_inventory_read_count` | Read a count with its differences |
| `erp_inventory_list_lots` | List lots |
| `erp_inventory_read_lot` | Read a lot's balances and history |
| `erp_inventory_register_lot` | Register a lot before its units arrive |
| `erp_inventory_recommend_lots` | Recommend lots by FEFO or FIFO |
| `erp_inventory_read_serial` | Read where a serial is |
| `erp_inventory_read_kit_assembly` | Read a kit assembly or disassembly |
| `erp_inventory_read_tracking_migration` | Read a product's tracking migration |
| `erp_inventory_list_locations` | List a warehouse's locations |
| `erp_inventory_define_location` | Define a location in a located warehouse |
| `erp_inventory_change_location` | Change a location |
| `erp_inventory_change_location_status` | Activate or deactivate a location |
| `erp_inventory_set_receipt_default` | Set a warehouse's receipt location |
| `erp_inventory_change_location_mode` | Switch a warehouse between simple and located |
| `erp_fulfillment_list_releases` | List releases |
| `erp_fulfillment_get_release` | Read a release with its tasks and packages |
| `erp_fulfillment_release_order` | Release a dispatch order for preparation |
| `erp_fulfillment_create_picking_task` | Create a picking task |
| `erp_fulfillment_get_picking_task` | Read a picking task |
| `erp_fulfillment_record_picking_exception` | Record a problem at the shelf, with evidence |
| `erp_fulfillment_get_package` | Read a package |
| `erp_fulfillment_get_trail` | Read a release's trail from reservation to exit |

## Rules of this context

- `authority_connector` means the company's ERP keeps its stock. `erp_inventory_availability` answers with the connector's `free`. `erp_inventory_projected_stock` answers with null quantities: report no projection, never zero. The other inventory tools refuse. Stock changes happen in the ERP.
- `uom_not_base`: ask the person for the quantity in the product's base unit, and send that unit exactly.
- `stock_reserved` or `insufficient_stock`: free stock is short. Read availability again and report what is free.
- `place_under_count`: an open count blocks that place until an approver approves or cancels it.
- `exceeds_open_quantity` on a receipt: the order line has nothing left to receive.
- `source_mismatch`: that source already has a reservation or receipt with other lines. Read it before changing anything.
- `lot_required`, `serial_required`, `serial_count_mismatch`: the product is tracked. Ask for the lot, or one serial per unit. `lot_blocked` and `lot_expired` never issue.
- `movement_not_correctable`, such as a goods receipt or a departure: offer an adjustment instead.
- `partial_not_allowed`: the order releases only in full. `partial_approval_required`: an approver must approve a partial delivery in Dispatch first (`fixor-dispatch`). Say so and stop. Once it is approved, `erp_dispatch_read_order` shows it under `partial_approval`. Release again with its `partial_approval_id` and a new `request_id`.
- `release_open`: read the open release. `warehouse_not_using_fulfillment`: that warehouse prepares no releases.
- `evidence_required`: ask the person for a photo.

## Examples

**Español.**

> Persona: En el almacén Callao se mojaron 3 cajas de guantes nitrilo. Sácalas del stock disponible.
>
> Llamas a `erp_list_companies` (una empresa), a `erp_catalog_search_products` con "guantes nitrilo" y a `erp_inventory_availability`: Callao tiene 120 cajas libres.
>
> Tú: Propongo un ajuste en Callao por daño: 3 cajas de guantes nitrilo pasan de `available` a `damaged`, con la nota "cajas mojadas". No cambia el stock hasta que una persona lo apruebe en Fixor. ¿Confirmas?
>
> Persona: Sí.
>
> Llamas a `erp_inventory_request_adjustment` con `reason_code` `damage` y un `request_id` nuevo. Fixor responde `applied` con el ajuste en `pending_approval`.
>
> Tú: Listo, el ajuste espera aprobación. Quien apruebe ajustes en tu empresa debe aprobarlo en Fixor. Hasta entonces las 3 cajas siguen como disponibles.

**English.**

> Person: The Bosch delivery for PO-0412 arrived: 60 drills, 2 with broken cases.
>
> You call `erp_procurement_get_purchase_order`: line 1, drill GSB 13, 50 pending.
>
> You: I'll record a receipt on PO-0412 line 1: 58 accepted, 2 quarantined. Only 50 are pending, so Fixor may refuse the excess. Go ahead?
>
> Person: Yes.
>
> You call `erp_inventory_receive_goods` with `request_id` `rcv-po0412-a81c`. Fixor answers `rejected`, `exceeds_tolerance`: 0% tolerance on the line.
>
> You: Fixor refused it, because the line takes no excess. Nothing was received. I can ask the buyer to allow 10 more. A buyer decides within seven days. Once approved, I record all 60 in one receipt: 58 accepted, 2 quarantined. If I receive 50 now, the line has nothing open and the 10 can never be received. Shall I ask?
>
> Person: Yes.
>
> You call `erp_inventory_request_over_receipt` (`quantity` `"10"`) with a new `request_id`.
>
> You: The buyer has the request for 10 more. Keep the drills apart and tell me when it is approved.
>
> Person: The buyer approved it.
>
> You call `erp_inventory_receive_goods` with 58 accepted and 2 quarantined, and a new `request_id`. Fixor answers `applied`.
>
> You: Received: 58 drills available, 2 in quarantine.

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

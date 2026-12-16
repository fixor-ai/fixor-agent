---
name: fixor-dispatch
description: Deliver sales orders with Fixor. Plan and ready shipments, serve an order from several warehouses, plan trips, schedule deliveries, record tracking events, handle delivery incidents and read a shipment's transport document clearance. Load for any question about dispatch orders, shipments, trips, delivery dates, incidents or transport documents, or when the person says despacho, envío, viaje, programación de entrega, incidencia or guía de remisión.
compatibility: "Requires the Fixor MCP server. Uses the erp_dispatch_* and erp_compliance_* tools, with erp_fulfillment_* and erp_inventory_* where a flow crosses into them. Also uses the generic erp_batches_* and erp_commands_* tools."
metadata:
  author: Fixor
  version: 0.2.2
---

# Delivering with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change, and a decision only the person's roles allow.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What dispatch holds

A **dispatch order** (orden de despacho) is the plan to deliver one confirmed sales order to one destination. It copies the order's **delivery policy** (política de entrega): `complete` (everything at once), `partial_allowed`, or `partial_with_approval` (a partial shipment needs a person's **partial delivery approval**). A line's `shippable` (saldo por despachar) is what a new shipment may still take. A **shipment** (expedición) is one departure from one warehouse. It moves stock only when it leaves, through Inventory's goods issue. Other warehouses of the company can serve a line through a **source allocation** (asignación de origen): `ship_from_source` ships from that warehouse, `consolidate` moves the units into the primary warehouse first through a **consolidation** (consolidación). A **trip** (viaje, series `TRP`) carries shipments of one carrier in one vehicle, stop by stop. A **delivery schedule** (programación de entrega) plans the dates. A **delivery incident** (incidencia de entrega) holds the units that went wrong until it is resolved. Before a ready shipment travels, Compliance must **clear** it (habilitación tributaria): every **transport document** (documento de traslado) its country requires must be accepted. In Peru that is the guía de remisión remitente.

Each document has its own `version`. Send the one you last read:

| Document | Statuses | Read its `version` with |
|---|---|---|
| Dispatch order | `open`, `closed`, `cancelled` | `erp_dispatch_read_order` |
| Shipment | `planned`, `ready`, `in_transit`, `delivery_failed`, `delivered`, `delivered_with_exceptions`, `closed`, `cancelled` | `erp_dispatch_read_order` (its `shipments`) |
| Incident | `open`, `investigating`, `resolved`, `closed` | `erp_dispatch_read_order` (its `incidents`) |
| Trip | `planned`, `departed`, `completed`, `cancelled` | `erp_dispatch_read_trip` |
| Schedule | `proposed`, `confirmed`, `superseded`, `cancelled` | `erp_dispatch_list_schedules` |

## Flows

### Read what to deliver

1. List the coordinator's work queue with `erp_dispatch_list_orders` and status `open`.
2. Read one with `erp_dispatch_read_order`: policy, address, each line's `shippable`, shipments, incidents, allocations and partial delivery approval.
3. From a sales order, read `erp_sales_read_order_supply`. Its `fulfillment` block has the dispatch order, the committed date, schedules, shipments with their trip and last tracking event, and open incidents.

### Plan and ready a shipment

1. Read the dispatch order for each line's `shippable`.
2. Find the `reservation_line_id` of each line in the warehouse that ships. For a line served from a source, take it from that source's confirmed allocation in the dispatch order (`allocations[].reservation_line_id`). Once a consolidation arrives, that field names the line in the primary warehouse. In a warehouse that uses fulfillment, take it from the release's lines (`erp_fulfillment_get_release`, see `fixor-inventory`). For the dispatch order's own warehouse without fulfillment, no read returns it yet: its allocation keeps the field null. Tell the person to plan that shipment in Fixor, and stop.
3. Confirm the lines, quantities, planned departure and carrier. Plan it with `erp_dispatch_plan_shipment`. A lot-tracked product needs `lot_id`, a serialized one `serials`. `schedule_id` takes a schedule's dates.
4. Ask the person for the gross weight and the package count. Confirm, then mark it ready with `erp_dispatch_mark_ready` at the shipment's `version`, with the weight in a UN/ECE Rec 20 unit such as `KGM`.
5. To correct a ready shipment, confirm and call `erp_dispatch_return_to_planned` with a reason. Its clearance is withdrawn, and a new one opens when it is ready again.
6. No dedicated tool records a departure. Once the shipment is cleared, the person confirms that the trip left, in Fixor or, when they ask, through `erp_commands_run` with `dispatch.depart_trip`. Run it only on their word that the truck left.

Under `partial_with_approval`, a partial shipment needs an approval that covers it (`partial_approval_required`). Ask for one with `dispatch.request_partial_delivery` through `erp_commands_run`. An approver decides it (`dispatch.decide_partial_delivery`). When the person you act for may decide it and asks you to, run the decision. Otherwise say who decides and stop.

### Serve from several warehouses

1. Read `erp_sales_read_order_supply` for the shortfall and the authorized warehouses. When a warehouse is missing, offer `erp_sales_authorize_order_warehouses` (`fixor-sales`).
2. Read free stock per warehouse with `erp_dispatch_read_source_availability`, with `projected_at` for a future date.
3. Confirm the line, warehouse, quantity and strategy. Propose it with `erp_dispatch_propose_source_allocation`. A `complete` order only consolidates.
4. Read the dispatch order for the `allocation_id` and the dispatch order's `version`. Confirm, then call `erp_dispatch_confirm_source_allocation` with that `version`. Fixor reserves the units in that warehouse.
5. Under `ship_from_source`, plan a shipment with `source_warehouse_id` set to that warehouse and reservation lines in it.
6. Under `consolidate`, someone whose role allows it requests the consolidation (`dispatch.request_consolidation`), in Fixor or through `erp_commands_run`. Follow it with `erp_dispatch_read_consolidation` and its transfer with `erp_inventory_read_transfer`. A shipment that needs those units waits (`consolidation_in_transit`).
7. To undo a source, read the dispatch order for its `version`, confirm, and call `erp_dispatch_cancel_source_allocation` with that `version` and a reason. The quantity goes back to the primary.

### Plan trips

1. List the carrier's vehicles with `erp_dispatch_list_vehicles` and drivers with `erp_dispatch_list_drivers`. `redacted` means the person may not see a driver's identity, licence and phone.
2. List open trips with `erp_dispatch_list_trips` and read one with `erp_dispatch_read_trip`.
3. Confirm the carrier, vehicle plate, driver, planned start and stops in order. Plan it with `erp_dispatch_plan_trip`. Only planned or ready shipments join, of that carrier or with no carrier yet. An own fleet needs a vehicle and a driver.
4. Change a planned trip at the `version` you last read: `erp_dispatch_add_shipment_to_trip` adds the last stop, `erp_dispatch_remove_shipment_from_trip` removes one with a reason, `erp_dispatch_assign_trip_transport` replaces the vehicle, the driver and the start together. Send all three, with the values you read for those that stay. `planned_start_at` is required, and an omitted `vehicle_id` or `driver_id` clears it.
5. On `capacity_exceeded`, report the load and the limit, and offer another vehicle or fewer stops. Send `override_reason`, in the person's words, only when they decide to exceed the limit.

### Delivery schedules

1. Read the revisions with `erp_dispatch_list_schedules`.
2. Confirm the scope (whole order, some lines, or one shipment) and the dates: picking, then dispatch, then delivery, plus a receiving window and an appointment when the site needs one. Propose it with `erp_dispatch_propose_schedule`.
3. Report the risk flags and `after_commitment`. They warn, never refuse.
4. Confirming a schedule (`dispatch.confirm_schedule`) attests the customer's agreement. Run it through `erp_commands_run` only when the person says the customer agreed. Otherwise tell the person to confirm it once the customer does.
5. To move a current schedule, read its `version`, confirm, and call `erp_dispatch_reschedule` with a `reason_code` from the organization's catalog. List the active codes with `erp_organization_list_reasons`, kind `reschedule_reason`, and offer them. A code with `requires_note` needs a `note`. The new revision starts proposed, so a person confirms it again. The committed date never moves.

### Tracking events

1. Find the shipment `in_transit` with `erp_dispatch_read_order`.
2. Confirm the kind, time, place and note. Record it with `erp_dispatch_record_tracking_event`. It needs no version.
3. An event never changes the shipment's status and never opens an incident. After `damage_reported`, offer to open one.

Delivery attempts and proofs of delivery have no tool. The driver records them in the app, or a person in Fixor.

### Incidents

1. Read the dispatch order for the shipment and its lines. Each shipment line's `line_id` is the `shipment_line_id` that `held[]` and the resolution's `lines[]` take.
2. Confirm the kind, severity, description and the units held per shipment line (which needs `shipment_id`). Open it with `erp_dispatch_open_incident`. A `critical` incident holds every other shipment of the order.
3. To resolve, read the incident's `version` from the dispatch order. Agree one resolution per held line covering every unit: `redeliver` (Fixor reserves the units again), `return_to_warehouse` with a commercial resolution of the same units, `cancel_balance` (after Sales cancels the balance, with its `sales_cancellation_id`), or `no_action`, alone and with quantity `"0"`, for a held line that has nothing left to settle. Every entry in `lines` names a held line, and `lines` has at least one. Confirm, then call `erp_dispatch_resolve_incident`. A person closes an incident that held nothing, in Fixor.
4. `resolved_without_replacement` settles money. Use it only when the person decides to, and confirm the units first.

For a customer's complaint after delivery, load `fixor-after-sales`.

### The transport document's clearance

1. After marking a shipment ready, read `erp_compliance_read_clearance` with `source_type` `shipment` and its id as `source_id`.
2. `open`: the documents are with the provider, so read again later. `cleared`: the shipment may leave. `withdrawn`: it returned to planned.
3. `blocked`: report each problem and each document's state with the authority's code and message. A data problem names the field, such as `area_code_invalid`, `tax_id_invalid` or `carrier_registration_missing`. A person fixes the address and the masters in Fixor (`fixor-masters`). Fix the shipment's own data by returning it to planned. A setup problem (`jurisdiction_unsupported`, `provider_not_configured`) needs a company administrator.
4. A rejected document is never sent again. When the fixed shipment is ready again, Fixor drafts a new document with a new number.

## Tools

| Tool | Does |
|---|---|
| `erp_dispatch_list_orders` | List a company's dispatch orders with each line's progress |
| `erp_dispatch_read_order` | Read one dispatch order: lines, shipments, incidents, allocations, `version` |
| `erp_dispatch_plan_shipment` | Plan a shipment of a dispatch order |
| `erp_dispatch_mark_ready` | Mark a planned shipment ready, with weight and packages |
| `erp_dispatch_return_to_planned` | Return a ready shipment to planned to correct it |
| `erp_dispatch_read_source_availability` | Read free stock per authorized warehouse, now or projected |
| `erp_dispatch_propose_source_allocation` | Propose taking part of a line from another warehouse |
| `erp_dispatch_confirm_source_allocation` | Confirm a proposed source allocation |
| `erp_dispatch_cancel_source_allocation` | Cancel a source allocation, back to the primary |
| `erp_dispatch_read_consolidation` | Read one consolidation and its transfer quantities |
| `erp_dispatch_list_vehicles` | List the company's vehicles with capacity and status |
| `erp_dispatch_list_drivers` | List the company's drivers |
| `erp_dispatch_list_trips` | List the company's trips |
| `erp_dispatch_read_trip` | Read one trip with its stops, load and `version` |
| `erp_dispatch_plan_trip` | Plan a trip of one carrier with shipments in stop order |
| `erp_dispatch_add_shipment_to_trip` | Add a shipment as a planned trip's last stop |
| `erp_dispatch_remove_shipment_from_trip` | Remove a shipment from a planned trip |
| `erp_dispatch_assign_trip_transport` | Replace a planned trip's vehicle, driver and start together |
| `erp_dispatch_list_schedules` | List every revision of a dispatch order's schedules |
| `erp_dispatch_propose_schedule` | Propose a delivery schedule |
| `erp_dispatch_reschedule` | Replace a current schedule with a new revision |
| `erp_dispatch_record_tracking_event` | Record a tracking event on a shipment in transit |
| `erp_dispatch_open_incident` | Open a delivery incident |
| `erp_dispatch_resolve_incident` | Resolve a delivery incident line by line |
| `erp_compliance_read_clearance` | Read a shipment's clearance and its transport documents |

## Rules of this context

- Carriers, vehicles and drivers load in bulk through `erp_batches_run`, with a dry run first, as `fixor-masters` describes: `dispatch.register_carrier` before the `dispatch.register_vehicle` and `dispatch.register_driver` items that name it.
- `authority_connector`: the company's ERP ships its orders. Tell the person and stop.
- `exceeds_shippable_quantity`, `exceeds_uncovered_quantity` and `exceeds_open_quantity` name what is left. Offer it.
- `reservation_line_mismatch`: the reservation line is not in the shipping warehouse. Pick one there, as step 2 of planning a shipment says.
- `address_incomplete` from `erp_dispatch_propose_schedule`: the dispatch order has no delivery address yet. `transfer_data_missing` at readiness lists the missing fields, such as `destination` when the address lacks its area code or its address line. A person completes them in Fixor.
- `partial_not_allowed`: the policy is `complete`, so ship every line in full. `partial_approval_required` (its `approval_status` says whether an approval is missing, pending or expired) and `approval_out_of_scope`: an approver must approve first. `approval_stale`: the sales order was amended after the approval, so an approver approves again.
- `critical_incident_open` blocks readiness until the incident is resolved.
- `handover_required`: the warehouse uses fulfillment. A coordinator accepts the handover (`dispatch.accept_handover`), and its packages then set the shipment's lines, weight and package count. Only reverting the handover (`dispatch.revert_handover`) changes them. Load `fixor-inventory` for picking and packing.
- `shipment_ready` from `erp_dispatch_mark_ready`: the shipment is already ready. Read it again and continue. `shipment_departed`: it left, so nothing about its load changes.
- `capacity_exceeded`: retry with `override_reason` only when the person decides to exceed the limit.
- `carrier_mismatch`, `vehicle_not_of_carrier` and `driver_not_of_carrier`: pick one of the trip's carrier. `shipment_on_open_trip`: remove it from its trip first.
- `warehouse_not_authorized`: authorize it on the sales order first. `allocation_in_use` and `consolidation_in_transit`: the allocation cannot be cancelled now.
- `reason_unknown` and `reason_retired`: list the `reschedule_reason` catalog again and offer an active code. `note_required`: ask the person for a note.
- `policy_single_delivery` and `schedule_lines_overlap`: reschedule the existing schedule instead. `shipment_scheduled`: reschedule its schedule, not the shipment.
- `occurred_before_departure` and `occurred_in_future`: check the event's time.
- `balance_not_cancelled`: a person cancels the balance in the sales order first.
- Quantities are decimal strings in the product's base unit, such as `"12"`. Times are ISO 8601 with an offset.

## Examples

**Español.**

> Persona: El chofer dice que llegó una caja aplastada en el envío SH-000398 de Ferretería Lima. El cliente quiere que se la repongan.
>
> Llamas a `erp_dispatch_read_order`: el SH-000398 está `in_transit` con una línea de 10 retenes 35x52x7, sin incidencias abiertas.
>
> Tú: Abro una incidencia de calidad, severidad alta, en el SH-000398: "Caja aplastada al entregar". Retiene 10 retenes 35x52x7. ¿Confirmas?
>
> Persona: Sí.
>
> Llamas a `erp_dispatch_open_incident` con un `request_id` nuevo. Fixor responde `applied` con la incidencia DI-000027, versión 1.
>
> Tú: Abrí la incidencia DI-000027. Para reponer, la resuelvo con `redeliver` de las 10 unidades y Fixor las vuelve a reservar. ¿Confirmas?
>
> Persona: Sí.
>
> Llamas a `erp_dispatch_resolve_incident` con `expected_version` 1 y otro `request_id`. Fixor responde `applied`.
>
> Tú: Listo. Las 10 unidades vuelven a estar por despachar. Compensar sin reponer lo decide una persona en Fixor.

**English.**

> Person: Put SH-000412 on tomorrow's trip TRP-000031.
>
> You call `erp_dispatch_read_trip` for TRP-000031: planned, Transportes Rímac, truck ABC-123 with a 3,000 KGM limit, two stops loading 2,650 KGM, version 5. You call `erp_sales_read_order_supply` on SH-000412's sales order: SH-000412 is ready, with carrier Transportes Rímac.
>
> You: This adds SH-000412 as the third stop of TRP-000031. The truck already carries 2,650 of its 3,000 KGM, so Fixor refuses the stop if SH-000412 weighs more than 350 KGM. Go ahead?
>
> Person: Try it.
>
> You call `erp_dispatch_add_shipment_to_trip` with `expected_version` 5 and `request_id` `trip31-add-sh412-9c2e`. Fixor answers `rejected`, `capacity_exceeded`, with an excess weight of 130 KGM.
>
> You: Fixor refused it: the truck would be 130 KGM over its limit. I can look for another Transportes Rímac vehicle, or add it anyway if you want to override the limit. Which do you prefer?

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

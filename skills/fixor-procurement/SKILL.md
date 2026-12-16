---
name: fixor-procurement
description: Buy with Fixor. See what a company must buy, draft a purchase requisition, ask suppliers for prices with a supplier RFQ, record and compare their quotes, propose an award, then draft, submit, issue and send the purchase order to the supplier. Also accept or dismiss replenishment proposals. Load for any question about suppliers, requirements, requisitions, supplier RFQs, supplier quotes, awards, purchase orders or replenishment, or when the person says orden de compra a proveedor, requerimiento, solicitud de compra, consulta a proveedor, oferta de proveedor, comparativo, adjudicación or reposición.
compatibility: "Requires the Fixor MCP server. Uses the erp_procurement_* tools, with erp_catalog_*, erp_inventory_* and erp_tasks_* where a flow crosses into them. Also uses the generic erp_commands_* tools."
metadata:
  author: Fixor
  version: 0.2.2
---

# Buying with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change, and a decision only the person's roles allow.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What procurement holds

A **supplier** (proveedor) belongs to one company, and only an `enabled` supplier takes new purchase orders. A **procurement requirement** (necesidad de abastecimiento) is a quantity of one product the company must buy for one warehouse. It commits nothing. Its `origin` says where it came from: `reservation_shortfall` (a sales order lacked stock), `requisition` (a person approved a requisition line), `replenishment` (a stock policy proposed it) or `manual`. Its `open` quantity (saldo por cubrir) is what no order holds yet. A **purchase requisition** (solicitud de compra, which many organizations call "requerimiento") is a justified request to buy. Once a person approves it, each line becomes a requirement. A **replenishment proposal** (propuesta de reposición) is a requirement with status `proposed`, advice that a buyer accepts or dismisses.

A **supplier RFQ** (consulta a proveedor) asks suppliers for prices and commits nothing. Each **recipient** (destinatario) is one supplier asked through one contact, and recipients never see each other. Each answer is a **supplier quote** (oferta de proveedor), kept as versions. The **comparison** (comparativo) sets the current versions side by side and never ranks them. An **award** (adjudicación) gives quantities of the RFQ's lines to quote lines. An agent proposes it and a person decides it. A **purchase order** (orden de compra) commits the company to one supplier, for one warehouse, in one currency. Each order line allocates (asignación) its units to open requirements. Units no allocation holds are excess (exceso) and need approval. A **supplier product** (producto del proveedor) is how one supplier sells one product: its sku, its purchase unit with the conversion to the base unit, and the price tiers a person records.

A purchase order moves through these states:

| Status | Next step | Who takes it |
|---|---|---|
| `draft` | Revise, submit or cancel | You |
| `pending_approval` | Approve or reject | An approver for the order's level, in Fixor or through you with `erp_commands_run` |
| `approved` | Issue, or revise (back to draft) | You |
| `issued` | Receive the goods, revise the issued terms, close short | Inventory receives. A buyer revises the issued terms or closes it short, with `erp_commands_run` |
| `closed`, `cancelled` | Nothing | |

Two counters, two jobs:

| Field | On | Moves when | Send it as |
|---|---|---|---|
| `version` | Every document: order, requisition, requirement, RFQ, quote | Any change | `expected_version` on a write to an existing document. A creation and `erp_procurement_send_purchase_order` take none |
| `revision` | Supplier RFQ | It is revised after sending. Sent recipients then read `stale` | Nothing. Send the RFQ again to the stale recipients |
| `revision` | Purchase order | Issuing writes revision 1 | `revision` on the document and send tools |

A write returns its document with the current `version`, so keep the latest value. `erp_procurement_send_purchase_order` returns the `revision` it sent instead. No tool reads a requisition or a single supplier quote, so keep the `version` their writes return. When you no longer have it, send the last one you have: the `version_conflict` answer gives `current_version` in `detail`. Confirm again before you retry with it.

## Flows

### See what must be bought

1. List requirements with `erp_procurement_list_requirements`. Filter by `status` `open` for what still needs an order, or by product or warehouse. Each one has `required`, `planned`, `firm`, `received` and `open`, and its `allocations` name the orders that cover it with their `purchase_order_number`.
2. A buyer task links the requirement to buy for. `erp_tasks_list` with view `queue` lists the unassigned ones. Load `fixor-tasks` to claim one.
3. Before buying more, read free stock and what is already coming with `erp_inventory_projected_stock`.

### Request a purchase

1. Find each product with `erp_catalog_search_products` and use its `base_uom`. `erp_inventory_availability` without a `warehouse_id` reads every warehouse of the company, so it gives you their ids.
2. Ask for the justification when the person has not given it. It is required (`justification_required`).
3. Draft with `erp_procurement_draft_requisition`: lines with product, warehouse, base unit, quantity and an optional `required_at`, plus a `priority`.
4. Change a draft with `erp_procurement_revise_requisition`. It replaces the justification and every line, so send all of them. Only a draft changes (`requisition_not_editable`).
5. Send it for approval with `erp_procurement_submit_requisition`. It reads `pending_approval`. Someone with procurement:approve_requisitions approves (`procurement.approve_requisition`) or rejects (`procurement.reject_requisition`) it, in Fixor or through `erp_commands_run`. That person is usually not the requester, who needs procurement:approve_own_purchase_orders to approve their own. When the person you act for may decide it and asks you to, run the decision as any write. Otherwise say who decides and stop.
6. After approval, each line whose product can be bought becomes a requirement with origin `requisition`. A line whose product cannot be bought waits, and the requisition reads `approved`. Check the product with `erp_catalog_product_readiness`, operation `issue_purchase_order`. When it is ready, convert the waiting lines with `erp_procurement_convert_requisition`. The approval moved the requisition's version, so expect a `version_conflict` first.

### Ask suppliers for prices

1. Pick the source. For open requirements, `source_type` `requirement` with each line's `requirement_ids`. For a requisition, `requisition` with its id as `source_id`. For a customer's request before the sale, `customer_rfq_line` with the line id from `erp_sales_read_rfq`, which creates no demand. Otherwise `none`.
2. Draft with `erp_procurement_draft_supplier_rfq`: lines in the base unit with an optional `specification`, a `responses_due_at` that is not in the past (`due_date_past`), and the `currency` the comparison reads in.
3. Read the suppliers and their contacts with `erp_procurement_list_suppliers`. The contact must receive RFQs. Add each supplier with `erp_procurement_add_rfq_recipient`, by `email` or `manual`, at the RFQ's latest `version`.
4. Read the RFQ with `erp_procurement_get_supplier_rfq` for the recipients' ids. Confirm, then send with `erp_procurement_send_supplier_rfq`. Each recipient gets its own document. Send a failed email again by naming the same recipient.
5. Change an open RFQ with `erp_procurement_revise_supplier_rfq`. It replaces the RFQ: send every line with its `line_id`, and send the current `buyer_user_id` again. A quoted line keeps its product and unit (`rfq_line_quoted`). An approved award freezes the RFQ (`award_exists`). After a revision, send the RFQ again to every `stale` recipient.
6. List RFQs with `erp_procurement_list_supplier_rfqs`, by status, supplier or source.

### Record and compare quotes

1. The supplier's offer is the evidence, and you must attach it. Upload the file with `erp_organization_upload_attachment`. Keep the result's `id` and `current_version.number`, and send them as `evidence.attachment_id` and `evidence.version`. The result's top-level `version` is a lock counter, not the file's version. When the person has not given you the file, ask for it. Never record a quote without it.
2. Read the RFQ with `erp_procurement_get_supplier_rfq` for the `recipient_id`, each line's id (the `rfq_line_id`) and the quotes already received.
3. Record the answer with `erp_procurement_record_supplier_quote`: when it arrived, its validity, currency and terms, and per line the offered product, quantity, unit and price. An offered product other than the requested one is an alternative.
4. A new offer from the same supplier is a revision. Record it with `erp_procurement_record_quote_revision` at the quote's `version`, from the last quote write, with its own evidence. The old version stays readable, and no award may name it.
5. Record freight and other costs beyond the prices with `erp_procurement_record_cost_assumptions`. It replaces the list, so send every assumption.
6. Show the comparison with `erp_procurement_get_comparison`, optionally in another `currency`: per line the comparable unit cost, lead time, availability, validity and the flags `partial`, `quantity_short`, `expired`, `alternative` and `no_evidence`. It never recommends. When `complete` is false, report its `incomplete_reasons`. Each is a `rate_missing` (exchange rates are in `fixor-masters`). `excluded_quotes` names the quotes left out: withdrawn, closed or answering an older revision.

### Propose an award

1. The person chooses the supplier for each line. Do not choose for them.
2. Take the `quote_id` and `quote_line_id` of each chosen offer from the comparison. Confirm, then propose with `erp_procurement_propose_award`: per line the `rfq_line_id`, the `quote_id`, the `quote_line_id` and the quantity in the base unit, with a `reason`. Split a line across suppliers when the person asks.
3. Someone with procurement:award decides the award (`procurement.decide_award` through `erp_commands_run`), never the person who proposed it. When the person you act for may decide it and asks you to, run it. Otherwise say who decides and stop. An alternative product needs a validated equivalence. Without one, company policy either blocks the approval or asks the person who decides for a reason.
4. The result has the award's lines, each with its `award_line_id`, supplier and `unit_price_snapshot`. Keep them. No tool reads or lists awards later. Once a person approves the award, an order line that buys one names its `award_line_id`.

### Draft and submit a purchase order

1. Read the open requirements of the product and warehouse with `erp_procurement_list_requirements`.
2. Check that the supplier is `enabled` with `erp_procurement_list_suppliers`.
3. Get the price. Every line needs a `unit_price`. From an approved award, name the `award_line_id` and send its `unit_price_snapshot`, or the comparison's price, as `unit_price`. It is a price per quoted unit. When you no longer have the award line ids, ask the person. From the supplier's catalog, read `erp_procurement_list_supplier_products` with a `quantity` in the purchase unit for its tier price, and name the `supplier_product_id`. Otherwise the person gives the price. Never invent one.
4. Draft with `erp_procurement_draft_purchase_order`: supplier, warehouse, currency, terms, and lines in the base unit, each with `allocations` to the requirements it covers. Tell the person about any excess, because it raises the approval level. With a `supplier_product_id`, `purchase_quantity` times the conversion must equal `quantity`.
5. Change a draft, pending or approved order with `erp_procurement_revise_purchase_order`. It replaces the terms and every line, and the order returns to draft. Submit it again afterwards. A line takes the company's default purchase tax code unless it names a `tax_code` (an active purchase code, `tax:classify`); a revision that leaves it out keeps the code of the line at the same position. The order's `total_amount` stays net: `tax_estimate` and `total_with_tax` beside it are Tax's estimate.
6. Read the order with `erp_procurement_get_purchase_order` for its `version`. Confirm number, supplier and total, then submit with `erp_procurement_submit_purchase_order`. Its allocations now hold the requirements' open quantity.
7. The company's tiers set the `approval_level` from the amount. At `none` the order is approved at once. Otherwise it waits for an approver. Report the `approval_level`. `standard` needs procurement:approve_purchase_orders and `high` needs procurement:approve_high_value_purchase_orders. Someone with that right approves (`procurement.approve_purchase_order`) or rejects (`procurement.reject_purchase_order`) it, in Fixor or through `erp_commands_run`, usually not the person who submitted. When the person you act for holds that right and asks you to, run the decision. Otherwise stop there, and issue only after the person says it was approved.

### Issue and send the order

1. Read the order with `erp_procurement_get_purchase_order`. Issue only when `status` is `approved`.
2. For an order in a foreign currency, the order keeps the rate of its company's document rate rule on the issue date: under `official`, the country's official rate (in Peru, `sunat` `sell`); under `erp`, the connector's `mid` rate; under `own`, the only `mid` rate. Under `erp` and `own`, the newest rate up to seven days old holds, and the snapshot keeps that rate's day. Read them with `erp_organization_list_exchange_rates`. Under `own`, when several sources have a `mid` rate on the newest day, ask which one to use and pass it as `rate_source`.
3. Confirm, then issue with `erp_procurement_issue_purchase_order`. The commitment is made and its requirements read covered. When the result has `rate_snapshot` null in a foreign currency, tell the person the order kept no exchange rate. Under `official`, with no `rate_source` or the official source named as it, in a currency the country's official feed quotes (in Peru, dollars), Fixor refuses the issue with `official_rate_pending` until the day's official rate is confirmed: tell the person, and that an administrator can switch the company to its own rate on the currencies page.
4. Read the PDF with `erp_procurement_get_purchase_order_document` at the order's `revision`. `rendering` means the job still runs: read it again shortly.
5. Pick the supplier's contacts that receive orders from `erp_procurement_list_suppliers`. Confirm, then email with `erp_procurement_send_purchase_order`. Send an older revision with `allow_superseded` only when the person asks.
6. The warehouse receives the goods with `erp_inventory_receive_goods`, one line per order `line_id`. Load `fixor-inventory`. Receipts reach the order shortly after they post.

### Cancel an order

1. Read it with `erp_procurement_get_purchase_order`. Only an order that was never issued can be cancelled.
2. Ask for the reason. Confirm, then cancel with `erp_procurement_cancel_purchase_order`. Its requirements open again.
3. An issued order is never cancelled (`purchase_order_issued`). A buyer revises its terms with `procurement.revise_issued_purchase_order`, or closes it short with `procurement.close_purchase_order`, both through `erp_commands_run`.

### Handle replenishment proposals

1. List them with `erp_procurement_list_requirements`, `origin` `replenishment` and `status` `proposed`. Show why with `erp_inventory_projected_stock`.
2. Accept one at its quantity with `erp_procurement_accept_proposal`. It becomes an open requirement due at its horizon, and a buyer task opens. To accept a multiple of the policy's quantity instead, run `procurement.accept_replenishment_proposal` through `erp_commands_run` with a `quantity`.
3. Or dismiss it with a reason with `erp_procurement_dismiss_proposal`. Its policy proposes nothing until the horizon. To silence it longer, run `procurement.dismiss_replenishment_proposal` through `erp_commands_run` with a `suppress_until` date.

### Record how a supplier sells a product

1. Read the existing records with `erp_procurement_list_supplier_products`.
2. Record a new one with `erp_procurement_record_supplier_product`: the supplier's sku and the purchase unit, which needs a conversion to the base unit. There is one record per supplier and product.
3. A person records conditions and prices in Fixor. Tell the person when a price is missing.

## Tools

| Tool | Does |
|---|---|
| `erp_procurement_list_suppliers` | List a company's suppliers with status and contacts |
| `erp_procurement_list_requirements` | List what the company must buy, with quantities and covering orders |
| `erp_procurement_draft_requisition` | Draft a purchase requisition |
| `erp_procurement_revise_requisition` | Replace a draft requisition's justification and lines |
| `erp_procurement_submit_requisition` | Send a draft requisition for a person's approval |
| `erp_procurement_convert_requisition` | Turn an approved requisition's waiting lines into requirements |
| `erp_procurement_draft_supplier_rfq` | Draft a request for prices to suppliers |
| `erp_procurement_revise_supplier_rfq` | Revise an open supplier RFQ |
| `erp_procurement_add_rfq_recipient` | Add a supplier and contact to an RFQ |
| `erp_procurement_send_supplier_rfq` | Send the RFQ to named recipients |
| `erp_procurement_list_supplier_rfqs` | List a company's supplier RFQs |
| `erp_procurement_get_supplier_rfq` | Read one RFQ: lines, recipients, sendings and quotes received |
| `erp_procurement_record_supplier_quote` | Record a supplier's answer with its evidence |
| `erp_procurement_record_quote_revision` | Record a new version of a supplier quote |
| `erp_procurement_record_cost_assumptions` | Replace a quote's extra costs, such as freight |
| `erp_procurement_get_comparison` | Compare an RFQ's current quotes per line |
| `erp_procurement_propose_award` | Propose an award for a person to decide |
| `erp_procurement_list_supplier_products` | List how suppliers sell a product, with tier prices |
| `erp_procurement_record_supplier_product` | Record a supplier's sku and purchase unit for a product |
| `erp_procurement_draft_purchase_order` | Draft a purchase order with its allocations |
| `erp_procurement_revise_purchase_order` | Replace an unissued order's terms and lines |
| `erp_procurement_submit_purchase_order` | Submit a draft order for approval |
| `erp_procurement_issue_purchase_order` | Issue an approved order to its supplier |
| `erp_procurement_cancel_purchase_order` | Cancel an order that was never issued |
| `erp_procurement_get_purchase_order` | Read one order with lines, allocations and receipts |
| `erp_procurement_get_purchase_order_document` | Read the rendered PDF of one order revision |
| `erp_procurement_send_purchase_order` | Email an order revision to supplier contacts |
| `erp_procurement_accept_proposal` | Accept a replenishment proposal at its quantity |
| `erp_procurement_dismiss_proposal` | Dismiss a replenishment proposal with a reason |

## Rules of this context

- Approving an order, a requisition or an award, verifying a supplier's documents and enabling a supplier are decisions. Run one only when the person asks for it and their role allows it. `missing_permission` means their role does not, and `self_approval` means they submitted or proposed it. Name who can decide and stop.
- `supplier_not_enabled` means the supplier is preliminary, in evaluation, suspended or inactive. Someone with procurement:enable_suppliers enables it, with `procurement.change_supplier_status` through `erp_commands_run` once its required documents are verified (`procurement.verify_supplier_document`). Offer an enabled supplier instead, or that step when the person may take it. `supplier_inactive` means an inactive supplier cannot join an RFQ.
- `exceeds_open_quantity` means another order already holds part of the requirement. `detail` says what is left. Read the requirements again and propose new allocations.
- `requirement_mismatch` means a named requirement is for another product or warehouse, or is no longer open. An RFQ links requirements only with source `requirement` or `requisition`. Read the requirements again.
- `purchase_order_not_approved` means nobody has approved the order yet. Do not retry until the person says it was approved.
- `purchase_order_not_editable` means the order's status refuses the step: only a draft is submitted, and a closed or cancelled order changes no more. Read the order and follow the status table.
- `purchase_order_issued` means the order is a commitment. It cannot be cancelled. A buyer revises it with `procurement.revise_issued_purchase_order`, or closes it short with `procurement.close_purchase_order`, both through `erp_commands_run`. `purchase_order_not_issued` means it must be issued before it is sent.
- `award_not_approved`, `award_supplier_mismatch` and `exceeds_awarded_quantity` mean the order line does not match an approved award. Award line ids come only from the `erp_procurement_propose_award` result, and no tool reads or lists awards. Use the ids you kept, or ask the person.
- `award_exists` means an approved award froze the RFQ. Do not revise it. Tell the person.
- `due_date_past` means `responses_due_at` is in the past. Ask the person for a later date.
- `recipient_exists` means the supplier is already a recipient. Read the RFQ for its `recipient_id`. `sending_exists` means that recipient already has this revision. Only a failed sending is sent again. `recipient_declined` means the supplier declined. Do not send to it again.
- `quote_exists` means the recipient already answered. Record a revision instead. `recipient_not_sent` means the RFQ never reached that recipient. Send it first.
- `erp_procurement_propose_award` checks each chosen quote. `quote_revision_stale` means it answers an older RFQ revision: send the RFQ again to that recipient and record the new offer. `quote_version_superseded` means a newer version exists: take the `quote_line_id` from the comparison again. `quote_expired` means its validity has passed. `quote_line_mismatch`, `exceeds_awardable_quantity` and `exceeds_offered_quantity` mean the line or quantity does not fit the RFQ line or the offer. `detail` gives the limit.
- `evidence_required` means you left out the supplier's offer. Ask the person for the file. `attachment_not_found` means Fixor has no such file, or not at that version.
- `source_not_found` and `product_not_purchasable` mean the RFQ's source or a product cannot be used. Check the ids and `erp_catalog_product_readiness`.
- `supplier_product_exists` and `supplier_sku_taken` mean a record already holds that product or sku. Read `erp_procurement_list_supplier_products` and use it.
- `contact_not_active` on a recipient means the contact does not receive RFQs. `contact_not_for_orders` means the contact does not receive orders. Pick another contact from `erp_procurement_list_suppliers`.
- `document_not_ready` means the PDF is still rendering. `revision_superseded` means the order has a newer revision. Send the current one.
- `uom_not_base`, `conversion_missing` and `conversion_mismatch` are unit errors. Quantities are decimal strings in the product's base unit, such as `"60"`. A price is per purchase unit, which is the base unit unless a supplier product names another.
- `authority_connector` means the organization's ERP runs procurement. No procurement tool works there. Tell the person to buy in their ERP.
- Without procurement:view_costs, RFQs, quotes, the comparison, supplier products and the order PDF leave out prices and costs, and `redacted` says so. An absent price is hidden, not zero. `erp_procurement_get_purchase_order` is not redacted.

## Examples

**Español.**

> Persona: Haz un requerimiento de 200 pares de guantes de nitrilo para el almacén de Arequipa. Son para el inventario de diciembre.
>
> Llamas a `erp_list_companies` (una sola empresa) y a `erp_catalog_search_products` con "guantes nitrilo": GN-100, unidad base `par`. Llamas a `erp_inventory_availability` para GN-100 sin almacén: el almacén AQP01, Arequipa.
>
> Tú: Registro una solicitud de compra en borrador para AQP01: 200 pares de GN-100, prioridad normal, justificación "Inventario de diciembre". ¿Confirmas?
>
> Persona: Sí.
>
> Llamas a `erp_procurement_draft_requisition` con un `request_id` nuevo. Fixor responde `applied`: la solicitud en `draft`, versión 1.
>
> Tú: El borrador está listo. Al enviarlo, otra persona con permiso de aprobación la aprueba en Fixor. Yo no puedo aprobarla. ¿La envío?
>
> Persona: Sí.
>
> Llamas a `erp_procurement_submit_requisition` con `expected_version` 1 y un `request_id` nuevo. Fixor responde `applied`: `pending_approval`, versión 2.
>
> Tú: Envié la solicitud a aprobación. Cuando la aprueben, la línea pasa a ser una necesidad de abastecimiento y puedo pedir precios a proveedores o preparar la orden de compra.

**English.**

> Person: Order the bearings we are short of from Rodamientos del Sur.
>
> You call `erp_list_companies` (one company) and `erp_procurement_list_requirements` with status `open`: 60 units of 6204-2RS for warehouse LIM01, origin `reservation_shortfall`. You call `erp_procurement_list_suppliers` with q "Rodamientos del Sur": supplier RDS-014, `enabled`. You call `erp_procurement_list_supplier_products` for the product and supplier with quantity "60": sku RS-6204, purchase unit `unit`, tier price PEN 7.80.
>
> You: This drafts a purchase order to RDS-014 Rodamientos del Sur for LIM01: 60 units of 6204-2RS at PEN 7.80, total PEN 468.00, all 60 covering the open requirement. Go ahead?
>
> Person: Yes.
>
> You call `erp_procurement_draft_purchase_order` with `request_id` `po-rds014-3c9e`. Fixor answers `applied`: PO-000318, `draft`, version 1.
>
> You: Draft PO-000318 is ready. Submitting sends it for approval at the level its amount needs. Submit it?
>
> Person: Yes.
>
> You call `erp_procurement_submit_purchase_order` with `expected_version` 1 and a new `request_id`. Fixor answers `applied`: `pending_approval`, `approval_level` `standard`, version 2.
>
> You: PO-000318 is waiting for a standard approval, from someone with purchase order approval rights, usually not the person who submitted it. Tell me when it is approved and I will issue it.

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

---
name: fixor-after-sales
description: Handle after-sales in Fixor. Open a customer case, add and classify its lines, record evidence and contacts, check the return policy, request a return (RMA) for a delivered order and record how the customer sends the units back. Load for any question about cases, claims, returns, warranties, RMAs, reclamos, casos, expedientes, devoluciones or garantías.
compatibility: "Requires the Fixor MCP server. Uses the erp_aftersales_* tools, with erp_sales_*, erp_customers_* and erp_inventory_* where a flow crosses into them. Also uses the generic erp_commands_* tools."
metadata:
  author: Fixor
  version: 0.2.2
---

# After-sales with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change, and a decision only the person's roles allow.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What after-sales holds

A **case** (caso, expediente) is one customer problem of one company, numbered `CAS-000001`. Its kind is `logistic_return`, `commercial_return`, `product_claim` or `warranty`. A sales order and a shipment are optional. Each **case line** names the units the customer reports and, once classified, a **reason** (motivo) from the organization's reason catalog. The reason picks the **return policy** (política de devolución): the window in days, whether approval and inspection are needed, the decisions allowed, and how many days an RMA stays valid. A **return request** (solicitud de devolución) asks to let units of a delivered sales order come back to a warehouse. Its **return authorization** (autorización de retorno, `RMA-000001`) is the decision to let them back. The policy grants it at once when it needs no approval and the request is inside the window. Otherwise a person authorizes it in Fixor.

A case changes no stock, order or money. Inventory posts every receipt and movement, and only an inspection releases units back to stock. Dispatch keeps delivery incidents. Refunds and credits are settled by people outside the tools. The case status moves by itself as these facts arrive: `registered` (no lines), `classifying` (a line has no reason), `investigating`, `pending_decision`, `resolving`, `pending_verification`. Only people set `closed` and `rejected`.

## Flows

### Open a case

1. Find the customer with `erp_customers_find`. When the problem names an order, read it with `erp_sales_read_order` to get its `sales_order_id` and line ids.
2. Pick the kind with the person: `commercial_return` (the customer changed their mind or ordered wrong), `product_claim` (the product is wrong or faulty), `warranty` (a fault under warranty). A goods rejection at delivery is a `logistic_return`: load `fixor-dispatch`, because Dispatch's incident opens that case.
3. Confirm with the person: customer, kind, order, priority (`low`, `normal`, `high`, `critical`) and the lines with quantities.
4. Open it with `erp_aftersales_open_case`. Always pass `customer_id`: the schema marks it optional, but Fixor refuses a case without it. Pass `reported_via` (`whatsapp`, `email`, `phone`) and each line's `description` in the customer's words. A case without lines reads `registered`. The commercial owner defaults to the customer's seller.
5. Add a line later with `erp_aftersales_add_case_line` at the case's `version` you last read.

### Classify the lines

1. List the reasons with `erp_organization_list_reasons`. Each reason has an `id` (a UUID) and a `code`. Use an active reason of a catalog the case kind admits: `return_reason` for a commercial return, `return_reason` or `claim_type` for a product claim or warranty.
2. Read the case with `erp_aftersales_read_case` to get its `version` and each line's `case_line_id`.
3. Propose a reason per line. When several fit, show them and let the person choose.
4. Classify with `erp_aftersales_classify_case`, one entry in `reasons` per line, at `expected_version`. Each entry takes the line's `case_line_id` and the reason's `id` as `reason_id`, never its `code`. Give every line of the case a reason in one call. Pass `route` (`commercial` or `technical`) when the person says who works it next.

### Record evidence and contacts

1. When the customer sent photos or documents, upload each with `erp_organization_upload_attachment`. Keep the `id` of the result's `attachment`. That `id` is what you send in `attachment_ids`. Its `current_version.number` is the file's version, not an id, and no after-sales tool takes it.
2. Read the case with `erp_aftersales_read_case` to check it is still open.
3. Record it with `erp_aftersales_record_case_activity`: `note`, `customer_contact`, `evidence` (with at least one attachment `id` in `attachment_ids`), `information_requested` or `information_received`, and a `text` that says what happened.

### Request a return

1. Read the case with `erp_aftersales_read_case`. The kind must be `commercial_return`, `product_claim` or `warranty`.
2. Read what the order may still return with `erp_aftersales_read_order_returns`. The `eligible` quantity per line is the most you may request.
3. Read the policy that applies with `erp_aftersales_list_return_policies`: the version for the case kind and the line's reason, else the kind's. When the list has neither, the seeded default applies. It is not "no policy". A `commercial_return` then gets a 30-day window and needs approval and inspection. A `product_claim` or `warranty` has no window and needs approval. Either way a person authorizes the RMA, so do not promise one at once. Tell the person the window and whether approval is needed.
4. Confirm with the person: order, lines with quantities, lots or serials, and the warehouse the units come back to. Use the order's primary warehouse from `erp_sales_read_order` unless the person names another.
5. Request it with `erp_aftersales_request_return`. Pass `case_line_id` to return an existing case line. Leave it out and Fixor adds a case line. For a serial-tracked product, read each serial with `erp_inventory_read_serial` (the line's `product_id` and the `serial_number`) and pass its `serial_id` in `serial_ids`. Keep which number each id is.
6. Read the result's `authorization`. When it has an `RMA-` number, the policy authorized it: report the number and `valid_until`. When it is null, someone with authorization rights decides (`aftersales.authorize_return`). Run it through `erp_commands_run` only when the person you act for holds that right and asks you to. Otherwise say who decides and stop.

### Record the return shipment

1. Read the case with `erp_aftersales_read_case`. Take the `return_authorization_id` from its `return_requests` and check the authorization is active.
2. Confirm with the person: RMA number, carrier, tracking reference, packages and expected date.
3. Record it with `erp_aftersales_record_return_shipment`. `expected_at` is ISO 8601, such as `2026-11-12`.
4. The warehouse receives the units it holds in its hands (`inventory.receive_customer_return`). Record a receipt only on the word of the person who received them.

### Follow cases and returns

- List cases with `erp_aftersales_list_cases`, filtered by `status`, `kind`, `customer_id` or `sales_order_id`. A seller sees only their customers' cases.
- Read one with `erp_aftersales_read_case`: each line's decision and its requested, authorized, received, inspected, released, damaged and undisposed quantities. Set `include_history` for who did each step and when.
- Read an order's return balances with `erp_aftersales_read_order_returns`. Sold, shipped and accepted never change with a return.

## Tools

| Tool | Does |
|---|---|
| `erp_aftersales_list_cases` | List a company's cases, newest first, with filters |
| `erp_aftersales_read_case` | Read one case: lines, quantities, decisions, activities, return requests and RMAs |
| `erp_aftersales_open_case` | Open a case for one customer problem |
| `erp_aftersales_add_case_line` | Add a line to an open case |
| `erp_aftersales_classify_case` | Give each case line a reason, and optionally a route |
| `erp_aftersales_record_case_activity` | Record a note, contact, evidence or information on a case |
| `erp_aftersales_list_return_policies` | List the company's return policies per case kind and reason |
| `erp_aftersales_read_order_returns` | Read what returns did to a sales order and what is still eligible |
| `erp_aftersales_request_return` | Request a return of delivered units, which may give an RMA at once |
| `erp_aftersales_record_return_shipment` | Record how the customer sends back the units of an RMA |

## Rules of this context

- Authorizing a return, deciding a line (`refund`, `credit`, `replacement`, `repair`, `reject`), disposing units, settling, closing or rejecting a case are decisions with no dedicated tool. Find each with `erp_commands_find`, such as `aftersales.record_disposition` or `aftersales.close_case`, and run it only when the person asks and their role allows it. On `missing_permission`, name who can decide and stop.
- `exceeds_eligible_quantity` means the request asks for more than the line may still return. Read `erp_aftersales_read_order_returns`, show the `eligible` quantity and confirm a new quantity.
- `sale_not_delivered` means the order is not delivered yet. A return needs a delivered order. For a problem at delivery, load `fixor-dispatch`.
- `case_kind_not_returnable` means the case is a `logistic_return`. Its units come back through Dispatch's incident.
- `serial_not_issued_to_customer` and `serial_already_returned` name a `serial_id`, one of the `serial_ids` you sent. Match it to the serial number you read it from. To check that serial again, call `erp_inventory_read_serial` with the line's `product_id` and that `serial_number`, not the id. Then ask the person for the right one.
- `case_terminal` means the case is closed or rejected. A new fact needs a new case. Open it on the same order. Fixor links the new case to the old one only when the old one is `closed`, not `rejected`.
- `evidence_required` means an `evidence` activity has no attachment. Upload the file first. `attachment_unknown` means an `attachment_ids` entry does not exist.
- `reason_required` means a line of the case still has no reason after the classify call. Its `case_line_ids` name those lines. Read the case, propose a reason for each and classify again with every line.
- `customer_not_in_company` means `customer_id` is missing or names no customer of this company. Find the customer again with `erp_customers_find`.
- `owner_not_eligible` means the customer's seller, who owns the case by default, or the person you act for may not act in this company. A person fixes that access in Fixor. Say so and stop.
- `reason_inactive` and `reason_kind_mismatch` mean the reason is retired or of a catalog the case kind does not admit. List the reasons again and pick another.
- `line_not_of_sale` means the sales order line is not of the case's order. `sale_not_of_customer` means the order is of another customer, or not the case's order.
- `authorization_not_active` means the RMA was received, expired or cancelled. A new shipment needs a new request.
- `authority_connector` means an ERP keeps this company's stock, so returns are handled there, not in Fixor.
- Quantities are decimal strings in the product's base unit, such as `"5"`.

## Examples

**Español.**

> Persona: Ferretería Lima dice por WhatsApp que 3 de los 40 rodamientos de la OV-0388 llegaron oxidados. Te paso las fotos.
>
> Llamas a `erp_list_companies` (una sola empresa), a `erp_customers_find` con "Ferretería Lima" y a `erp_sales_read_order` con la OV-0388: la línea de rodamientos 6204-2RS tiene 40 unidades.
>
> Tú: Abro un caso de reclamo de producto (`product_claim`) para Ferretería Lima sobre la OV-0388, prioridad normal, con una línea: 3 rodamientos 6204-2RS, "llegaron oxidados". ¿Confirmas?
>
> Persona: Sí.
>
> Llamas a `erp_aftersales_open_case` con un `request_id` nuevo y `reported_via` `whatsapp`. Fixor responde `applied` con el CAS-000047 en `classifying`, versión 1.
>
> Tú: Abrí el CAS-000047. Ahora subo las dos fotos y las registro como evidencia del caso. ¿Sigo?
>
> Persona: Sí.
>
> Llamas a `erp_organization_upload_attachment` por cada foto y luego a `erp_aftersales_record_case_activity` con `kind` `evidence`, los dos `attachment_ids` y el texto "Fotos del cliente: 3 rodamientos oxidados". Fixor responde `applied`.
>
> Tú: Listo. El caso tiene las fotos como evidencia. Falta clasificar la línea con un motivo. ¿Quieres que te muestre los motivos de reclamo?

**English.**

> Person: Acme wants to send back 5 of the brackets from SO-0412. They ordered too many.
>
> You call `erp_aftersales_list_cases` with Acme's `customer_id` and find CAS-000031, a `commercial_return` on SO-0412. You call `erp_aftersales_read_case` on CAS-000031: its brackets line is classified with reason "ordered in excess". You call `erp_aftersales_read_order_returns` on SO-0412: the brackets line has eligible 20. You call `erp_aftersales_list_return_policies`: commercial returns allow 30 days and need no approval for that reason.
>
> You: This requests a return of 5 brackets from SO-0412 on CAS-000031, back to the Central warehouse. The policy needs no approval, so Fixor should issue an RMA now. Go ahead?
>
> Person: Yes.
>
> You call `erp_aftersales_request_return` with `request_id` `rr-cas31-5brk-9c2e`. Fixor answers `applied`, authorization `RMA-000014`, valid until 2026-11-22.
>
> You: Done. RMA-000014 lets Acme send back 5 brackets until 22 November. Tell me the carrier and tracking number when they ship, and I will record them.

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

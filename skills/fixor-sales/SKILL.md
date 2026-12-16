---
name: fixor-sales
description: Sell with Fixor. Register a customer's request for quotation (RFQ), create a quote from it, change a sent quote as a new version, decide its approval, register the customer's purchase order, record the customer's acceptance and confirm the sales order. Load before the first Fixor call of any question about pricing configuration, RFQs, quotes or cotizaciones (which quotes a customer has, their totals or states, a quote by its number), approvals, quote deliveries, customer purchase orders, acceptances or sales orders.
compatibility: "Requires the Fixor MCP server. Uses the erp_sales_* tools, with erp_customers_*, erp_catalog_*, search_quotes and get_quote, and the generic erp_commands_*, erp_queries_* and erp_batches_* tools for the sales.* commands and reads."
metadata:
  author: Fixor
  version: 0.7.2
---

# Selling with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change, and a decision only the person's roles allow.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What sales holds

A **customer RFQ** (solicitud de cotización) is what one customer asked one company for, line by line, in the customer's own words. Each RFQ line moves from `pending` (no product yet) to `identified` (a catalog product is named) to `offered` (an issued quote answers it), or to `not_offered` when declined. A line is `sourcing` while procurement quotes it (load `fixor-procurement`), and `closed` when nothing more happens to it.

A **quote** (cotización) answers an RFQ. It is a list of numbered **versions** (versiones). Each version is a frozen snapshot of the lines, prices and terms. The **current version** is the issued one the customer has in hand. You create a quote with its first version in one command, and every later change is the quote's next version, also in one command. A version is issued at once, or it waits for an approver (`pending_version`) when the approval rule finds a reason, such as a discount above the person's authority. A version that waits sits beside the current one: the customer's offer stays the current version until the approver approves the new one, which then replaces it. Only one version waits at a time, and a new revision replaces the one that waits.

The customer's **acceptance** names one version and carries their purchase order as evidence. **Converting** an acceptance confirms a **sales order** (orden de venta, which many organizations show as "orden de compra"), and Fixor reserves its stock.

Quotes made before versions existed may still be a **draft** (borrador) with no version. A draft changes line by line with the draft tools and becomes its first version when you issue it. Those tools answer `revise_quote_required` on any quote that has a version.

`erp_sales_read_quote_draft` reads every quote, versioned or not. These fields say what to send:

| Field | What it is | Send it as |
|---|---|---|
| `latest_version_number` | The newest version, issued or waiting | `expected_version_number` on `sales.revise_quote` |
| `revision` | Moves on every change to the quote's lines | `expected_revision` on `sales.revise_quote` and on the draft tools |
| `version` | Moves on every other quote write: delivery, approval decision, acceptance, conversion | `expected_version` on those tools |
| `current_version_id`, `current_version_number` | The issued version, null before the first issue | `version_id` on an acceptance or a delivery |
| `pending_version` | The version that waits for approval, or null | Read it before you decide an approval |

Each line has its `draft_line_id`. Every quote write returns the quote again, so keep the latest values.

## Flows

### Register a customer's request

1. Find the customer with `erp_customers_find`. When the customer is not in Fixor, ask the person whether to create a preliminary customer (`fixor-masters`) or register the RFQ with a requester's name.
2. Register it with `erp_sales_register_rfq`: the lines exactly as the customer wrote them, with quantity and unit, and `received_at` as when the request arrived. Keep the same `received_at` on a retry. Do not clean up the customer's codes or descriptions. When the request came by email or WhatsApp, pass a `source_key` such as `email:<message id>`, so a second attempt returns the same RFQ.
3. Read `possible_duplicates` in the result. If there are any, tell the person before quoting the same request twice.

### Identify the products

1. Read the RFQ with `erp_sales_read_rfq`.
2. For each `pending` line, search the catalog with `erp_catalog_search_products` using the customer's code and description.
3. When one product clearly matches, propose it. When several could match, show the candidates and let the person choose. Then name it with `erp_sales_identify_rfq_line`.
4. When the company will not offer a line, record why with `erp_sales_decline_rfq_line`: `no_supply`, `discontinued`, `withdrawn_by_customer` (final) or `other` with a note.
5. Record calls, messages and notes about the request with `erp_sales_record_rfq_activity`.

### Create the quote

Run `sales.create_quote` through `erp_commands_run`. It creates the quote with every line and issues its first version in one command. Load `fixor-workflow` for how `erp_commands_run` and `erp_commands_describe` work.

1. Read the RFQ with `erp_sales_read_rfq`, and check that each line you quote is `identified`. For a product that is not in the catalog, create a preliminary product from the RFQ line (`fixor-masters`, source `customer_rfq_line`) and identify the line with it.
2. Show the person the lines you will quote: product, quantity and unit. Prices come from the price list and the price rules, so show them after the quote exists.
3. On a yes, run `sales.create_quote` with a new `quote_id` and `version_id` (UUIDs you generate), the `company_id`, the `rfq_id`, the `currency`, and one line per product with its `rfq_line_id`. For a quote with no request behind it, leave out `rfq_id` and name the `customer_id`. Give a line its `tax_code` only to tax it another way than the company's default, such as an exempt sale (an active sale code, `tax:classify`).
4. When the person asks for a lower price, give the line a discount (next flow), not an `override_unit_price`. A discount keeps its reason and goes through the authority levels. An override is a fixed price that skips both.
5. Read the result. When `status` is `issued`, tell the person the quote number and total. When the result has a `pending_version`, the first version waits for approval: tell the person its `reasons` and who may approve. Pass a note for the approver as `approval_note`.

Margins show only when the person may see costs. A null margin is unknown, not zero.

### Change a quote that has a version

Run `sales.revise_quote` through `erp_commands_run`. It replaces the quote's lines and saves them as the next version, issued at once or waiting for approval. Send the whole form, not only the change: a line you leave out is removed.

1. Read the quote with `erp_sales_read_quote_draft`. Keep its `latest_version_number`, its `revision` and each line's `draft_line_id`.
2. Tell the person what changes, line by line, and confirm.
3. Run `sales.revise_quote` with a new `version_id`, `expected_version_number` set to `latest_version_number`, `expected_revision` set to `revision`, and `lines`: every line the next version holds.
   - For a line (línea) the quote (cotización) keeps, send its `line_id` (the `draft_line_id` you read), its `quantity` and its `uom`, and only the fields (campos) that change. A field (campo) you leave out keeps the line's value: its product (producto), text (texto), `rfq_line_id`, `group_id` (`line_group_id` in the read), `option_kind`, `tax_code` and price (precio). A field you send as `null` is cleared, except two: a `null` `tax_code` keeps the code, and `""` sets it back to the company's default; a `null` `discount_intent` takes the line's discount (descuento) back, and the next version prices it from its price list and rules, but a line with a fixed price and no discount keeps that price. A `null` `group_id` or `option_kind` takes the line out of its group (grupo) and clears both. A line that changes its product takes that product's text and price (precio).
   - To keep a line's price or discount, leave `override_unit_price` and `discount_intent` out. Never send the unit price you read back as `override_unit_price`: that turns a discount into a fixed price and loses its percent and reason. Send `override_unit_price` only to set a fixed price, and `null` to clear one.
   - For a new line, leave `line_id` out. A `line_id` the quote does not hold answers `invalid_input`.
4. Send `header` only with the fields that change: contact, delivery site, payment condition, seller or `valid_until`. A field you leave out keeps the quote's. A payment condition also needs the right to change it, and a seller the right to manage sellers.
5. Read the result. When `pending_version` is set, the new version waits for approval and the current version stays the customer's offer: say so, with the reasons. Otherwise the new version is the current one.

`stale_version` means someone changed the quote since you read it. Read it again, show the person what changed, and confirm before you retry.

A quote that waits for its first approval changes the same way: the revision replaces the version that waits.

### Drafts from before versions

Read `references/drafts-before-versions.md` before you change or issue a draft (borrador): a quote with no version yet, made before versions existed or opened by Fixor's assistant. It covers the draft tools and `erp_sales_issue_quote`.

### Configure pricing

Read `references/pricing-configuration.md` before you read or change a company's pricing configuration (configuración de precios): pricing segments (segmentos de precios), base rules by brand, the authority levels of discounts and their limits.

### Give a discount

A line's discount (descuento) has a default, which needs nobody, and authority levels, each tied to a permission. Within a level the person holds, the discount applies. Within a level they lack, the quote needs that level's approval. Above the last level, Fixor refuses it.

1. Preview first with `erp_sales_preview_discount`, for the line (`draft_line_id`) or every line, with the `percent` the person asked for. `your_limit` is the most they may give alone, `ceiling` the most anyone may approve, and `preview` says whether the percent needs approval and who may approve it. The preview writes nothing, on a draft or on a quote with a version.
2. Tell the person what it means before you write. Within their limit: the new total. Above it: who must approve, such as "12% is above your 8%. The new version will need Ana's approval. Go ahead?". Above the ceiling: that nobody may approve it, and offer the ceiling or their limit instead.
3. On a yes, write the discount.
   - On a quote with a version, run `sales.revise_quote` as "Change a quote that has a version" says. Give each discounted line a `discount_intent` with exactly one of `percent`, `amount` (off the unit price) or `net` (the unit price to reach), and the `reason` in the person's words. Leave `set_by` out: Fixor records the person who runs the command as the one who set it. Leave the other lines' price fields out, so they keep their discounts. Above the person's limit, the new version waits for approval: put the reason for the approver in `approval_note`.
   - On a draft from before versions, use `erp_sales_set_line_discount` with exactly one of `percent`, `amount` or `net`, the `reason`, and `expected_revision`. Set one line per call, each with the `revision` the call before it returned. When the result has `approval` with code `discount_above_authority`, the discount is on the draft and waits for its `level`. Offer to ask for the approval with `erp_sales_request_quote_approval` once the draft is ready. A `replayed` outcome carries no `approval`: call `erp_sales_preview_discount` for the line to learn whether it needs one.
4. Never present a discount that waits as approved.
5. Take a discount back on a draft with `erp_sales_clear_line_discount`: the line returns to its price list and rules. On a quote with a version, run `sales.revise_quote` and send that line with `"discount_intent": null`: the next version prices it from its price list and rules. A line with a fixed price and no discount keeps that price; send `"override_unit_price": null` to clear it. A line that leaves `discount_intent` out keeps its discount.

### Find a quote's id

`get_quote` and `search_quotes` report quotes by number and never return an id. The `erp_sales_*` tools take the quote's id (`quote_id`). To go from one to the other:

1. When the person names the quote by its customer, a date or a status, find its number with `search_quotes`. When several quotes match, show their numbers and totals and ask which one.
2. Run `sales.find_quote` through `erp_queries_run` with the `number`, such as `{"number": "0000123"}`. It answers the `quote_id`, the `company_id`, the customer's name, the `status`, `current_version_id`, `pending_version_id` and `version`.
3. `quote_not_found` means no quote the person may see has that number: say so, and ask for the right number. Never pass a number where a tool takes an id: `erp_queries_run` answers `invalid_input` for it, and a dedicated tool refuses it.

### Record a delivery

A delivery is recorded apart from the version: issuing a version sends nothing. When the person sends the quote themselves, offer to record how with `erp_sales_record_quote_delivery`: `whatsapp`, `email` or `manual`, with the `version_id` the customer got, usually `current_version_id`. It is optional. Recording it is a write. A person who says they sent the quote has asked for the record, not confirmed it, so show the quote's number, the version and the channel, end the message with the question that asks for a yes, and wait for it (`fixor-workflow`, "What counts as a yes"). To a person who wrote in English, that is a message such as "Quote 0000123, version 2, went to the customer by email this morning. Shall I record it?" Find the quote's id as "Find a quote's id" says, then read it with `erp_sales_read_quote_draft`: the write needs the `version` and `current_version_id` of that read, made just before it.

### Decide an approval

An approver (aprobador) approves (aprobar) or declines (rechazar) a version that waits for approval, or a draft from before versions whose approval was requested. Approving needs `quotes:approve_send`. Fixor decides whether the person may decide a quote they made or an approval they asked for. It answers `self_approval` unless the organization allows self-approval.

1. Read the quote with `erp_sales_read_quote_draft`, which needs its `quote_id`. Take it from the `document_id` of a `quote` row of `organization.list_waiting_approvals`, which `fixor-start` passes, or which you run through `erp_queries_run` with `kinds` `["quote"]` when the person asks which quotes wait for them. That query lists only the quotes the person may decide now. For a quote the person names by its number or its customer, find its id as "Find a quote's id" says. From the draft, read its `version`, its `pending_version` and its `approval`: the `state`, the `reasons` it needs one and who it was `requested_by`. Decide only a quote with a `pending_version`, or a draft whose `approval.state` is `requested`. Show the person the reasons, who asked and the total.
2. Run the decision only when the person asks for it. Confirm it in one sentence, such as "This approves Q-0231, total USD 18,400, below the 12% margin on line 2. Approve?".
3. On a yes, call `erp_sales_decide_quote_approval` with `decision` `approve`, or `decline` with a `note` for the seller in the person's words.
4. `missing_permission` means the person's role does not approve quotes. `self_approval` means they made the quote or asked for the approval. In both cases, name who can decide, such as a sales manager, and stop.
5. An approved version is issued and becomes the current one. A declined version leaves the current one as it was. After an approval of a draft from before versions, the seller issues it: offer to issue it when the person is also its seller.

### Record the customer's acceptance

1. The customer's purchase order is the evidence, and you must attach it: its number and its file, a photo or PDF in base64. When the person has not given you the file, ask for it. The one exception is a registered customer purchase order (`references/customer-purchase-orders.md`): accepting from it with `evidence.document_id` takes its number, date and file, and the document stands for the file even when it was registered from pasted text. Never accept with neither a file nor a document.
2. Read the draft with `erp_sales_read_quote_draft` to get the quote's `version` and its `current_version_id`. Send them as `expected_version` and `version_id`.
3. Confirm what is accepted: the whole remaining offer, or some lines with quantities.
4. Record it with `erp_sales_accept_quote`. `exceeds_offered_quantity` tells you what is left. An expired offer needs an `exception_reason` in the person's words and a role that may accept expired offers; otherwise Fixor answers `quote_not_acceptable`.
5. The result lists `convertible_acceptances`, each with its `acceptance_line_id`s.

### Register the customer's purchase order

Read `references/customer-purchase-orders.md` before you register, read, match, correct or dismiss a customer purchase order document (orden de compra del cliente), or accept a quote from one with `evidence.document_id`. A seller who uploaded an order on a screen left one there too.

### Confirm the sales order

1. Confirm with the person which acceptance, which lines, and which warehouse ships it.
2. Convert with `erp_sales_convert_acceptance`. When Fixor keeps the company's stock, the order needs a warehouse: the one the person names, or the company default (`warehouse_required` when there is none). When an ERP keeps the stock, send no warehouse.
3. The result has the order number, its lines and its `version`. Fixor reserves stock shortly after.

### Follow an order

- List orders with `erp_sales_list_orders`, optionally for one quote or one status.
- Read one with `erp_sales_read_order`: each line's `reservation_state`, `reserved` and `shortfall`.
- Read what each delivered line cost and its gross margin with `erp_queries_run` and `sales.read_order_costs`. `cost_state` `provisional` means a receipt behind the units still waits for its cost. `status` `not_managed` means the company keeps no stock costs: report the quote's estimate instead.
- Read how it is supplied and delivered with `erp_sales_read_order_supply`: other warehouses that hold stock for it, purchase requirements covering a shortfall, the dispatch order, schedules, shipments and open incidents. Load `fixor-dispatch` to act on the delivery.
- Let other warehouses of the company serve it with `erp_sales_authorize_order_warehouses`. Send the full list, because a warehouse left out is removed.
- Change a confirmed order with `erp_sales_amend_order`: a new quantity for a line, between what is already delivered and what the customer accepted, with a reason.
- List the company's RFQs with `erp_sales_list_rfqs`: the person's own by default, or all of them when they may see them. A row carries the `customer_id`, not the customer's name, and no quotes. `erp_sales_read_rfq` gives its quotes.

## Tools

| Tool | Does |
|---|---|
| `erp_sales_list_rfqs` | List a company's customer RFQs, newest first |
| `erp_sales_read_rfq` | Read one RFQ: lines, states, answering quote lines, activities, duplicates |
| `erp_sales_register_rfq` | Register a customer's RFQ |
| `erp_sales_identify_rfq_line` | Name the catalog product an RFQ line asks for |
| `erp_sales_decline_rfq_line` | Record that an RFQ line will not be offered |
| `erp_sales_record_rfq_activity` | Record a note, message or call on an RFQ |
| `erp_sales_read_quote_draft` | Read a quote with its lines, `latest_version_number`, `revision`, `version`, `current_version_id` and `pending_version` |
| `erp_sales_add_draft_line` | Add a line to a draft from before versions |
| `erp_sales_change_draft_line` | Change a draft line |
| `erp_sales_remove_draft_line` | Remove a draft line |
| `erp_sales_set_draft_line_cost` | Set or clear a draft line's estimated cost and its evidence |
| `erp_sales_preview_discount` | Read the discount a person may give on a draft, who approves more, and what a percent would leave |
| `erp_sales_set_line_discount` | Set a draft line's discount, with its reason |
| `erp_sales_clear_line_discount` | Clear a draft line's discount |
| `erp_sales_reprice_draft` | Price a draft's lines again from today's prices and rules |
| `erp_sales_change_draft_header` | Change a draft's customer, contact, delivery site, payment condition, currency or seller |
| `erp_sales_issue_quote` | Issue a draft from before versions as its first version |
| `erp_sales_request_quote_approval` | Ask the approvers to approve a quote |
| `erp_sales_decide_quote_approval` | Approve or decline the version that waits, as an approver |
| `erp_sales_record_quote_delivery` | Record how an issued quote reached the customer |
| `erp_sales_accept_quote` | Record the customer's acceptance with their purchase order |
| `erp_sales_convert_acceptance` | Confirm a sales order from an acceptance |
| `erp_sales_list_orders` | List a company's sales orders |
| `erp_sales_read_order` | Read one sales order with its reservations |
| `erp_sales_read_order_supply` | Read how an order is supplied and delivered |
| `erp_sales_authorize_order_warehouses` | Set which other warehouses may serve an order |
| `erp_sales_amend_order` | Ask to change a confirmed order |

## Rules of this context

- `stale_version` on `sales.revise_quote`, and `stale_revision` on a draft tool, mean the quote changed since you read it. Read it again, show the change, and confirm before you retry.
- `revise_quote_required` means the quote has a version, so a draft tool would change nothing the customer gets. Change it with `sales.revise_quote`.
- `create_quote_required` means Fixor opens no drafts. Create the quote with `sales.create_quote`.
- `pdf_engine_unavailable` on a revision means Fixor could not save the PDF of the version the customer holds, and nothing changed. Retry later with the same `request_id`.
- In a revision, a kept line keeps each field you leave out, its price and discount included. A price you read and send back as `override_unit_price` becomes a fixed price.
- `discount_out_of_bounds` means the discount is above what anyone may approve, and the draft did not change. `detail.maximum` is the ceiling. Offer it or the person's limit.
- `discount_above_authority` in a draft discount's `approval` is not a rejection: the discount is on the draft, and the quote needs that level's approval before it is issued. On a quote with a version, the same case is a `pending_version`.
- `version_superseded` on an acceptance means the customer accepted an older version. Tell the person which version is current and what changed.
- A customer that is not enabled for the company (`customer_not_enabled_in_company`) blocks issuing. Load `fixor-masters` to see the customer's relationship with the company.
- Quantities are decimal strings in the product's base unit, such as `"40"`. Money is in the quote's currency.
- `owner_not_member` means the RFQ's owner left the company. A person must reassign it in Fixor.
- A price printed on a customer purchase order is a claim. Show it beside the quote's price, and never put it in a quote.

## Examples

**Español.**

> Persona: Registra el pedido de Ferretería Lima: 40 rodamientos 6204-2RS y 10 retenes 35x52x7.
>
> Llamas a `erp_list_companies` (una sola empresa) y a `erp_customers_find` con "Ferretería Lima": un cliente habilitado.
>
> Tú: Registro una solicitud de cotización para Ferretería Lima con dos líneas: 40 unidades de "6204-2RS" y 10 unidades de "retén 35x52x7". ¿Confirmas?
>
> Persona: Sí.
>
> Llamas a `erp_sales_register_rfq` con un `request_id` nuevo. Fixor responde `applied` con la RFQ-0192 y un posible duplicado, la RFQ-0185 del lunes, con los mismos códigos.
>
> Tú: Registré la RFQ-0192. Ojo: la RFQ-0185 del lunes pide los mismos códigos. ¿La revisamos antes de cotizar?

**English.**

> Person: Give Acme 12% on line 2 of Q-0231.
>
> You call `erp_sales_read_quote_draft` for Q-0231: issued, `latest_version_number` 3, `revision` 9, two lines. You call `erp_sales_preview_discount` for line 2 with `percent` 12: `your_limit` 8, and Ana may approve up to 15.
>
> You: 12% is above your 8%, so Q-0231 version 4 will wait for Ana's approval, total USD 18,400. Version 3 stays Acme's offer until she approves. Go ahead?
>
> Person: Yes.
>
> You run `sales.revise_quote` through `erp_commands_run` with a new `version_id`, `expected_version_number` 3, `expected_revision` 9 and both lines. Line 1 names its `line_id`, quantity and unit and nothing else, so it keeps its product, its RFQ line and its price. Line 2 names its `line_id`, quantity and unit, and a `discount_intent` of `percent` 12 with the reason. The result has `pending_version` number 4 with the reason `discount_above_authority`.
>
> You: Done. Version 4 waits for Ana's approval. Acme still has version 3.

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

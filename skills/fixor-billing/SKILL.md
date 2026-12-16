---
name: fixor-billing
description: Bill a company's sales in Fixor as a biller's assistant. Read the work queue of orders to invoice, invoices, credit and debit notes, the billing policy and the payment terms; draft an invoice from a sales order, its shipments, as an advance or of an approved fixed asset sale; prepare it and read Tax's taxes, installments and net payable; draft credit and debit notes, a case line's credit included; send a cleared document by email or WhatsApp; and read fiscal exceptions. A person issues, voids, resolves exceptions, approves the policy and configures series. Load for any question about facturación, factura, boleta, comprobante electrónico, nota de crédito, nota de débito, anticipo, plazo de pago, cuotas, serie, SUNAT, por facturar or incidencia fiscal.
compatibility: "Requires the Fixor MCP server. Uses the generic erp_queries_* and erp_commands_* tools for the billing.* commands and reads; billing has no dedicated tools."
metadata:
  author: Fixor
  version: 0.1.4
---

# Billing with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change. Billing has no tools of its own: every read runs through `erp_queries_run` and every write through `erp_commands_run`, with the names below. Call `erp_queries_describe` or `erp_commands_describe` for the input of one you have not used yet.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What billing holds

Fixor bills a company's sales only when its `billing` domain is `fixor` (read the modes with `organization.list_company_authorities`, in `fixor-masters`). Elsewhere every billing command and read answers `authority_external` or `authority_connector`, and no retry changes that. Sales orders, shipments and cases keep working as before.

- An **invoice** (factura, or a **consumer receipt**, boleta, in Peru) bills a **sales order** (orden de venta): its lines and quantities, the **shipments** (despachos) it covers, or an amount on account as an **advance** (anticipo). The company's **billing policy** (política de facturación) says what may be billed (`basis`: `ordered`, `shipped` or `accepted`) and when the sale counts for accounting (`ready_at`: `issue`, `acceptance` or `delivery`).
- A **draft** (borrador) has no number. **Prepare** (preparar) freezes its revision and asks Tax for its taxes; the read then carries the **determination** (determinación): taxes by line, **regime effects** (retenciones, percepciones, detracciones), the **payment form** (contado or crédito), the **installments** (cuotas) and the **net payable** (neto a pagar).
- **Issue** (emitir) gives the document its fiscal number from a **series** (serie) of its kind, and Compliance sends it to the authority, or clears it at issue in a country with none. The pack chooses the kind from the buyer's tax identity: a RUC gets a factura, a DNI a boleta.
- A document has four states, each with its owner, under `states`: `commercial` (Billing), `electronic` (the authority's answer, through Compliance), `accounting` (`not_ready`, `waiting` or `ready`) and `posting` (Accounting; `not_kept` where the company keeps its books outside Fixor). Read each one; never infer one from another.
- A **credit note** (nota de crédito) names its original invoice, a `reason_class` (`return`, `discount`, `correction` or `annulment`) and the lines it credits. A **debit note** (nota de débito) adds an amount with its own due date (`interest`, `price_increase` or `penalty`). The original never changes, and the notes never credit more than it billed.
- A **payment term** (plazo de pago) has versions; an active version's installments split the net payable. A **fiscal exception** (incidencia fiscal) is an open problem a person resolves: `late_rejection`, `void_refused` or `outcome_unknown`.

Each read answers the `actions` the backend offers for that document now, such as `edit`, `discard`, `prepare`, `issue`, `void`, `credit`, `debit`, `send` or `resolve_exception`. Offer only those, and never work one out from a status.

| Status | Next step | Who takes it |
|---|---|---|
| `draft` | Revise, prepare or discard | You |
| `prepared` | Issue, or revise (back to draft) | A person with billing:issue issues |
| `issuing`, `issued` | Send, credit, debit, or void inside the annulment window | You send and draft notes. A person voids |
| `voided`, `discarded` | Nothing. A voided invoice's units are billable again; draft its replacement with `replaces` | You draft the replacement |

## Flows

### Find what to bill

1. Read the work queue with `billing.list_work_queue` and the `company_id`: the orders with billable quantities, each with its actions.
2. Read one order with `erp_sales_read_order`. Its `billing` block names the basis and, per line, what was shipped, accepted, invoiced and is still billable, with the invoices already drawn on it.
3. List documents with `billing.list_invoices`, `billing.list_credit_notes` and `billing.list_debit_notes`, by `status` or `sales_order_id`, and read one with `billing.read_invoice` (input `invoice`), `billing.read_credit_note` or `billing.read_debit_note`.

### Draft an invoice from an order

1. Confirm, then draft with `billing.draft_invoice`: the `sales_order_id` and, when the person asks, `lines` (each an `order_line_id` and a `quantity`; empty bills everything billable), `shipment_ids`, the `payment_term_id` and the `issue_date`. For an advance, `operation` `advance` and an `advance_amount` before tax. To deduct an advance, `deductions` with its `advance_invoice_id` and `amount`. For the sale of a fixed asset, `operation` `asset_sale` and the approved disposal's `disposal_id` in place of a `sales_order_id`: the invoice has one line with the disposal's description and price, and names no product.
2. Fix a draft with `billing.revise_invoice_draft` at its `expected_version`, leaving out what you do not change. Drop one nobody needs with `billing.discard_invoice`.
3. `sales_order_not_billable` means nothing is billable under the policy's basis yet: say what the order still lacks (a shipment, a delivery, an acceptance). `buyer_tax_identity_missing` means the customer needs a tax identity first, in `fixor-masters`.

### Prepare and read the taxes

1. Before preparing, you may show the person what Tax would compute with `tax.quote_taxes`, a sale with the draft's lines, date and currency, and, for a foreign currency, the exchange rate the draft carries (`rate`). It writes nothing.
2. Prepare with `billing.prepare_invoice`. Tax answers through the event relay, so read the invoice again until it reads `prepared`, or a `draft` whose `problem` names Tax's reason, such as `tax_code_missing`, `rate_version_missing` or `currency_rate_missing`.
3. Report the determination: totals, taxes by line, regime effects, the net payable and the installments. `payment_term_incomplete` means the term has no active version; `exceeds_unbilled_total` means an advance above what is left to bill.
4. Tell the person the invoice is ready, and who issues it.

### Draft a credit or a debit note

1. Read the original with `billing.read_invoice`; its `actions` include `credit` or `debit` once it is issued and cleared.
2. Confirm, then draft with `billing.draft_credit_note`: the `original_invoice_id`, the `reason_class`, a `reason`, and `lines` by `original_line_number` with a `quantity` or an `amount`. For an after-sales **case line** (línea de caso) decided refund or credit, send its `case_line_id`: with no lines the note credits the units the case decided, and once it is issued and accepted it becomes the line's settlement. Nobody types a reference.
3. Draft a debit note with `billing.draft_debit_note`: the `original_invoice_id`, a `reason_class`, a `reason`, a `due_date` and `lines` with a `description`, an `amount` and a `tax_code`.
4. Prepare each with `billing.prepare_credit_note` or `billing.prepare_debit_note`. `note_exceeds_original` as the note's problem, or `exceeds_creditable_amount` on issue, means earlier notes already credit what the original billed. `original_required` means a note needs its original.

### Send a cleared document

1. Read the document: only one whose `electronic` state is accepted reaches the customer, and its `actions` include `send`.
2. Read the customer's contacts with `erp_customers_read`. A document goes only to a contact of its own customer.
3. Confirm, then send with `billing.send_invoice`: the `document_id`, the `document_type` (`invoice`, `credit_note` or `debit_note`), the `contact_id`, the `channel` (`email` or `whatsapp`) and an optional `message`. The customer gets the PDF and XML and a download link. The read lists each send under `sends`. Revoke a link with `billing.revoke_document_link` and its `link_id`.
4. `document_not_cleared` means the document is a draft, not yet accepted or rejected. `channel_unavailable` means the company has no gateway for that channel.

### Watch fiscal exceptions

1. A document with an open exception reads it under `exception`, with its `kind`, and offers `resolve_exception` to a person.
2. `late_rejection`: the authority rejected an accepted document. Nothing posted changes; a person voids it and you draft its replacement. `void_refused`: the authority kept the document; Billing drafted a full annulment credit note for a person to issue. `outcome_unknown`: the authority has not answered; Fixor keeps asking under the same number. Ask Compliance to query it again with `compliance.recheck_fiscal_document` and the fiscal document's id from `erp_compliance_read_clearance`.

### Prepare a policy or a payment term

1. Read them with `billing.list_billing_policies` and `billing.list_payment_terms`, and the series with `compliance.list_fiscal_series`.
2. Draft a policy version with `billing.draft_billing_policy`, stating each field the person asks to change. Define a term with `organization.define_payment_term` (a `code` and `name`) and draft its version with `organization.draft_payment_term_version`: a `form`, a `basis` and `installments`, each a `share` in ten-thousandths and its `days`, summing to 10000 for credit.
3. Each waits for a person to approve or activate it.

## Tools

Billing has no tool class. Its reads run through `erp_queries_run` and its writes through `erp_commands_run`, the tools of `fixor-workflow`; the order read and the customer's contacts come from `erp_sales_read_order` and `erp_customers_read`, and a clearance from `erp_compliance_read_clearance`.

| Step | Query or command |
|---|---|
| Work queue | `billing.list_work_queue` |
| List and read | `billing.list_invoices`, `billing.read_invoice`, `billing.list_credit_notes`, `billing.read_credit_note`, `billing.list_debit_notes`, `billing.read_debit_note` |
| Invoice draft | `billing.draft_invoice`, `billing.revise_invoice_draft`, `billing.prepare_invoice`, `billing.discard_invoice` |
| Notes | `billing.draft_credit_note`, `billing.revise_credit_note_draft`, `billing.prepare_credit_note`, `billing.discard_credit_note`, `billing.draft_debit_note`, `billing.revise_debit_note_draft`, `billing.prepare_debit_note`, `billing.discard_debit_note` |
| Sends | `billing.send_invoice`, `billing.revoke_document_link` |
| Taxes before preparing | `tax.quote_taxes` |
| Policy, terms and series | `billing.list_billing_policies`, `billing.draft_billing_policy`, `billing.list_payment_terms`, `organization.define_payment_term`, `organization.draft_payment_term_version`, `compliance.list_fiscal_series` |
| Recheck | `compliance.recheck_fiscal_document` |

### What a person decides

An invoice is a legal document: it spends a number and raises a debt. Fixor marks these commands human_only and refuses them to an agent acting on its own (`issuer_not_human`, `voider_not_human`, `approver_not_human`, `configurer_not_human`). Over MCP these commands come back `held_for_person` with a proposal id, whoever asks: a person approves it as a card in the Fixor app, where it runs, and not before, so the person's request through this connection starts a card and does not decide. Through this connection you act as the person, with their authority. Run one only when the person asks for that decision and confirms it in their words, and only where their role allows it; never decide on your own. `missing_permission` or `self_approval` means someone else decides: name who, and stop. The person decides on Fixor's billing pages.

| Decision | Command | Who decides |
|---|---|---|
| Issue an invoice or a debit note | `billing.issue_invoice`, `billing.issue_debit_note` | billing:issue |
| Issue a credit note | `billing.issue_credit_note` | billing:credit |
| Void a document inside the annulment window | `billing.void_invoice`, `billing.void_credit_note`, `billing.void_debit_note` | billing:void |
| Resolve a fiscal exception | `billing.resolve_fiscal_exception`, `billing.resolve_credit_note_fiscal_exception`, `billing.resolve_debit_note_fiscal_exception` | billing:void |
| Approve a billing policy | `billing.approve_billing_policy` | billing:approve_policy, not the person who drafted it |
| Activate or retire a payment term | `organization.activate_payment_term_version`, `organization.retire_payment_term` | payment_terms:activate |
| Configure or retire a fiscal series | `compliance.configure_fiscal_series`, `compliance.retire_fiscal_series` | compliance:configure |

## Rules of this context

- `missing_permission` means the person's role does not take that step. `self_approval` means they drafted the policy they would approve. Name who can and stop.
- `fiscal_problems` on issue lists the pack's problems in `detail`, such as `series_not_configured`: a series is missing for the document's kind. Say so; a person configures it.
- `void_window_closed` means the annulment window passed. The read then offers `credit`: draft a credit note instead.
- `exceeds_billable_quantity` means another invoice took those units first. Read the order again and draft what is still billable.
- `advance_not_deducted` means the order's invoices and undeducted advances would pass its total: deduct the advance on the goods invoice.
- `disposal_invoiced` means the disposal already has an invoice that is not voided or discarded. `disposal_not_billable` means the disposal is not an approved sale with a buyer and a price, or was already invoiced.
- `determination_stale` or `invoice_not_prepared` means the invoice changed since it was prepared. Prepare it again.
- `external_original_not_permitted` means a note of an invoice issued outside Fixor needs billing:credit_external.
- Never invent a tax code, a rate, a series or an amount. Tax, Compliance and the policy answer each one, or refuse with a reason.

## Examples

**Español.**

> Persona: Envíale al cliente la factura F001-87 por WhatsApp.
>
> Llamas a `erp_queries_run` con `billing.list_invoices` y `billing.read_invoice`: F001-87 está emitida, aceptada por la autoridad y ofrece `send`. `erp_customers_read` muestra a Rosa Quispe, de compras, con teléfono.
>
> Tú: Envío la factura F001-87 a Rosa Quispe por WhatsApp, con el PDF, el XML y un enlace de descarga. ¿La envío?
>
> Persona: Sí.
>
> Llamas a `erp_commands_run` con `billing.send_invoice`, `channel` `whatsapp` y `request_id` `send-f00187-5b2e`.
>
> Tú: Listo, F001-87 salió por WhatsApp a Rosa Quispe. El envío queda registrado en la factura.

**English.**

> Person: Invoice order SO-000412 on 30/60 days.
>
> You call `erp_queries_run` with `billing.list_payment_terms` and find the term Crédito 30/60 días with an active version, then `erp_sales_read_order`: its `billing` block shows 10 units accepted and billable, and offers `invoice`.
>
> You: This drafts an invoice of SO-000412 for its 10 billable units on Crédito 30/60 días, dated today, and asks Tax for its taxes. Go ahead?
>
> Person: Yes.
>
> You call `erp_commands_run` with `billing.draft_invoice` and `request_id` `inv-so412-3a9c`, then `billing.prepare_invoice`. Reading `billing.read_invoice` again, it is `prepared`: net 1,000.00, IGV 180.00, total 1,180.00, a split payment of 141.60, net payable 1,038.40 in two installments of 519.20.
>
> You: The invoice is prepared. Someone with permission to issue invoices issues it from the billing page; Fixor numbers it then and sends it to SUNAT.

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

---
name: fixor-finance
description: Keep a company's receivables and payables in Fixor as an accounts assistant. Read receivables and payables, one obligation with its installments, applications and holds, aging, a partner's account as of a date and the reconciliation of each subledger; register a supplier invoice, preview its match and place a payment hold; prepare a reschedule or a financial configuration; read bank accounts, their balances and money movements, record a movement waiting for evidence, draft the treasury policy, prepare payment runs and own transfers, read cash and group petty cash expenses in claims; work collections, hand-offs and exports. A person validates supplier invoices, decides exceptions, applies and reverses credits, lifts holds and records reconciliations. Load for cuentas por cobrar, cuentas por pagar, cartera, estado de cuenta, factura de proveedor, conciliación, retención de pago, cuotas, tesorería, cuentas bancarias, movimientos de dinero, lotes de pago, transferencias propias, caja, arqueo or caja chica.
compatibility: "Requires the Fixor MCP server. Uses the generic erp_queries_* and erp_commands_* tools for the finance.*, procurement.* (supplier invoices) and assistance.* commands and reads, and erp_procurement_get_purchase_order."
metadata:
  author: Fixor
  version: 0.9.1
---

# Receivables and payables with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change. Finance has no tools of its own: every read runs through `erp_queries_run` and every write through `erp_commands_run`, with the names below. Call `erp_queries_describe` or `erp_commands_describe` for the input of one you have not used yet.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What finance holds

Fixor keeps a company's receivables and payables only when its `finance` domain is `fixor` and a **financial configuration** (configuración financiera) is active. Elsewhere every finance read answers `authority_external` or `authority_connector`, and no retry changes that. Supplier invoices need the `procurement` domain in Fixor and an approved **match policy** (política de conciliación).

- An **obligation** (obligación) is what one document owes: a sale invoice, debit note or credit note, or a supplier invoice. A **receivable** (cuenta por cobrar) is the customer's, a **payable** (cuenta por pagar) the supplier's. A credit note opens a **credit** (crédito). Nothing edits an obligation's nominal.
- Its **installments** (cuotas) come from its document's schedule. A **reschedule** (reprogramación) makes a new schedule version and keeps the earlier one.
- An **application** (aplicación) moves a credit onto installments of a charge of the same partner and direction. A credit note applies to the invoice it corrects by itself, where the configuration says so. A **reversal** (reversión) undoes one.
- Each installment reads three amounts: **posted** (contabilizado), what the ledger recognized less what applied; **in process** (en proceso), what applications pending the ledger hold; and **available** (disponible), posted less in process. An obligation `pending_ledger` shows nothing owed until its entry posts.
- A **payment hold** (retención de pago) keeps a supplier, a payable or one installment out of payment. It never stops a credit from applying. A match exception that holds the payment places one with the reason `match_exception`; the exception's approval lifts it.
- A **supplier invoice** (factura de proveedor) is registered, matched against its purchase order and receipts, and validated by a person. Its exceptions (`price_over`, `quantity_over_received`, `no_purchase_order`, `duplicate_suspected` and the rest) block it or hold its payable, as the match policy says.

Each read answers the `actions` the backend offers for that document now, such as `apply`, `reschedule`, `hold`, `lift` or `reverse`. Offer only those, and never work one out from a status.

## Flows

### Read what is owed

1. List with `finance.list_receivables` or `finance.list_payables` and the `company_id`, by `partner_id`, `status`, `settlement` or `due_on_or_before`.
2. Read one with `finance.read_obligation` (input `company_id` and `obligation`): its installments with their three amounts, its applications, its holds, its schedule versions and its ledger link.
3. Read aging with `finance.read_aging`: a `direction`, an `as_of` cut-off, and optionally a `partner_id`, `currency`, `branch_id` or `seller_id`. Each open installment sits in the bucket of its days overdue; credits are a column of their own, and obligations the ledger has not recognized are listed apart under `not_recognized`.
4. Read one partner's account with `finance.read_partner_account`: the `partner_id`, the `direction` and an `as_of` date. A date in the past reproduces that day: later movements do not show.

### Pay what may be paid

1. Read `finance.list_payable_installments`. Each installment says whether it is `eligible` today and, when not, its `reasons`: `on_hold`, `pending_ledger`, `nothing_available` or `not_open`, with the `hold_ids` that cover it.
2. Tell the person what is eligible and what holds the rest. To pay it, prepare a payment run: read `references/treasury.md`.

### Register a supplier invoice

1. Read the purchase order with `erp_procurement_get_purchase_order` and what is still to invoice with `procurement.list_uninvoiced_receipts`.
2. Confirm, then register with `procurement.register_supplier_invoice`: the supplier, the `kind`, the fiscal key (`document_type`, `series`, `number`), the dates, the printed total and tax, and the lines, each an order line with its quantity and unit price, or an expense or a charge. On a credit note (nota de crédito), an order line returns units (devolución), and an `order_price` line is a price credit (rebaja de precio) on units already invoiced: its quantity and the price taken off each, more than zero. It returns nothing, lowers the received units' cost, and is never capital.
3. Once Tax records its taxes, preview the match with `procurement.preview_invoice_match` (input `invoice`). It writes nothing: report the exceptions it would raise and the status it would reach.
4. A person validates it. `supplier_invoice_duplicate` means the company already registered that document with other content.

### Hold a payment

1. Read the configuration's hold reasons with `finance.read_financial_configuration`.
2. Confirm, then hold with `finance.place_payment_hold`: a `scope` (`supplier`, `payable` or `installment`), its `target_id`, a configured `reason` and a `note`. `hold_reason_unknown` means the configuration lists no such reason.

### Reconcile the subledgers

1. Read `finance.reconcile_subledger` with a `direction` and an `as_of` cut-off. `reconciled` means the subledger equals its control accounts in every currency. `with_differences` lists each by document: `ledger_only`, `subledger_only`, `amount_differs` or `date_differs`. `not_kept` means the company keeps its books outside Fixor.
   The report also holds `account_totals`, one row per control account and currency; a difference on one account never offsets another.
2. The report corrects nothing. Explain each difference to the person; a person records the run with a note on each one.

### Prepare a reschedule or a configuration

1. Request a new schedule with `finance.request_reschedule`: the obligation, the installments it proposes and a reason. A person with the reschedule level decides it.
2. Draft a financial configuration with `finance.draft_financial_configuration` and submit it with `finance.submit_financial_configuration`. The read lists its `problems`, such as `ledger_not_ready` when the company's books are not active yet. A person approves it.

## Tools

Finance has no tool class. Its reads run through `erp_queries_run` and its writes through `erp_commands_run`, the tools of `fixor-workflow`; the purchase order comes from `erp_procurement_get_purchase_order`.

| Step | Query or command |
|---|---|
| Lists and one obligation | `finance.list_receivables`, `finance.list_payables`, `finance.read_obligation`, `finance.list_applications`, `finance.suggest_applications` |
| Aging, account and payments | `finance.read_aging`, `finance.read_partner_account`, `finance.list_payable_installments`, `finance.list_payment_holds` |
| Reconciliation | `finance.reconcile_subledger`, `finance.list_reconciliation_runs` |
| Configuration | `finance.read_financial_configuration`, `finance.draft_financial_configuration`, `finance.submit_financial_configuration`, `finance.list_partner_profiles`, `finance.configure_partner_profile` |
| Supplier invoices | `procurement.list_supplier_invoices`, `procurement.read_supplier_invoice`, `procurement.register_supplier_invoice`, `procurement.revise_supplier_invoice`, `procurement.preview_invoice_match`, `procurement.list_uninvoiced_receipts` |
| Holds and reschedules | `finance.place_payment_hold`, `finance.request_reschedule` |

### What a person decides

These commands move a balance, validate a document or lift a hold. Fixor marks them human_only. Over MCP these commands come back `held_for_person` with a proposal id, whoever asks: a person approves it as a card in the Fixor app, where it runs, and not before, so the person's request through this connection starts a card and does not decide. Through this connection you act as the person, with their authority. Run one only when the person asks for that decision and confirms it in their words, and only where their role allows it; never decide on your own. `missing_permission` or `self_approval` means someone else decides: name who, and stop.

The load of a cut-over opens its balances with `finance.open_migrated_obligation` and `finance.load_treasury_opening`. They run after a person switches the company to Fixor (`fixor-cut-over`), as human_only commands: over MCP they come back `held_for_person` as well, and you never run them yourself.

| Decision | Command | Who decides |
|---|---|---|
| Validate a supplier invoice, record its fiscal validity, redate or void it | `procurement.validate_supplier_invoice`, `procurement.record_fiscal_validity`, `procurement.redate_supplier_invoice`, `procurement.void_supplier_invoice` | procurement:validate_invoices |
| Decide a match exception | `procurement.decide_invoice_exception` | A person who holds the exception's level and did not register the invoice |
| Apply or reverse a credit, substitute an obligation | `finance.apply_to_obligation`, `finance.reverse_application`, `finance.substitute_obligation` | finance:apply, finance:reverse_applications, finance:substitute |
| Lift a payment hold | `finance.lift_payment_hold` | finance:lift_payment_holds, another person where the reason says so |
| Decide a reschedule, approve a configuration | `finance.decide_reschedule`, `finance.approve_financial_configuration` | finance:approve_reschedules, finance:approve_configuration |
| Record a reconciliation | `finance.record_subledger_reconciliation` | finance:reconcile |
| Correct a payment confirmation recorded against the wrong instruction | `finance.request_confirmation_correction`, then `finance.correct_instruction_confirmation` | finance:confirm_payments asks; finance:resolve_unknown_payments applies, someone other than who asked |

## Rules of this context

- `missing_permission` means the person's role does not take that step; `self_approval` and `self_release` mean they would decide what they started. Name who can and stop.
- `exceeds_available` means another application took the amount first. Read the obligation again.
- `pending_ledger` on an obligation means its entry has not posted: a closed period, or the posting monitor holds it. Nothing is owed or payable until it posts.
- `period_closed` on an application or a reversal leaves it in process. The accountant answers it in the posting monitor.
- Never invent an amount, a due date or a hold reason. The document, the configuration and the ledger answer each one, or refuse with a reason.

## Treasury and collections

Read `references/treasury.md` before you read a bank account (cuenta bancaria), its balances or its money movements (movimientos de dinero), record a movement, read a party's statement with its unapplied money (dinero sin aplicar), prepare or follow a payment run (lote de pago), move money between the company's own accounts (transferencia entre cuentas propias), read cash (caja) or group petty cash (caja chica) expenses in a claim, or draft the treasury policy.

Read `references/collections.md` before you work overdue receivables: the collection worklist (lista de trabajo de cobranza), a collection case (caso), a promise to pay (promesa de pago), a dispute (disputa), a hand-off (derivación), or a reminder (recordatorio) to a customer.

## Assistance

Fixor's assistance (RFC 0072) reads and prepares in the finance area and decides nothing in it. `fixor-assistance` teaches its findings and its policy sources; this section is what finance adds. Run each read through `erp_queries_run` and each write through `erp_commands_run`, and read the `held_for_person` and `refused_over_mcp` flags of `erp_commands_find` and `erp_commands_describe` before you offer a decision.

- **Reads:** `assistance.metrics` (what the assistance did in the company over a window of days, per use case version), `assistance.suggestions` (its suggestions with evidence, confidence and outcome), `assistance.payment_selection` (what to pay from an account), `assistance.predicted_payment_range` (when a customer is likely to pay), `assistance.credit_dossier` (a customer's credit file) and `finance.suggest_applications` (credits that could apply to a charge). A suggestion carries its evidence and says when it has none: report it as it comes, never as a probability.
- **Prepared by an agent:** `banking.propose_match`, `finance.propose_payment_run`, `finance.place_payment_hold` and `credit.propose_credit_limit`. Each stays a proposal until a person decides it.
- **Held for a person.** Over MCP these come back `held_for_person` with a proposal id. A person approves it as a card in the Fixor app, where it runs, and not before; tell the person to expect the card and stop. This holds for every command in "What a person decides" and for the treasury steps that a person decides:

| Area | Commands |
|---|---|
| Applications and credit | `finance.apply_to_obligation`, `credit.decide_credit_limit`, `credit.decide_credit_override` |
| Payment runs | `finance.approve_run`, `finance.reject_run`, `finance.revoke_run_approval`, `finance.confirm_instruction`, `finance.reject_instruction`, `finance.record_instruction_return`, `finance.report_delivery_unknown`, `finance.resolve_unknown_instruction` |
| Own transfers | `finance.approve_own_transfer`, `finance.reject_own_transfer`, `finance.confirm_transfer_leg`, `finance.record_transfer_return`, `finance.report_transfer_unknown` |
| Movements and balances | `finance.confirm_movement`, `finance.reject_movement`, `finance.reverse_movement`, `finance.identify_receipt`, `finance.record_bank_balance`, `finance.rebuild_installment_balances` |
| Cash | `finance.open_cash_session`, `finance.start_cash_count`, `finance.record_cash_count`, `finance.approve_cash_count`, `finance.resolve_cash_difference`, `finance.decide_expense_claim` |
| Policy and configuration | `finance.approve_treasury_policy`, `finance.return_financial_configuration` |

- **Refused.** `finance.release_run` is never run over MCP: it answers `agent_not_allowed`, and a person releases the run in the app. So are the commands that open, change or close a bank or beneficiary account.
- **The rule for every figure.** Quote each figure with its scope (company, currency and as-of date) and the query that returned it, for example "S/ 4,200.00, company PE01, as of 2027-03-31, from `assistance.payment_selection`". Never state a figure the read did not return, and say when a read answered `authority_external` or `authority_connector`: the figure is not Fixor's to give.

## Examples

**Español.**

> Persona: ¿Cuadra la cartera con la contabilidad al cierre de octubre?
>
> Llamas a `erp_queries_run` con `finance.reconcile_subledger`, `direction` `receivable` y `as_of` `2026-10-31`. El reporte dice `with_differences`: una sola diferencia `ledger_only` de PEN 118.00 en la cuenta de control 1212: un asiento sin cuenta por cobrar detrás.
>
> Tú: Al 31 de octubre la cartera y la cuenta 1212 difieren en S/ 118.00, por un asiento sin cuenta por cobrar detrás. Nada se corrige solo. Quien tenga el permiso de conciliar registra la conciliación con una nota en esa diferencia.

**English.**

> Person: Which supplier invoices can we pay this week?
>
> You call `erp_queries_run` with `finance.list_payable_installments`, `due_on_or_before` next Friday. Three installments are eligible, of PEN 1,180.00, PEN 590.00 and PEN 236.00. A fourth, Ferretería Lima's PEN 412.00, is not: its reason is `on_hold`, with one hold id. `finance.list_payment_holds` gives that hold's reason, `match_exception`.
>
> You: Three installments due by Friday may be paid: PEN 1,180.00, PEN 590.00 and PEN 236.00. A fourth, Ferretería Lima's PEN 412.00, is held by a match exception on its supplier invoice. Someone with the exception's approval level decides it on the supplier invoice page, and its hold lifts then.

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

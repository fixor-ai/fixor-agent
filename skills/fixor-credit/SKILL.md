---
name: fixor-credit
description: Work a company's customer credit in Fixor as a seller's or credit analyst's assistant. Read why a sales order waits for credit or is blocked, a customer's credit profile, limits, exposure and available credit; simulate whether an order fits before converting a quote; ask credit again for a waiting order; request a credit override for a blocked order; and propose a credit limit. A person decides limits, overrides, blocks, policies and profiles. Also guarantees, the utilization report, the decision export and the opening load of limits. Load for any question about crédito, línea de crédito, límite de crédito, cupo, disponible, pedido bloqueado por crédito, excepción de crédito, reserva de crédito, garantía or exposición.
compatibility: "Requires the Fixor MCP server. Uses the generic erp_queries_* and erp_commands_* tools for the credit.* commands and reads, with erp_sales_* for the order a check is about."
metadata:
  author: Fixor
  version: 0.1.3
---

# Credit with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change. Credit has no tools of its own: every read runs through `erp_queries_run` and every write through `erp_commands_run`, with the names below. Call `erp_queries_describe` or `erp_commands_describe` for the input of one you have not used yet.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What credit holds

Fixor checks credit only in a company whose `finance` domain is `fixor` and that activated a credit policy (read the modes with `organization.list_company_authorities`, in `fixor-masters`). Elsewhere every order confirms as before, and the credit reads answer `authority_external`, `authority_connector` or an empty list.

- A **profile** (perfil de crédito) is a paying customer's credit in one company. It is `pending`, `active`, `suspended` or `closed`, and it may cover several customers.
- A **limit version** (versión de límite) is an amount in one currency for a period, `standing` or `temporary`. The **limit in force** (límite vigente) is the temporary version that covers today, or else the standing one.
- A **hold** (reserva de crédito) is the credit a confirmed order consumes. **Exposure** (exposición) is the profile's open holds and receivables in the limit's currency. **Available** (disponible) is the limit in force, plus the tolerance, less the exposure.
- A **check** (evaluación) answers each conversion and each amendment that asks for more: `held` (the order confirms), `blocked` (the order is `credit_blocked`, with reasons) or `undecided` (the order waits in `awaiting_credit`, because a rate or the receivables were missing).
- An **override** (excepción de crédito) asks a person to let one blocked order through. It is `requested`, then `approved` or `rejected`, and a check applies an approved one. It grants nothing until a person other than the requester and the order's creator approves it.

An order read answers its `credit` block, with the last check's reasons, and `available_actions`, such as `ask_credit` and `request_credit_override`, each enabled or with the code that refuses it. Offer only those, and never work one out from a status.

| Order status | Next step | Who takes it |
|---|---|---|
| `awaiting_credit` | Ask credit again once the missing source is back | You, with `sales.recheck_order_credit` |
| `credit_blocked` | Shrink the order, or request an override | You request. A credit approver decides |
| `confirmed` | Nothing for credit | |

## Flows

### Explain a blocked or waiting order

1. Read the order with `erp_sales_read_order`. Its `credit` block lists the reasons, such as `over_limit`, `overdue`, `no_limit`, `limit_expired`, `profile_blocked`, `rate_missing` or `rate_stale`.
2. Read the customer's profile with `credit.list_credit_profiles` (by `customer_id`) and `credit.read_credit_profile`, and the figures with `credit.read_credit_exposure`: limit, tolerance, held, receivable, exposure and available. Its `receivables` list each invoice the customer still owes, with what is overdue and for how many days. An `overdue` block stands whatever the limit: the customer pays, or a person with the level approves an override the policy lets waive `overdue`.
3. Say why in the person's words, with the figures. Never guess a figure the read did not return.

### Simulate before converting

1. Before a conversion, read `credit.read_credit_availability` with the `company_id`, the `customer_id`, the `amount` and the `currency`. It writes nothing and answers whether the order would be held, blocked or undecided, with the reasons and the figures.
2. Tell the person what the conversion would do. The conversion itself checks again, so the answer may change if another order takes the credit first.

### Ask credit again

1. An order `awaiting_credit` offers `ask_credit` once its missing source can answer, such as a rate recorded today.
2. Confirm, then run `sales.recheck_order_credit` with the order's `expected_version`. Read the order again: it is `confirmed`, `credit_blocked` or still waiting.

### Request an override

1. Read the order: it must be `credit_blocked` and offer `request_credit_override` enabled.
2. Ask the person why the order should go through, if they did not say. The request keeps the reason.
3. Confirm, then run `credit.request_credit_override` with the `company_id`, a new `override_id`, the `sales_order_id`, the `reason` and any `attachments`.
4. `order_not_blocked` means credit did not block the order. `override_open` means the order already has a request waiting. `reason_not_waivable` means the block is one an override cannot lift, such as a manual profile block. Read the request with `credit.read_credit_override`, or list them with `credit.list_credit_overrides`.
5. Tell the person who decides: someone with credit:approve whose approval level covers the excess, on the approvals page.

### Record a guarantee

1. A guarantee (garantía) covers part of a profile's exposure only under a factor the policy sets for its type, and only while it is active and unexpired.
2. Read them with `credit.list_credit_guarantees`. Recording, verifying, activating and releasing are a person's (see below): prepare the details and name who records it.

### Read the reports

1. `credit.read_credit_utilization` answers each open profile's figures now, with the date, the policy's rate type and age, and every rate used.
2. `credit.export_credit_decisions` answers each override with who asked and why, who decided and when, the validity and the order.
3. For a file of either, run `exports.request` with the query's name as `list` and the `company_id` as input, as `fixor-workflow` says.
4. `credit.list_credit_profiles` with `figures_differ` lists the profiles whose stored figures a reconciliation found differing from their sources. A person's review recomputes them.

### Load opening limits

1. At a cut-over, run `credit.load_opening_credit_limits` with a new `batch_id` and the `rows`, each a `customer_tax_id` or `customer_source_key`, an `amount` and a `valid_from`. A batch loads once.
2. Read it with `credit.read_credit_opening_batch`. A known customer gets a pending profile and a proposed limit with source `opening`; an unknown one is quarantined with its `reason`, such as `customer_unknown`. Nothing is in force until a person approves each limit.

### Propose a limit

1. Read the profile and its limits with `credit.list_credit_limits`.
2. Confirm, then run `credit.propose_credit_limit` with the `profile_id`, the `amount`, the `currency`, the `kind`, the `valid_from` and, for a temporary limit, the `valid_to`, with a `reason` and the evidence the policy asks for. `credit_evidence_required` means the policy wants an attachment first.
3. The proposal waits for a person whose approval level covers it.

## Tools

Credit has no tool class. Its reads run through `erp_queries_run` and its writes through `erp_commands_run`, the tools of `fixor-workflow`; the order read comes from `erp_sales_read_order`.

| Step | Query or command |
|---|---|
| Orders waiting for credit | `credit.list_credit_orders` |
| Profiles and figures | `credit.list_credit_profiles`, `credit.read_credit_profile`, `credit.read_credit_exposure`, `credit.list_credit_checks` |
| Simulate | `credit.read_credit_availability` |
| Limits | `credit.list_credit_limits`, `credit.propose_credit_limit` |
| Overrides | `credit.request_credit_override`, `credit.list_credit_overrides`, `credit.read_credit_override` |
| Ask again | `sales.recheck_order_credit` |
| Policy | `credit.list_credit_segments`, `credit.list_credit_policies` |
| Guarantees | `credit.list_credit_guarantees` |
| Reports | `credit.read_credit_utilization`, `credit.export_credit_decisions` |
| Opening load | `credit.load_opening_credit_limits`, `credit.read_credit_opening_batch` |

### What a person decides

Credit lets a customer owe the company money. Fixor marks these commands human_only and refuses them to an agent acting on its own. Over MCP these commands come back `held_for_person` with a proposal id, whoever asks: a person approves it as a card in the Fixor app, where it runs, and not before, so the person's request through this connection starts a card and does not decide. Through this connection you act as the person, so run none of them, even when their role allows it: prepare the work, name who decides, and stop. The person decides on Fixor's credit and approvals pages.

| Decision | Command | Who decides |
|---|---|---|
| Approve or reject a limit | `credit.decide_credit_limit`, `credit.suspend_credit_limit` | credit:approve, at a level that covers it, not the proposer |
| Approve, reject or revoke an override | `credit.decide_credit_override`, `credit.revoke_credit_override` | credit:approve, not the requester nor the order's creator |
| Block a profile or lift a block | `credit.block_credit_profile`, `credit.lift_credit_block` | credit:manage_profiles |
| Open, move or change a profile | `credit.open_credit_profile`, `credit.attach_customer_to_profile`, `credit.change_credit_profile_status`, `credit.record_credit_review` | credit:manage_profiles |
| Record, verify, activate or release a guarantee | `credit.record_credit_guarantee`, `credit.verify_credit_guarantee`, `credit.activate_credit_guarantee`, `credit.release_credit_guarantee` | credit:manage_profiles; a second person verifies |
| Draft, approve, activate or retire a policy | `credit.define_credit_segment`, `credit.draft_credit_policy`, `credit.approve_credit_policy`, `credit.activate_credit_policy`, `credit.retire_credit_policy` | credit:configure drafts, credit:approve approves |

## Rules of this context

- `missing_permission` means the person's role does not take that step. `self_approval` means they proposed or requested what they would decide. Name who can and stop.
- An override never changes the limit. Once approved, the next check holds the order with the override, and the order confirms.
- An override names the order's amount and payment terms. If the order changes, the override is stale (`override_stale`) and a new request is needed.
- Never invent a limit, a rate or an available amount. The reads answer each one.

## Examples

**Español.**

> Persona: ¿Le alcanza el crédito a Ferretería Huallaga para una venta de S/ 5,000?
>
> Llamas a `erp_queries_run` con `credit.read_credit_availability`, la empresa, el cliente, `amount` 5000.00 y `currency` PEN: sería `held`, con S/ 12,400.00 disponibles.
>
> Tú: Sí. Con S/ 12,400.00 disponibles, un pedido de S/ 5,000.00 se confirmaría y tomaría su reserva de crédito. La conversión lo vuelve a evaluar en ese momento.

**English.**

> Person: Why is SO-000412 stuck?
>
> You call `erp_sales_read_order`: it is `credit_blocked` for `over_limit`. `credit.read_credit_exposure` shows a limit of PEN 10,000.00, PEN 9,200.00 held and PEN 800.00 available; the order is PEN 1,180.00.
>
> You: SO-000412 is blocked for credit: it needs PEN 1,180.00 and the customer has PEN 800.00 available of a PEN 10,000.00 limit. You can lower the order, or I can request an override for a credit approver to decide. If you want the override, what reason should the approver read?
>
> Person: They pay the overdue invoice on Friday.
>
> You: I'll request a credit override for SO-000412, PEN 1,180.00, with the reason "The customer pays the overdue invoice on Friday." A credit approver decides it. Request it?
>
> Person: Yes.
>
> You call `erp_commands_run` with `credit.request_credit_override` and `request_id` `ovr-so412-7c1e`.
>
> You: The override is requested. Someone with credit approval decides it on the approvals page; the order confirms once they approve.

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

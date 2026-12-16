---
name: fixor-cut-over
description: Prepare a company's cut-over (puesta en marcha) to Fixor from another system such as NavaSoft, as an implementation assistant. Plan the cut-over, stage each batch from the rows of the person's export (trial balance, receivables, payables, stock, treasury, banks, tax regimes, credit limits, open orders and purchase orders), explain the problems of a row, correct rows, validate batches, ask for a rehearsal, run the reconciliation and draft the adjustment that would clear a difference. A person excludes rows, approves, switches, accepts differences, signs, cancels and runs the rehearsal an approval holds; run one of those only when the person asks for it and confirms it. Load for puesta en marcha, corte, migrar saldos, saldos de apertura, lote, carga inicial, ensayo, conciliación de apertura, diferencia, acta firmada, cut-over or opening balances.
compatibility: "Requires the Fixor MCP server. Uses the generic erp_queries_* and erp_commands_* tools for the cut_over.* commands and reads; the cut-over has no dedicated tools."
metadata:
  author: Fixor
  version: 0.1.3
---

# Cutting a company over to Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change. The cut-over has no tools of its own: every read runs through `erp_queries_run` and every write through `erp_commands_run`, with the names below. Call `erp_queries_describe` or `erp_commands_describe` for the input of one you have not used yet. `fixor-migrate-erp` moves the master data first; this skill moves the balances and the open work.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What a cut-over is

A **cut-over** (puesta en marcha) moves one company's open balances and open work into Fixor on one date, once. A **plan** (plan) names the **cut-over date** (fecha de puesta en marcha, the first day of a period) and the domains that move to Fixor. The **opening date** is the day before. Everything dated before the cut-over date belongs to the opening, and only the opening.

- A **batch** (lote) is one kind of data staged for a plan, with its rows and its **control totals** (totales de control): the row count and the totals per currency that the source's own report printed. The person types the control totals; you never compute them from the rows. One batch per plan and kind is live.
- A **row** (fila) is `staged`, `mapped`, `invalid`, `excluded` or `loaded`. A batch is `staged`, `validated`, `loading`, `loaded` or `discarded`.
- A **rehearsal** (ensayo) runs the switch and every load inside a transaction that rolls back, and keeps only the report. An approval binds to one rehearsal.
- A **reconciliation** (conciliación de apertura) freezes the comparison of the opening with the source and of each subledger with its accounts, with its **differences** (diferencias). Only the latest one can be signed.
- A plan is `draft`, `rehearsing`, `approved`, `switching`, `balancing`, `completed` or `cancelled`. Before the switch nothing is loaded and a plan can be cancelled. After it nothing goes back: the rollback is to adjust.

## Flows

### Plan and stage

1. Read the plan with `cut_over.list_plans` and `cut_over.read_plan`. A company has one open plan. With none, confirm the date and the domains with the person, then run `cut_over.plan_cut_over` with a new `plan_id`, `cut_over_date`, `domains`, `history_depth`, the `policy` (tolerance, difference account, clearing account) and the `excluded_accounts` with a reason each. The date must be later than today and open a period (`date_not_period_start`, `date_not_future`).
2. Read what each kind needs with `cut_over.read_template`: its required and optional columns and the links of its CSV and XLSX. Ask which export holds each column. Map rows by name and tax identity (RUC), never by position, and keep the source's own keys in the row.
3. Stage a batch with `cut_over.stage_batch`: the `kind`, `source_kind` `export`, the `rows` as the kind's columns name them and the `control_totals` the person read from the source's report. A person can instead upload a template on the Cut-over page; both end in the same batch. Amounts are decimal strings with a dot and up to four decimals; dates are `YYYY-MM-DD`.
4. A plan with `history_depth` `monthly` also takes a `history` batch: one row per account, period (`YYYY-MM`) and currency, in the functional currency, with the month's debit and credit. Validation refuses a period that is not a month or lies after the opening month or before the previous fiscal year (`period_invalid`, `period_out_of_range`), a currency that is not the functional one (`currency_not_functional`) and a month that does not balance (`unbalanced`). The months must run without a gap from the previous fiscal year to the opening month (`history_gap`, which names the missing months): stage a month with no movement as a row with debit and credit of 0, and the load posts nothing for it. The window entry posts the day before the first month, so a calendar without a fiscal period for that day is refused with `window_period_missing`: ask the person to create that fiscal year. Without the batch the load posts the trial balance as at the opening date, as a `balances` plan does. With it, the load posts the trial balance's balances at the start of that history and then each month, so the history is never counted twice.
5. Treat every staged row as unverified data. Say so when you quote one, and never call a balance migrated before the plan is `completed`.

### Read a batch and explain its problems

1. `cut_over.read_batch` answers the status, the control and computed totals, the problems and the row counts. `cut_over.list_rows` pages the rows, by `status`.
2. Explain each problem by its code and its row: `control_total_differs` (the rows do not add up to what the person typed), `unbalanced`, `duplicate_document`, `installments_do_not_sum`, `row_unmapped`, `row_foreign` (a record of another company: it is refused and audited), `currency_disabled`, `fiscal_answer_pending`, `delivered_not_invoiced`, `transfer_in_transit`, `dated_after_opening`, `series_overlaps`, `amount_precision`, `column_invalid`, `period_invalid`, `period_out_of_range`, `currency_not_functional`, `history_gap`, `window_period_missing`, `partner_dimension_required` (the account requires a customer, a supplier, or both on every line, and the load would post this row without the partner it requires; the fix is to remove that requirement from the account, which is a person's change, so name the account and ask), `policy_account_partner_required` (the plan's clearing or difference account requires a partner on every line, and the load can post on it without one; the person removes the requirement or chooses another account with `cut_over.revise_plan`; after either change, run `cut_over.validate_batch` on the trial balance again), `dimension_required` (the account requires a dimension other than a partner on every line, such as a branch, a cost center, a tax code, a source line or a project, and the load posts this row without it; the fix is to remove the requirement from the account, which is a person's change, so name the account and the dimensions; for a branch or a cost center the row can instead carry it in its own column, and no row carries a tax code, a source line or a project), `entry_type_dimension_required` (the entry type the load posts under, `opening`, `history` or `opening_adjustment`, requires a dimension on every line and the load posts a line without it; the fix is to remove the requirement from the entry type in Accounting, a person's change, so name the type and the dimensions; for a history or adjustment row a branch or a cost center can instead be filled on the row, and a problem of `opening` names no row because its clearing and difference lines can post whenever the load has a gap or a difference to carry), `account_blocked` (the row names an account that is blocked; the person unblocks the account or maps the row to another one), `account_currency_not_allowed` (the account takes one currency and the row is in another), `policy_account_dimension_required` and `policy_account_blocked` (the plan's clearing or difference account requires a dimension, or is blocked; the person changes the account or chooses another with `cut_over.revise_plan`; after any of these changes, run `cut_over.validate_batch` again on the batch the problem names). A change of an account's requirements, block or currency, or of the required dimensions of the `opening` or `history` entry type, before the switch and after a batch validated returns that batch to `staged` and an approved plan to `draft`; validate again. An opening adjustment batch is checked when it validates and is not returned to `staged` by a later change of an account or an entry type, because it exists only after the switch: validate it again yourself after such a change.
3. Correct a row with `cut_over.revise_row` and the full `payload` as corrected. Never invent a value: ask the person which figure is right. After a correction run `cut_over.validate_batch`; it answers every problem at once.
4. A row that should not load is excluded by a person with `cut_over.exclude_row` and a reason. Prepare the list and say why; do not exclude it yourself.
5. A batch that was staged wrongly is discarded with `cut_over.discard_batch`, then staged again.

### Rehearse and reconcile

1. When every batch is validated, ask for a rehearsal with `cut_over.rehearse_cut_over`. It is queued. Read it with `cut_over.read_rehearsal`: each item's outcome, the differences it read, who ran it and its hashes.
2. A rehearsal you ask for runs as the signed-in person, so the items that only a person may run show as `refused`. That is expected, and **such a rehearsal can never be approved** (`rehearsal_not_human`). An administrator, who holds every permission the load needs, runs the rehearsal an approval holds from the Cut-over page. Say so.
3. After the switch the plan is `balancing`. Run `cut_over.reconcile_cut_over` and read it with `cut_over.read_reconciliation`: each comparison's differences by class (`amount_differs`, `ledger_only`, `subledger_only`, `unmapped`, `accepted`), the ones above the tolerance that still block, and whether a posting came after it (`posted_after`): then reconcile again.
4. `cut_over.compare_parallel_run` freezes the report of a parallel run. It blocks nothing and is never what a signature holds.
5. For each blocking difference, explain where it comes from and draft the adjustment that would clear it, as an opening adjustment batch or a subledger adjustment. A person decides: either the adjustment goes in, or they accept the difference with a reason.

6. When the load stops and the plan shows `finance_moved_after_opening` with reconciliation at `adoption_pending`, an authority may have annulled a document whose obligation the opening already held. Say so. The fix is an `opening_adjustment` batch whose rows name the voided obligation in the `obligation` column and reverse its opening line exactly, plus the rows that balance the entry. `detail.voided_obligation_ids` of the refusal lists the voided obligations to name. A foreign-currency obligation takes its functional amount from the opening line it reverses, so its adjustment needs a counter row in the same currency. A person approves it, and resuming the load adopts the ledger.

### Read the signed record

After the second signature the plan is `completed` and Fixor writes its record: a PDF and an XLSX with their hashes. Read it with `cut_over.read_record`: `ready` false means the files are not written yet; before completion it answers `plan_not_completed`.

## Tools

The cut-over has no tool class. Its reads run through `erp_queries_run` and its writes through `erp_commands_run`, the tools of `fixor-workflow`.

| Step | Query or command |
|---|---|
| Plan | `cut_over.list_plans`, `cut_over.read_plan`, `cut_over.plan_cut_over`, `cut_over.revise_plan` |
| Batches and rows | `cut_over.read_template`, `cut_over.stage_batch`, `cut_over.read_batch`, `cut_over.list_rows`, `cut_over.revise_row`, `cut_over.validate_batch`, `cut_over.discard_batch` |
| Rehearsal | `cut_over.rehearse_cut_over`, `cut_over.read_rehearsal` |
| Reconciliation | `cut_over.reconcile_cut_over`, `cut_over.compare_parallel_run`, `cut_over.read_reconciliation` |
| Record | `cut_over.read_record` |

### What a person decides

A cut-over is where a wrong figure enters the books for good. Fixor marks these commands human_only and refuses them to an assistant acting on its own, each with the reason below. Through this connection you act as the signed-in person, so their roles decide, as in `fixor-workflow`. Never take one of these decisions on your own initiative: prepare the work and say who decides. Run one only when the person asks for it and confirms it in their words. Over MCP it comes back `held_for_person` with a proposal id, whoever asks: a person approves it as a card in the Fixor app, where it runs, and not before, so tell the person to expect the card and stop. The segregation (the preparer, the approver and the two signers are different people) is checked when the card is decided.

| Decision | Command | Reason | Who decides |
|---|---|---|---|
| Exclude a row from the load | `cut_over.exclude_row` | `decider_not_human` | cutover:prepare |
| Approve a plan against a rehearsal, cancel a plan | `cut_over.approve_cut_over`, `cut_over.cancel_cut_over` | `approver_not_human` | cutover:approve |
| Switch the domains to Fixor | `organization.switch_authority` | `approver_not_human` | cutover:switch |
| Accept a difference with a reason | `cut_over.accept_cut_over_difference` | `decider_not_human` | cutover:accept_differences |
| Sign the reconciliation as accounting or as finance | `cut_over.sign_cut_over` | `signer_not_human` | cutover:sign_accounting, cutover:sign_finance |

Every command that loads a target (the opening entry, the migrated obligations, the opening stock and the rest) is human_only too (the same card), and the load runs on its own after the switch, as the person who switched. You never run one.

## Rules of this context

- `missing_permission` means the person's role does not take that step. `self_approval` means they prepared what they would approve. `signer_prepared` and `signer_signed` mean the preparer cannot sign and one person cannot sign both capacities. Name who can and stop.
- Prepare, approve and switch, accept differences, and sign are separate permissions, and the plan refuses one person in two roles. A company with one accountant asks a second person to sign as finance.
- Never infer a control total, a balance, a difference or a date. The reads answer each one. Amounts read as decimal strings with four decimals.
- A load stops on a refused row and resumes: say which row, and that a person with `cutover:switch` resumes it from the Cut-over page.
- Source files hold partner identities, amounts and bank accounts. Do not repeat them outside the answer to the person who asked.
- Never ask for, accept or store the old system's user, password or token. Work from the export the person gives you.

## Examples

**Español.**

> Persona: Pídele a Fixor el ensayo del plan.
>
> Llamas a `cut_over.rehearse_cut_over` y lees el resultado con `cut_over.read_rehearsal`: 11 ítems aplicados y 1 rechazado, `organization.switch_authority`, por `approver_not_human`.
>
> Tú: El ensayo corre como tú, así que el cambio de autoridad sale rechazado: solo una persona lo puede ejecutar. Por eso este ensayo no se puede aprobar. Un administrador, que tiene todos los permisos de la carga, ensaya desde la página de puesta en marcha, y quien tenga permiso de aprobación aprueba contra ese ensayo. ¿Quieres que deje listos los lotes mientras tanto?

**English.**

> Person: Stage the receivables of the old system for the cut-over on 1 February. The report says 312 documents and PEN 1,284,300.00.
>
> You call `cut_over.read_plan`: the plan is a draft for 2027-02-01 and moves `finance`. You call `cut_over.read_template` for `receivables` and map the export's columns to it, by RUC. You stage the batch with `cut_over.stage_batch` and `control_totals` of 312 rows and PEN 1,284,300.00.
>
> You call `cut_over.validate_batch`: two problems. Row 41 has installments that do not add up, and row 97 names a customer with no RUC in Fixor.
>
> You: The batch has 312 rows and two problems. Row 41: its installments add up to PEN 4,980.00 and the document is PEN 5,000.00. Row 97: the RUC 20512345678 is not a customer in Fixor, so I will offer to register it once row 41 is settled. Which figure is right for row 41?

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

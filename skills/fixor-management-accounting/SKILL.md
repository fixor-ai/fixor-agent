---
name: fixor-management-accounting
description: Follow a company's management accounting in Fixor as a controller's assistant. Read movements, cost and profit center results, exceptions, reassignments and the ledger reconciliation; recheck exceptions and ask for a reassignment; record driver values, simulate cycles and prepare allocation runs; read margin by invoice line, customer, product, seller, branch or profit center; draft and submit budgets, read budget against actual, commitments and the management close. A person resolves exceptions, decides reassignments, verifies driver values, approves cycles and budgets, posts, reverses and replaces runs, closes, revalidates and reopens periods and repairs balances. Load for control de gestión, centros de costo, centros de beneficio, excepciones de imputación, reasignaciones, conciliación con el libro mayor, inductores, ciclos de asignación, margen por línea de factura, margen por cliente o vendedor, presupuesto, presupuesto contra real, compromisos, cierre de gestión or reapertura de periodo.
compatibility: "Requires the Fixor MCP server. Uses the generic erp_queries_* and erp_commands_* tools for the controlling.* commands and reads; management accounting has no dedicated tools."
metadata:
  author: Fixor
  version: 0.4.4
---

# Management accounting with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change. Management accounting has no tools of its own: every read runs through `erp_queries_run` and every write through `erp_commands_run`, with the names below. Call `erp_queries_describe` or `erp_commands_describe` for the input of one you have not used yet.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What it holds

Fixor keeps a company's management accounting only when its `accounting` domain is `fixor` and a person other than the drafter activated its settings. Elsewhere every read answers `authority_external` or `authority_connector`, and no retry changes that.

- A **movement** (movimiento) is one amount on an account, a cost center, a profit center and a project. Each ledger line in scope becomes one **primary** movement, by the cost element map in force on its posting date. A movement never changes: a **complement** comes from resolving an exception, **reassignment** movements come in pairs, and a **reversal** mirrors a reversed entry's movement on the original objects.
- A line is **out of scope** (fuera de alcance) when its account is excluded or a balance sheet account, or when it is a derived line. The reconciliation counts those apart.
- An **imputation exception** (excepción de imputación) is a line that waits: `cost_center_missing`, `account_without_policy` or `project_not_valid`. One is open per journal line.
- A **reassignment** (reasignación) moves part or all of a primary movement to another cost center or project, decided by a person other than the requester.
- A **driver** (inductor) is what a cycle shares costs by: people, square meters, shipments. Its values are recorded per period, cost center and scenario, born unverified, and only verified `actual` values feed a run.
- An **allocation cycle** (ciclo de asignación) has versions with ordered **segments**: senders, the accounts they send and the share of their balance, receivers, and a basis (`fixed_shares`, `driver` or `posted_amounts`). A person other than the drafter approves a version, and an approved version never changes: a new version is drafted from it. Cost centers are exact by default: list a sender in `senders_with_children` so its active child cost centers send too, or set `include_children` on a receiver (not with `fixed_shares`) to spread over it and its active children. Children are read from the tree on the period's last day, and a closed child is left out.
- An **allocation run** (ejecución de asignación) is a cycle's lines for a period. It is `prepared` with a source hash, then a person posts it: its lines become movements of layer `allocation` that sum to zero, and no entry or posting request reaches the ledger. A person may reverse it with a reason or replace it.

- A **margin fact** (hecho de margen) is one invoice, credit note or debit note line with its net amount without tax, its frozen dimensions (customer, seller, branch, product, category, profit center) and the cost its order line's goods issues gave it. It is `provisional` while any quantity has no definitive cost, `confirmed` once every unit has one, `reconciled` once the ledger holds the revenue and every cost, and `final` once its period closes. A final fact keeps its figures: a later difference is a **margin adjustment** (`restated`), and the share of a landed cost or price difference that names no issue is a `late_cost` adjustment on the product and the branch.

- A **budget** (presupuesto) is a version per fiscal year and scenario with lines per accounting period, cost center and account or category in the functional currency. A line in another currency converts at the version's plan rate, kept on the line. It is `draft`, `in_review`, `approved` or `superseded`: a person other than the one who sent it approves it, an approved version never changes, and approving a version supersedes the scenario's earlier one. A revision drafts the next version.
- A **commitment** (compromiso) is what a purchase order that names a cost center commits for each line in the settings' scope, in the functional currency. Fixor follows the order's events by itself: an invoice consumes it, and cancelling or closing the order releases the rest. Plan, actual and commitment are three columns, never summed; availability is plan less actual less open commitments, and the percents are `null` when the plan is zero.
- The **management close** (cierre de gestión) closes a period after checking the accounting period, the open exceptions, the reconciliation, the required cycles' posted runs and the prepared runs. It keeps a close record with the ledger's watermark and the runs' hashes. A late ledger posting marks a closed period `outdated_since`; a person revalidates it, or asks for a reopening that another person decides.

Each read answers the `actions` the backend offers now, such as `resolve` or `decide`. Offer only those.

## Flows

### Read the figures

1. Find the management period with `controlling.list_management_periods`.
2. Read `controlling.list_cost_center_results` with the `period_id`: each cost center in tree order with its own total by account, what the cost centers below hold, and the sum.
3. Read `controlling.read_profit_center_result`: other income, cost and result before allocation. Sales revenue and cost of sales are shown apart as covered by margin facts, and movements with no profit center are their own `unassigned` row.
4. List the movements behind a figure with `controlling.list_movements`, by `period_id`, `cost_center_id`, `account` or `kind`.

### Read margin

Margin follows `billing`, not `accounting`: a company that bills in Fixor and keeps its books elsewhere has margin facts, and they stop at `confirmed`. A company that bills outside Fixor answers `authority_external` or `authority_connector`. Margin needs `controlling:view_margin` and `sales:view_costs`; a person without both gets `missing_permission`.

1. Read `controlling.read_margin` with the `company_id`, `by` (one or two of `customer`, `product`, `category`, `seller`, `branch`, `profit_center`, separated by commas) and optionally `from` and `to` posting dates. Each row has net sales without tax, cost, margin and percent. The percent is definitive only when `percent_definitive` is true: a provisional fact or uncosted quantity behind it means the figure may still change. A `null` key is the unattributed row, where a late cost belongs to no customer and no seller.
2. A seller is read as the seller it was merged into. A fact keeps the seller it was written with.
3. Over several companies pass `company_ids`: each company has its own column, and a `total` exists only when every company shares one currency, labelled `management_sum`.
4. Read `controlling.list_margin_facts` with the same filters to see the facts behind a figure. Each links to its invoice line and to the goods issues behind its cost, and carries its `basis`: `invoice_line`. A company whose ledger Fixor does not keep says `not_reconciled_to_a_ledger`.
5. The margin half of `controlling.reconcile_ledger` compares the facts' revenue with the ledger's sales revenue and bridges the cost of sales through the issues not invoiced and the issues whose posting failed or is pending.
6. A person repairs margin facts with `controlling.rebuild_margin_facts` over a range of posting dates; it writes no second row for a line.

### Work the exceptions

1. List them with `controlling.list_imputation_exceptions`: open first, by code and age.
2. For `account_without_policy`, a person approves a cost element map version that covers the account. Then run `controlling.recheck_imputation_exceptions` (it also runs by itself on approval): covered lines get their movement. Fixor refuses an approval of a version that starts on or before an imputed movement on an account it classes differently, or that brings in scope an account the version before excluded. It answers `map_backdated`, lists those accounts in `details.accounts` and names `controlling.reimpute_movements` in `details.reimpute_command`, because a movement never changes. Draft the version to start after those movements, or to class those accounts as before. To apply it to them, prepare the draft and ask a person to run `controlling.reimpute_movements` with a reason. It approves the draft, reverses each movement the version classes differently and records it again under the new category, imputes the lines it brings in scope, and supersedes the open exceptions of an account it excludes. A person other than the author runs it: over MCP it comes back `held_for_person` with a proposal id, and the person approves it as a card in the Fixor app, where it runs. It refuses with `management_period_closed` (a closed period is never rewritten), `reimpute_run_posted`, `reassignment_pending`, `reimpute_unclassed` (an account with imputed movements or uncovered lines that the version has no row for) or `reimpute_not_needed`; say which and who decides. A `version_conflict` on the approval or on `controlling.reimpute_movements` means an entry was imputed while the command waited for its locks. Nothing was written. Read the draft again and run the command again.
3. For `cost_center_missing`, ask the person which cost center the line belongs to. Run `controlling.resolve_imputation_exception`, with a note, only when they ask for that decision and confirm it in their words: it comes back `held_for_person` with a proposal id, and the person approves it as a card in the Fixor app, where it runs. When Fixor answers `missing_permission` or `self_approval`, someone else decides: say who, and stop.

### Reassign

1. Read the movement with `controlling.list_movements`. It must be primary or complementary.
2. Confirm, then request with `controlling.request_reassignment`: the `movement_id`, the `amount` (up to what is not reassigned yet), the `target_cost_center_id` or `target_project_id` and a `reason`.
3. List with `controlling.list_reassignments`. Another person than the requester decides with `controlling.decide_reassignment`: run it when the person asks for that decision and confirms it: it comes back `held_for_person`, and the person decides it as a card in the Fixor app. When Fixor answers `missing_permission` or `self_approval`, say who must decide and stop.

### Reconcile with the ledger

1. Read `controlling.reconcile_ledger` for a period: per account, the ledger total, the movements, the open exceptions, what is out of scope and the difference, with the entries behind any difference.
2. A difference with entries listed means Controlling has not imputed them yet or a balance is wrong. A person repairs balances with `controlling.rebuild_controlling_balances`.
3. Accounting's close reads the same figures as the check `management_reconciled`: a warning by default, blocking or off by the close policy.

### Run the monthly allocation

1. Record the driver values the cycles use with `controlling.record_driver_values`: the `driver_id`, the `period_id` and one value per cost center, a decimal that is not negative. An agent may count shipments or lines through other queries and record them. A restricted or closed management period refuses values (`management_period_closed`). List the drivers and their values with `controlling.list_drivers`.
2. A person verifies them with `controlling.verify_driver_values`, which comes back `held_for_person` over MCP: tell the person to expect the card, and do not read the values as verified before they approve it.
3. Read the cycles with `controlling.list_allocation_cycles`. To see the lines and the rounding residues before anything is stored, run `controlling.simulate_allocation` with the `cycle`, the `period_id` and optionally a `version_id`: it writes nothing.
4. Prepare the run with `controlling.prepare_allocation_run`: the `cycle_id` and the `period_id`. Fixor answers `cycle_not_in_force` when no approved version applies, `driver_values_missing` naming the receivers without a verified value, `allocation_base_empty` when there is nothing to send and `allocation_run_posted` when a posted run already holds the period. Preparing again discards the earlier prepared run; `controlling.discard_allocation_run` discards one without replacing it.
5. Show the person the lines of the run from `controlling.list_allocation_runs`. A person posts it with `controlling.post_allocation_run`. When the figures changed since the run was prepared Fixor answers `allocation_base_changed`: prepare it again and show the new lines. Over MCP posting comes back `held_for_person`: the run posts when the person approves the card in the Fixor app, not before.
6. A run whose inputs changed since it was posted reads `stale: true` in `controlling.list_allocation_runs`. A person reverses it with `controlling.reverse_allocation_run` and a reason, or replaces it with `controlling.replace_allocation_run`, which lists the later runs it made stale.
7. A person approves cycles. An agent may draft a version with `controlling.draft_allocation_cycle`; `allocation_loop` means a cost center that sent cannot receive in a later segment or cycle (a run refuses it too when a move in the cost center tree creates the loop after approval), and `shares_not_whole` means fixed shares do not total the whole.

## What a person decides

Fixor marks these commands human_only. Over MCP they come back `held_for_person` with a proposal id, whoever asks: a person approves each one as a card in the Fixor app, where it runs, and not before, so the person's request through this connection starts a card and does not decide. Run one only when the person asks for that decision and confirms it in their words, and only where their role allows it; never decide on your own. `missing_permission` or `self_approval` means someone else decides: name who, and stop. The margin facts' repair is held under `billing`, the rest under `accounting`.

| Decision | Command |
|---|---|
| Activate management accounting | `controlling.activate_controlling` |
| Approve or retire a cost element map version | `controlling.approve_cost_element_map`, `controlling.retire_cost_element_map` |
| Resolve an exception | `controlling.resolve_imputation_exception` |
| Approve or reject a reassignment | `controlling.decide_reassignment` |
| Repair the balances of a period | `controlling.rebuild_controlling_balances` |
| Repair the margin facts of a range of days | `controlling.rebuild_margin_facts` |
| Verify a driver's values | `controlling.verify_driver_values` |
| Approve or retire a cycle version | `controlling.approve_allocation_cycle`, `controlling.retire_allocation_cycle` |
| Post, reverse or replace an allocation run | `controlling.post_allocation_run`, `controlling.reverse_allocation_run`, `controlling.replace_allocation_run` |
| Approve or return a budget version | `controlling.approve_budget`, `controlling.return_budget` |
| Close or revalidate a management period, or decide to reopen it | `controlling.close_management_period`, `controlling.revalidate_management_close`, `controlling.decide_management_reopening` |

### Prepare the budget and the month end

1. List the versions with `controlling.list_budgets`, and read one with its lines with `controlling.read_budget`. Read the budget in force against the actuals with `controlling.budget_against_actual`: each row has plan, actual and commitment, availability, `actual_percent` and `variance_percent`; a `null` percent means the plan is zero, and the person reads it as not applicable.
2. Draft a version with `controlling.draft_budget`: the `fiscal_year_id`, the `scenario`, the `plan_rates` for each currency but the functional one, and the `lines`. Fixor checks every line at once: `budget_lines_invalid` names each bad row, `plan_rate_missing` a currency with no rate, `object_not_valid` an object that is not valid in the period. Replace the lines of a draft with `controlling.import_budget_lines`; an approved version answers `budget_not_draft`, and `controlling.revise_budget` drafts the next version from it. Send a draft with `controlling.submit_budget`.
3. A person approves or returns it with `controlling.approve_budget` or `controlling.return_budget`; both come back `held_for_person` over MCP, and the person decides on the card in the Fixor app. When Fixor answers `self_approval`, say who must decide and stop.
4. Read the commitments with `controlling.list_commitments`: committed and open amount per order line, with each change that explains the balance.
5. Read the period with `controlling.read_dashboard`: its state, the close revision, the open exceptions, the stale and prepared runs and the result of each profit center before and after allocation. Say what stands between the period and its close: `exceptions_open`, `reconciliation_differences`, `allocation_runs_missing` and `allocation_runs_prepared` are what a close answers.
6. A person closes with `controlling.close_management_period` and revalidates a period a late posting marked outdated with `controlling.revalidate_management_close`. Ask to reopen a closed period with `controlling.request_management_reopening` and a reason; another person decides it with `controlling.decide_management_reopening`. Close, revalidate or decide only when the person asks for that decision and confirms it in their words, never on your own. Each comes back `held_for_person` over MCP with a proposal id, and a person approves it as a card in the Fixor app, where it runs. When Fixor answers `missing_permission` or `self_approval`, someone else decides: say who, and stop.
7. Past figures from a previous system are loaded with `controlling.import_historical_figures` and read with `controlling.list_historical_figures`: they appear only in labelled comparisons, never in a result.

Whatever the language of Fixor's records, answer in the language of the person's latest message.

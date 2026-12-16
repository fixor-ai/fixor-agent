# Treasury

Part of `fixor-finance`. Follow the rules in `fixor-workflow` for every write, and "What a person decides" and "Assistance" in `SKILL.md` for the steps a person takes. Every read runs through `erp_queries_run` and every write through `erp_commands_run`. These flows cover a company's bank and cash accounts and the money that moves on them (tesorería).

## What treasury holds

A company's **bank accounts** (cuentas bancarias) and the **money movements** (movimientos de dinero) on them are Fixor's when `finance` is `fixor`. Every read masks account numbers. An agent reads, records claims and drafts the policy; it never proposes, changes or approves a bank or beneficiary account (`bank_details`), and never confirms, rejects, identifies or reverses a movement (`evidence_not_human`).

- A **money movement** is a claim, `pending_verification`, until a person confirms it with the evidence its medium accepts: the bank's record with its operation number or a statement line for a transfer, a deposit or a cheque, the acquirer's settlement for a card, a signed voucher for cash. A payer's voucher confirms nothing. Only a confirmed movement counts.
- A receipt nobody can name is `unidentified`. Money of a known party is `on_account`, or an `advance` paid before its document. A person names the customer of an unidentified receipt; no match by name, amount or reference does.
- An account has four balances, each with its source and time: the ledger's, the bank-reported one, the estimated available and, for cash, the physical count. The estimate is an estimate: say so.

### Read the treasury

1. List the accounts with `finance.list_bank_accounts` and the `company_id`, and read one with `finance.read_bank_account` (input `company_id` and `account`).
2. Read its balances with `finance.read_account_balances`. A bank-reported balance marked `stale` is older than the policy allows: tell the person before relying on it.
3. List movements with `finance.list_movements`, by `account_id`, `status` or `classification`, and read one with `finance.read_movement`.
4. Read the policy in force and its draft with `finance.read_treasury_policy`.

### Record money that moved

1. Read the account to know its currency and that it is `active`.
2. Confirm with the person, then record the claim with `finance.record_movement`: the account, `kind` (`receipt`, `disbursement`, `charge`, `interest`), `direction`, `medium`, `amount`, `operation_date`, `value_date`, the `classification` with its party, and the bank's `external_reference`.
3. The same reference twice replays the first movement; with other content it is `movement_reference_taken`. Tell the person a treasurer must confirm the claim with the bank's evidence.

### Read what a party owes and has on account

A party's **statement** (estado de cuenta) puts what it owes beside its **unapplied money** (dinero sin aplicar): receipts and payments not yet applied to installments. An **offset** (compensación) settles a refund against the money it returns, and a receipt in another currency realizes an **exchange difference** (diferencia de cambio) when it is applied.

1. Read the statement with `finance.read_counterparty_statement`: `company_id`, `party_kind` (`customer` or `supplier`), `party_id` and, for a past date, `as_of`. It lists the documents, the applications with their source, the money still unapplied and, per currency, what is owed, what is on account and the net.
2. List a party's unapplied money with `finance.list_unapplied_movements`. To give the person a file, run `exports.request` with the list `finance.read_counterparty_statement` and the same input.
3. Applying money to installments, offsetting a refund and reversing are a person's: `finance.apply_to_obligation` and `finance.offset_movement` are `human_only`. A receipt in another currency needs, on each line, the installment's amount and what the receipt gives in its own currency; their ratio is the settlement rate, and the difference with the receipt's rate is realized as an exchange difference.

### Prepare a payment run

A **payment run** (lote de pago) pays suppliers from one bank account, in one currency and medium. Each instruction pays one verified beneficiary account; each line reserves what it pays on an installment, so two runs never take the same money. A run moves no money until a person releases it.

1. Simulate with `finance.simulate_payment_run` (`company_id`, optionally `partner_id`, `due_on_or_before` and `source_account_id`): each installment's `free` amount and the `reasons` an ineligible one is left out (`on_hold`, `pending_ledger`, `fully_reserved`). With a source account it says whether the account's estimate covers the total: say it is an estimate.
2. Read the supplier's verified accounts with `finance.list_beneficiary_accounts`. Name one explicitly in each instruction, even when the supplier has two.
3. Confirm with the person, then propose with `finance.propose_payment_run`: `source_account_id`, `medium`, `target_date` and `instructions`, each with `beneficiary_account_id` and `lines` of `installment_id` and `amount`. A line above what is free is `exceeds_available`, naming the instructions that hold the rest; a held payable is `payable_on_hold`.
4. Submit it with `finance.submit_run`. The approval level comes from the policy and the run's total, and rises for a run an agent prepared. Approving, rejecting and revoking are a person's (`human_only`), and only Fixor's pages release a run.
5. Read a run with `finance.read_payment_run`. A change of its instructions, of a beneficiary's or the source account's details, an expiry or a revocation returns it to `draft` with no approval. Cancel one with `finance.cancel_run` and a reason.

### Follow a released run to its outcome

A released run's file leaves Fixor with a person; from then on only the bank's evidence moves a payment. An agent reads and reports. Downloading the file, recording its delivery and every outcome are a person's (`human_only` or app only).

1. Read the run with `finance.read_payment_run`. Each instruction is `sent` once released, `unknown` when nobody knows whether the bank has it, `bank_confirmed` once paid, `rejected` when the bank refused it, or `returned` when the money came back. A portal's acknowledgment (`bank_file.delivered_at`) is no payment.
2. A payment `sent` longer than the policy's confirmation window becomes `unknown` on its own, and a task `finance.resolve_unknown_payment` waits in the treasury queue. Its money stays reserved: cancelling it or proposing the same installment again is refused (`instruction_outcome_unknown`, `exceeds_available`). Tell the person a finance manager who did not release the run must resolve it with the bank's record.
3. A confirmation applies the payment to its installments on its own, once. A rejected payment frees its installments; a new attempt names it in `retries_instruction_id`, once (`already_retried`).
4. A confirmation recorded against the wrong instruction is corrected by two people, never by a return. A treasurer asks with `finance.request_confirmation_correction`: the bank's record and a `reason`. A finance manager who did not ask applies it with `finance.correct_instruction_confirmation` (`corrector_is_requester` otherwise). Its movement and application are reversed, the instruction is `sent` again with its reservation, and the bank's operation number is free for the instruction it paid. Both are a person's (`human_only`); tell the person who asks and who applies.

### Move money between the company's own accounts

An **own transfer** (transferencia entre cuentas propias) moves money from one of the company's bank or cash accounts to another. It is drafted, approved by another person, then sent by a third; each leg is a movement confirmed by the bank's record, or by a signed voucher for cash. Money that left and has not arrived is `in_transit`, and stays in neither account's available estimate.

1. List transfers with `finance.list_own_transfers` (`company_id`, optionally `status` and `account_id`) and read one with `finance.read_own_transfer`.
2. Confirm with the person, then draft with `finance.draft_own_transfer`: `own_transfer_id`, `origin_account_id`, `destination_account_id`, `amount_out` and, between currencies, `amount_in`. Two equal accounts are `same_account`; above the origin's daily limit in the policy is `transfer_limit_exceeded`.
3. Cancel a draft or an approved transfer with `finance.cancel_own_transfer` and a reason. Approving is a person's (`human_only`), sending happens only in Fixor's pages, and confirming a leg, recording a refusal or a return need evidence a person holds (`human_only`).
4. A sent transfer reported `unknown` holds its money until a person resolves it with the bank (`transfer_outcome_unknown`).

### Read cash and prepare petty cash claims

A **cash account** (caja) has a custodian and works in **sessions**: the custodian opens one, records movements with a voucher number, then counts the cash by denomination. A supervisor who is not the custodian approves the count and closes the session. A count that differs from the book opens a **difference** (faltante or sobrante), a case a second supervisor resolves with the signed act. Opening, counting, approving and resolving are a person's (`human_only`); an agent never opens a cash account.

1. List cash accounts with `finance.list_cash_accounts` and read one with `finance.read_cash_account`: its book balance, the last approved count with who counted it, the money in transit and the current session. Read a session and every count as recorded with `finance.read_cash_session`, and the differences with `finance.list_cash_differences`.
2. A petty cash expense is a confirmed cash movement with its voucher. Group them in a claim with `finance.draft_expense_claim`, and submit it with `finance.submit_expense_claim` once the person confirms. A voucher already in another claim is `voucher_already_claimed`. Approving or observing a claim is a supervisor's (`human_only`).
3. Propose the replenishment of approved claims with `finance.propose_replenishment`: it drafts an own transfer into the petty cash, which follows the steps above. With no approved claim it is `nothing_to_replenish`.

### Prepare the treasury policy

1. Read `finance.read_treasury_policy`; its `defaults` are the mechanism's evidence table.
2. Draft with `finance.draft_treasury_policy` and the whole `settings`. A medium left with no evidence is `policy_invalid`, evidence the table does not accept is `policy_widens_evidence`, and tiers that do not grow are `tiers_not_increasing`. A person other than the author approves it.

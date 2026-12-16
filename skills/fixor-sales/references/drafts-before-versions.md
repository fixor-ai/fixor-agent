# Drafts from before versions

Part of `fixor-sales`. Follow the rules in `fixor-workflow` for every write. A quote made before versions existed may still be a draft (borrador) with no version: these flows change and issue it.

## Change a draft from before versions

A draft with no version takes the draft tools: `erp_sales_add_draft_line`, `erp_sales_change_draft_line`, `erp_sales_remove_draft_line`, `erp_sales_set_draft_line_cost`, `erp_sales_change_draft_header` and `erp_sales_reprice_draft`, each with `expected_revision` set to the `revision` you last read. Add a line only with `erp_sales_add_draft_line`, which gives the line its id: `sales.add_draft_line` through `erp_commands_run` or `erp_batches_run` refuses a `line_id` Fixor did not give out with `line_not_found`. Issue it when it is ready ("Issue a draft from before versions"). You create a new quote only with `sales.create_quote`: `sales.open_quote` answers `create_quote_required`. Fixor's assistant still opens drafts from an RFQ or a customer's order, and such a draft takes these tools too.

A line with no cost may carry an `offered_cost` in the draft read: the product's company average from stock. Setting it with `erp_sales_set_draft_line_cost` uses the evidence `stock_cost` with the offer's `read_at` as its reference. It stays an estimate, and a manual cost needs a note.

## Issue a draft from before versions

`sales.create_quote` and `sales.revise_quote` issue each version themselves. Use `erp_sales_issue_quote` only for a draft that has no version yet.

1. Read the draft to get the quote's `version`.
2. Confirm with the person: quote number, customer, total.
3. Issue it with `erp_sales_issue_quote`. A quote is issued because its PDF is leaving Fixor.
4. When the answer is `quote_approval_required`, report the reasons Fixor gives. When a request is already pending and the person approves quotes, they may decide it: follow "Decide an approval". Otherwise offer to ask for the approval with `erp_sales_request_quote_approval`, then stop, and issue again only after the person says it was approved.

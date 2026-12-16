# Who keeps each domain's record

Part of `fixor-masters`. Follow the rules in `fixor-workflow` for every write. These reads say whether Fixor, the company's ERP or another system keeps each of a company's domains, and give the company's accounting events to its own accounting system.

## Who keeps each domain's record

Each company has seven **domains** (dominios): `inventory`, `procurement`, `sales`, `dispatch`, `billing`, `finance` and `accounting`. A domain's **authority mode** (modo de autoridad) says who keeps its record for that company: `fixor`, `connector` for the company's ERP, or `external` for a system Fixor has no connector to.

1. Read a company's modes with `erp_queries_run`, query `organization.list_company_authorities`, with the company's id as `company_id`. It returns seven rows, each with `domain`, `mode`, `stage`, `stored` and `version`. When `stored` is false the company never chose, and the mode is the default: `external` for `billing`, `finance` and `accounting`.
2. Read the modes before you start work in a domain. A command of a domain that is not `fixor` for the company answers `authority_connector` or `authority_external`, and no retry changes that.

Setting a mode (`organization.set_domain_authority`) is a person's decision. It says where the company's invoices, receivables or books are kept from now on, the people who work in that domain change systems with it, and it cannot be changed here once the domain has records. Only someone who manages the organization's companies, its owner or an admin, makes it, and only for `billing`, `finance` or `accounting`. Prepare the change for them: read the modes, name the rule the change must keep (`billing` in `fixor` needs `sales` and `inventory` in `fixor`, `finance` needs `billing`, and `accounting` needs `billing`, `finance` and `procurement`), and say who can decide. Never set a mode on your own initiative. When the person you act for manages companies and asks you to, run the command through `erp_commands_run` with the `domain`, the `mode` (`fixor` or `external`) and the `version` you read as `expected_version`, left out for a domain the company never chose.

## A company's books

A company whose `accounting` domain is `fixor` keeps its books in Fixor: its accounting configuration, journal, ledger, trial balance and posting monitor. Load `fixor-accounting` for them.

## The accounting feed

- `erp_queries_run`, query `organization.read_accounting_feed`, with the **company**'s (empresa) id as `company_id` and the `cursor` of the last event already applied, gives the company's **accounting events** (eventos contables) in order, as its own **accounting system** (sistema contable) receives them. Each **event** (evento) has its public name, such as `sales.order.confirmed.v1`, a stable `id` and the payload stored with it. The same event can come back after a retry, so apply each `id` once. It needs `organization:view_accounting_feed`.

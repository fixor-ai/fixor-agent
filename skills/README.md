# Fixor skills

Each skill teaches an assistant, such as Claude or a coding assistant, one part of operating a company with Fixor. Load `fixor-workflow` first: it holds the rules every write follows and points to the others.

| Skill | Teaches the tools named |
|---|---|
| `fixor-workflow` | `erp_notifications_*`, `erp_commands_*`, `erp_queries_*`, `get_quote`, `search_quotes`, `get_sales_overview`, `get_seller_performance`, `organization_whoami`, `organization_list_people` |
| `fixor-sales` | `erp_sales_*` |
| `fixor-procurement` | `erp_procurement_*` |
| `fixor-inventory` | `erp_inventory_*`, `erp_fulfillment_*` |
| `fixor-dispatch` | `erp_dispatch_*`, `erp_compliance_*` |
| `fixor-after-sales` | `erp_aftersales_*` |
| `fixor-tasks` | `erp_tasks_*` |
| `fixor-setup-store` | `erp_setup_status` |
| `fixor-import-catalog` | `erp_batches_*` |
| `fixor-document-templates` | `erp_documents_*` |
| `fixor-extensions` | `erp_extensions_*` |
| `fixor-masters` | `erp_catalog_*`, `erp_customers_*`, `erp_organization_*`, `erp_list_companies`, `erp_create_company`, `erp_create_warehouse` |

Some skills teach no tool of their own and order the tools of others: `fixor-start` (the start of an ordinary day), `fixor-accounting`, `fixor-finance`, `fixor-billing`, `fixor-credit`, `fixor-banking`, `fixor-fixed-assets`, `fixor-management-accounting`, `fixor-assistance`, `fixor-cut-over` and `fixor-migrate-erp`. Most of them run through `erp_queries_run` and `erp_commands_run`.

A skill may keep a flow that few conversations need in `references/<topic>.md` beside its `SKILL.md`, which says when to read it.

Fixor's main repository keeps the same map in its backend, and a test that fails when a skill and the server disagree.

---
name: fixor-migrate-erp
description: Move a distributor's master data from another ERP, such as NavaSoft, SAP Business One or Odoo, into Fixor from its exports, in order (companies, units, products, customers, suppliers, then opening stock), each as dry-run batches. Load when the person asks to migrate, move or bring their data from another system into Fixor (migrar desde NavaSoft, pasar los datos de SAP, importar desde Odoo).
compatibility: "Requires the Fixor MCP server. Uses the tools of fixor-import-catalog (erp_batches_*), erp_setup_status and erp_commands_describe. Works from export files only. Also uses the generic erp_commands_* tools."
metadata:
  author: Fixor
  version: 0.3.1
---

# Migrating from another ERP to Fixor

Follow the rules in `fixor-workflow` for every write, `fixor-setup-store` for what a store needs, and `fixor-import-catalog` for how each batch runs: one group per record, a dry run first, and refusals reported by message.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What a migration moves

A **migration** (migración) moves the **master data** (datos maestros) of another ERP into Fixor from its **exports** (exportaciones): companies, units, products, customers, suppliers and opening stock. It moves no open documents, such as quotes or orders in progress.

## Flows

### Move the masters in order

Masters depend on each other, so load them in this order. Check each step with `erp_batches_get` before the next one starts.

1. **Companies** (empresas): the person creates them in Fixor. Map each company of the old system to a `company_id` from `erp_list_companies`.
2. **Currencies** (monedas), **warehouses** (almacenes) and **numbering** (series): `organization.enable_currency`, `organization.create_warehouse`, `organization.configure_document_series`. Keep the old system's warehouse codes.
3. **Units** (unidades): map each unit of the old system to a Fixor unit before any product names one. Ask the person when a unit has no clear match.
4. **Products** (productos): `catalog.create_product`, `sales.set_product_prices`, `catalog.configure_company_product` and `catalog.add_product_identifier`, one group per product, with the old code as an identifier. Define the identifier types first, and start the products validated when the old system validated them, as `fixor-import-catalog` says. A group holds at most 100 items: for a product with more codes than fit, ask the person which to keep rather than split its group.
5. **Customers** (clientes): `customers.create_preliminary_customer`, then their **contacts** (contactos) and **delivery sites** (sitios de entrega) in the same group. Give each customer a `source_key` that names its row in the export, such as `intake:navasoft:C000123`; an agent creates no customer without one. Someone with customers:enable enables each customer (`customers.enable_customer`, batchable). Offer that batch when the person holds the permission.
6. **Suppliers** (proveedores): `procurement.register_supplier` and `procurement.record_supplier_contact`, one group per supplier. Someone with procurement:enable_suppliers enables each supplier (`procurement.change_supplier_status` with status `enabled`). Offer it when the person holds the permission.
7. **Opening stock** (stock inicial): `inventory.post_opening_balance`, one call per warehouse, with a line per product and its unit cost when the company values stock. It is the first movement of each position, so it works only for a warehouse and product with no movement yet: put every line of a product in one call, because a second call for the same product is refused (`opening_balance_not_first`). Give it a `source` of type `external_ref` and the id `{system}:{id}` of the warehouse's stock in the old system, such as `navasoft:stock-LIM`: the same source with the same lines and costs answers `replayed`, and other lines answer `source_mismatch`. Read its input with `erp_commands_describe`. A call held for a person has no dry run, so tell the person to dry-run the load through the HTTP batch (`dry_run`) first. A person decides it: `erp_commands_run` answers `held_for_person` with a proposal, and the person approves it in the Fixor app, where it runs. `erp_batches_run` refuses it, so send one call per warehouse and give each its own `request_id`. Fixor answers `opening_needs_cut_over` when the company keeps its accounting in Fixor, or while any cut-over plan of the company is open: the stock then opens in that cut-over, which `fixor-cut-over` teaches, as do the balances and open work (the trial balance, receivables, payables, stock value, bank balances, open orders), which are not this step. Do not use stock adjustments for opening stock.
8. **Document history** (historial de documentos), once the masters are in: past invoices (facturas), orders (pedidos), quotes (cotizaciones), purchase orders (órdenes de compra), credit notes (notas de crédito) and stock movements (movimientos de stock) load into a read-only archive (archivo de solo lectura), so buyers (compradores) and sellers (vendedores) see the last prices and the demand of each product. `archive.import_documents` takes up to 50 documents and 2,000 lines per item (`system` names the old system, each document an `external_id`, a `kind`, its lines with the old product code, and the party's code in the old system with its tax ID; Fixor finds the party by its id, then by that code under `system`, then by a tax ID that is not a placeholder such as `00000000001`), batchable and dry-runnable with `cutover:prepare`. Sending a document again replaces it, so a refresh never duplicates. A product or party Fixor does not know yet loads anyway: the outcome counts `unresolved_products` and `unresolved_parties`. After more masters load, run `archive.relink_references` with `next_cursor` as `after` until it answers none, and start again without `after` while it answers `more_repairs`. Archived documents post nothing and move no stock. Fixor rebuilds the company's analytics a few minutes after the last history batch. If analytics figures look stale, run `analytics.rebuild` with the `company_id` (`cutover:prepare`, batchable); it takes no other input.

### Hand a step to another skill

Each step loads another skill as `fixor-workflow` says in "When one skill loads another".

- **`fixor-import-catalog`, for a batch.** Pass the `company_id`, the master the batch loads, the old system and the mapping the person confirmed, with the old codes as identifiers and source keys. It runs its own dry run and confirmation. It hands back the outcome (`done`, or `done_in_part` with what applied and each refusal with its code), the batch's id and how many items applied. Check it with `erp_batches_get`. Fix or leave out the refused rows with the person, then start the next step.
- **`fixor-cut-over`, for balances and open work.** When step 7 answers `opening_needs_cut_over`, or the person wants to move balances, pass the `company_id`, the old system and the export files that hold the balances. It hands back the outcome, the cut-over date and the plan's state, such as `draft`. Step 7's opening stock then opens in that cut-over, not here. Go on with step 8, the document history, which does not depend on the opening.

### Read the exports

- **NavaSoft**: a customer row names the customer `IdCliente`, its name `NomCli` and its **tax ID** (RUC) `RucCli`. Product exports differ between installations: ask which columns hold the code, the description and the unit.
- **SAP Business One**: items come from `OITM` (`ItemCode`, `ItemName`, `InvntryUom`), business partners from `OCRD`, where `CardType` `C` is a customer and `S` a supplier.
- **Odoo**: products come from `product.template` with their `default_code`, partners from `res.partner`, where `customer_rank` above zero marks a customer and `supplier_rank` above zero a supplier.

These names are what the exports usually hold. Confirm each mapping with the person against their own file.

## Tools

This skill orders the work of other skills and teaches no tool of its own: `erp_batches_run` and `erp_batches_get` (`fixor-import-catalog`), `erp_setup_status` (`fixor-setup-store`), and `erp_commands_describe` (`fixor-workflow`).

## Rules of this context

- Work from export files only. Never ask for, accept or store the old system's user, password, token or database access, and never connect to it yourself.
- Connecting an ERP to Fixor (conector) needs the ERP's credentials, which never go through the chat. The person connects it in Fixor's settings. If they ask for it, say so and stop.
- When the organization keeps stock or purchases in a connected ERP, Fixor refuses those writes. Report the message and do not look for another command.
- Keep the old system's codes as identifiers, so the person can trace each record back.
- Never load opening stock before its products and warehouses are in place.
- Migrate in batches of at most 5,000 items, one master at a time.
- Stop and ask when the export's data contradicts itself, such as two customers with one tax ID.

## Examples

**Español.**

> Persona: Tengo un Excel de stock de SAP, ¿lo cargas?
>
> Llamas a `erp_list_companies` y a `erp_inventory_list_locations` para los almacenes, y compruebas que los 380 productos del Excel ya están en Fixor. Llamas a `erp_commands_describe` para `inventory.post_opening_balance`.
>
> Tú: Los 380 productos y los dos almacenes ya están en Fixor. Cargo el stock inicial en dos pasos, uno para LIM con 300 líneas y otro para AQP con 80, cada uno con el costo unitario del Excel. Una persona los aprueba en Fixor. ¿Los envío?
>
> Persona: Sí.
>
> Llamas a `erp_commands_run` con `inventory.post_opening_balance`, `source` de tipo `external_ref` con id `sap:stock-LIM`, y luego con `sap:stock-AQP`. Ambas responden `held_for_person`.
>
> Tú: Quedan dos propuestas pendientes de tu aprobación en Fixor, y hasta entonces el stock no cambia. Al aprobarlas, cada almacén recibe su stock inicial con su costo. ¿Quieres que te diga dónde aprobarlas?

**English.**

> Person: Move my customers from NavaSoft into Fixor. Here is the export.
>
> You read the file: 214 rows with `IdCliente`, `NomCli` and `RucCli`. Two rows share the RUC 20512345678.
>
> You: The export has 214 customers. Rows 41 and 97 share the RUC 20512345678, under two names. Which one stays, or are they two branches of one customer?
>
> Person: Keep row 41, the other is an old name.
>
> You build 213 groups of `customers.create_preliminary_customer` with `source_key` `intake:navasoft:<IdCliente>`, and send them with `erp_batches_run` and `dry_run: true`. `erp_batches_get` answers `completed`, nothing refused.
>
> You: The preview creates all 213 customers with no refusal. Shall I load them?
>
> Person: Yes.
>
> You send the real run with a new `request_id`. `erp_batches_get` answers `completed`.
>
> You: 213 customers are in Fixor as preliminary. They can receive quotes now. Each needs to be enabled before it can place an order. Your role enables customers: shall I enable all 213 in one batch, with a dry run first?

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

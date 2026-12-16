---
name: fixor-import-catalog
description: Load many records into Fixor at once, such as a product list from a spreadsheet, with a dry run that reports every refusal before anything is written. Maps the file's columns to commands, groups each record's commands, previews with erp_batches_run, reports refusals by message and row, then loads. Products from the previous ERP can start validated and priced in the same batch. Load when the person asks to import, upload or load products, customers, suppliers or prices from a file (importar productos, cargar el catálogo, subir un Excel).
compatibility: "Requires the Fixor MCP server. Uses erp_batches_run and erp_batches_get, with erp_commands_describe for each command's input. Also uses the generic erp_commands_* and erp_queries_* tools."
metadata:
  author: Fixor
  version: 0.3.1
---

# Importing a catalog with Fixor

Follow the rules in `fixor-workflow` for every write. A batch is one change: confirm it with the person, saying how many records it writes.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What a batch is

A **batch** (lote) is up to 5,000 commands sent in one call to `erp_batches_run`. Each **item** (elemento) names a command and its input. Only commands that `erp_commands_describe` marks `batchable` run in a batch.

A **group** (grupo) is the items of one record, next to each other in the list. A group commits together: when one of its items is refused, every item of the group is undone and marked `skipped`, and the other groups go on. Items without a group are groups of one. A group holds at most 100 items, and one larger group refuses the whole batch. When a record needs more, such as a product with about a hundred codes, stop and ask the person which to keep: never split one record's writes across groups or batches.

A **dry run** (simulación) runs every item and then undoes everything. It reports what a real run would refuse, including conflicts between **rows** (filas), such as a SKU that repeats. It writes nothing, and it is a preview, not a promise: the real run checks every item again. Only commands marked `dry_runnable` run in a dry run.

Fixor accepts 20,000 items per organization per hour, dry runs included.

## Products from a system of record

A product from a **system of record** (sistema de origen), such as the previous ERP, was already validated there. It can start **validated** (validado) in Fixor, ready to quote and to take orders. Send `catalog.create_product` with `initial: "validated"`. Fixor applies the rules of a person's validation:

- The signed-in person needs permission to validate products. Without it, every such item answers "You do not have permission to do this."
- The product needs everything an order needs. Fixor validates it as it creates it, before any other item of its group runs, so nothing can add attributes or a bill of materials first. A product whose category, or the whole organization, requires an attribute for orders cannot start validated, and neither can a kit. Start those `preliminary`, set their attributes with `catalog.set_product_attributes` in the same group, and a catalog manager validates them in Fixor.
- The product has no **duplicate candidates** (candidatos a duplicado). Send none for a validated start.

The dry run checks all three before anything is written. A product created validated shows its creation and then its validation in its history, both by the person.

A list typed by hand, or one the person wants a catalog manager to review, starts `preliminary`, the default.

## Flows

### Import a product list

1. Read the file. Find its **columns** (columnas) and show the person how you map them, such as `Código` to `sku` and `Descripción` to `name`. Ask about any column you are not sure of. Read each command's input with `erp_commands_describe`.
2. Ask which **company** (empresa) sells, buys and stocks the **products** (productos), and find its `company_id` with `erp_list_companies`.
3. Ask whether the file comes from a system of record whose products are already validated. When it does, the products start validated. See "Products from a system of record".
4. List the **identifier types** (tipos de identificador) the code columns need, such as `product_code` for the old system's code and `ean` for a barcode. `catalog.define_identifier_type` cannot run in a batch, so before the dry run, define each one with `erp_commands_run`, one call per type, with the key, a name the person reads, and `enforce_uniqueness` when no two products share the code. "Another identifier type already uses this key." means the type exists. Its `detail.identifier_type` holds the stored type. When the person needs unique codes and its `enforce_uniqueness` is `false`, stop and ask whether to make the type unique. Run `catalog.revise_identifier_type` only when they confirm, with the type's `identifier_type_id` and its other stored values. Otherwise go on.
5. When the file has a brand column, define the brands before any product. Read the brands that exist with `erp_queries_run` and `catalog.list_brands`. Take the file's distinct brand values, ignoring case and extra spaces, and ask the person which are one brand under two spellings. Send one `catalog.define_brand` item per brand (`code`, `name`, `manufacturer`, and `aliases` for the spellings the file uses) in their own batch, preview it with `dry_run: true`, and run it before the products. Keep each `brand_id` the result returns.
6. Build one group per row, and keep the row each item came from:
   1. `catalog.create_product` with a `product_id` you generate (a ULID, upper case), the `brand_id` of the row's brand, `manufacturer` and `manufacturer_part_number` when the file has them, a `source` of type `import` whose `id` names the row in the old system (such as `navasoft:A-00123`), and `initial: "validated"` when step 3 says so. Generate each row's `product_id` once and send that same id in the dry run, the real run and every retry. Fixor answers a row it already loaded with the product it created then, under that product's id, so a new id would make the row's other items refer to a product that does not exist.
   2. `sales.set_product_prices` with the **list price** (precio de lista) `base_price`, its `base_currency` and the **cost** (costo) `cost_price`, when the file has them. Send prices as decimal strings, such as `"12.50"`.
   3. `catalog.configure_company_product` for the company, naming that `product_id`.
   4. `catalog.add_product_identifier` for each code, such as the old system's code or a **barcode** (código de barras). Send `expected_version` 1 for the first identifier and one more for each next one. The prices and the company configuration do not move the product's version.
7. Tell the person how many items and batches the file needs. Split a file of more than 5,000 items into several batches, never inside a group.
8. Check that every command of the items is `dry_runnable`. Send the items with `erp_batches_run` and `dry_run: true`. A command that sends something outside Fixor, such as an email, cannot run in a dry run: leave the groups that hold one out of the dry run, whole, and preview the rest.
9. Read the outcome with `erp_batches_get`. When it is still `queued` or `running`, wait and read again. Then read the refusals with `status: "rejected"`, page by page with `cursor`.
10. Report the **refusals** (rechazos) grouped by message, each with the rows it came from. A refused item's `position` is its index in the list you sent, counted from 0. Fix the rows with the person, or leave them out. When a validated start is refused because the product lacks what an order needs, offer to load those rows `preliminary`, with their attributes in the group when the file has them, for a catalog manager to validate. "This source document was already used with different lines." means a row with this source loaded before with other content, or with another status. Read the product that row created and ask the person which is right. "This identifier type does not exist or is inactive" names a type step 4 missed, or one a person deactivated. Define a missing one. For an inactive one, tell the person to activate it in Fixor.
11. Ask the person to confirm the real run, with how many records it writes. When it holds a command that sends something outside Fixor, say what leaves Fixor and to whom, and that it cannot be undone.
12. When the person confirms, send the real run with `dry_run: false` and a new `request_id`.
13. Report how many records were created, how many are validated and which rows were refused. Products created validated are ready to sell. For the ones created `preliminary`, tell the person a **catalog manager** (jefe de catálogo) validates them in Fixor.

## Tools

| Tool | Use |
|---|---|
| `erp_batches_run` | Send up to 5,000 commands, with `dry_run: true` to preview. Answers a `batch_id` |
| `erp_batches_get` | A batch's status and counts, and a page of its items with each outcome. `status: "rejected"` lists the refusals |
| `erp_commands_run` | Run one command outside a batch, such as `catalog.define_identifier_type` before a load |

## Rules of this context

- Start a product validated only when the person says its source already validated it. Never switch a refused row to validated, or a validated row to preliminary, without asking.
- Dry-run an import first whenever its commands are `dry_runnable`, unless the person says not to.
- Never send a real batch before the person confirms it, with or without a dry run.
- On `batch_rate_limited`, tell the person how long Fixor asks to wait (`retry_after`, in seconds) and stop until then. Do not send the items one by one instead.
- Reuse a `request_id` only to retry the same batch after a lost answer. You get the same `batch_id` back and nothing runs twice.
- A refused group leaves nothing behind. Send it again in a new batch once it is fixed.
- Report messages, not codes, and never more rows than the person needs to act on.

## Examples

**Español.**

> Persona: ¿Por qué no se cargaron 14 productos?
>
> Llamas a `erp_batches_get` con el `batch_id` de la carga y `status: "rejected"`: 14 elementos, todos con el mensaje "Otro producto ya tiene este SKU, ahora o antes."
>
> Tú: Los 14 se rechazaron porque su SKU ya existe en Fixor. Son las filas 118, 240 y 377, y 11 más. Si son los mismos productos, no hace falta cargarlos. Si son otros, dime qué SKU les damos y los envío en un lote nuevo, con una simulación primero.

**English.**

> Person: Import this NavaSoft export of 1,200 products for Andina.
>
> You read the file: columns `Código`, `Descripción`, `Unidad`, `Precio`, `Costo`, `EAN` and `Material`. You call `erp_list_companies` (Andina SAC) and `erp_commands_describe` for `catalog.create_product`, `sales.set_product_prices`, `catalog.configure_company_product` and `catalog.add_product_identifier`: all four are `dry_runnable`.
>
> You: I'll map `Código` to the SKU and to a `product_code` identifier, `Descripción` to the name, `Unidad` to the base unit, `Precio` and `Costo` to the list price and cost in PEN, and `EAN` to a barcode. Were these products already validated in NavaSoft?
>
> Person: Yes, they're all validated in NavaSoft.
>
> You: Then I'll start them validated, so they can take orders once they load. I'll first define the `product_code` and `ean` identifier types. That is 1,200 products in 6,000 items, so two batches of 600 products, each with a dry run first, which writes nothing. Go ahead?
>
> Person: Go ahead.
>
> You call `erp_commands_run` with `catalog.define_identifier_type` for `product_code`: `applied`. For `ean`: "Another identifier type already uses this key", so it exists, and its `detail.identifier_type` shows `enforce_uniqueness: true`, as the person wants. You send the first batch with `erp_batches_run`, `dry_run: true` and `initial: "validated"` on each product, then read the refusals with `erp_batches_get` and `status: "rejected"`. You do the same for the second batch: 14 refusals in all, 9 "Another product already holds this SKU, now or before." and 5 "The product is missing what an order needs. Fill its required attributes first."
>
> You: The preview refuses 14 rows. Rows 118, 240, 377 and 6 more have a SKU already in Fixor. Rows 52, 610, 733, 901 and 1,044 are valves, and Fixor's valve category asks for a material before an order, which a product cannot have when it starts validated. I can load those 5 as preliminary with the material from your `Material` column, for a catalog manager to validate, and leave the other 9 out. Shall I load the other 1,186 products validated and priced?
>
> Person: Yes, and load the valves as preliminary.
>
> You preview the 5 valve groups again with `initial: "preliminary"` and `catalog.set_product_attributes` for the material: nothing refused. You send both real runs with new `request_id`s, without the 9 rows and with the 5 valves preliminary. `erp_batches_get` answers `completed` for each.
>
> You: 1,186 products are in Fixor, validated and priced, ready to sell. The 5 valves are preliminary with their material set: they can be quoted, and a catalog manager validates them before they take orders. 9 rows were left out because their SKU was already in Fixor.

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

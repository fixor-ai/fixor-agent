---
name: fixor-masters
description: Manage master data in Fixor. Find, create and complete products and customers with their contacts and delivery sites, export the product list to a file, create companies and warehouses, and read branches, document series, projects, reasons, exchange rates, attachments, a document's history and chain, and who keeps each domain's record for a company. Load for any question about a producto, cliente, contacto, sitio de entrega, empresa, almacén, sucursal, serie, motivo, tipo de cambio, adjunto, cadena documental, modo de autoridad or exportar productos a un archivo.
compatibility: "Requires the Fixor MCP server. Uses the erp_catalog_*, erp_customers_* and erp_organization_* tools, erp_list_companies, erp_create_company, erp_create_warehouse, and the generic erp_queries_*, erp_commands_* and erp_batches_* tools for the catalog.*, customers.*, organization.* and exports.* commands and reads."
metadata:
  author: Fixor
  version: 0.4.1
---

# Managing master data with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change, and a decision only the person's roles allow.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What master data holds

A **product** (producto) lives once in the organization, and each company configures it for itself. Its **status** (estado) decides what it may enter: `draft` nothing, `preliminary` quotes but no orders, `validated` everything, `discontinued` no new offers, `inactive` nothing new. A **preliminary product** (producto preliminar) is created from a document line, such as an RFQ line, so the line can be quoted. Only a **catalog manager** (jefe de catálogo) validates it, after resolving its **duplicate candidates** (candidatos a duplicado). A **critical change** (SKU, base unit, tracking type, classification, status, a critical attribute) goes through a **change request** (solicitud de cambio) that a person other than you and the person you act for decides.

A **brand** (marca) is a catalog record with a `code`, a `name`, an optional `manufacturer` (fabricante) and **aliases** (alias), the other spellings it is known by. Products and base price rules name a brand by its id, so a spelling mismatch never drops a discount. A code, name or alias belongs to one brand, ignoring case and extra spaces. A **retired brand** (marca dada de baja) keeps the products that have it and takes no new ones.

A **customer** (cliente) is one record in the organization. A **preliminary customer** (cliente preliminar) can receive quotes and never an order, until someone with customers:enable enables it with a confirmed **tax identity** (identidad tributaria), such as `pe.ruc`. Each company has its own **commercial relationship** (relación comercial) with it: status `active` or `blocked`, payment condition, currency, credit, seller, price catalog and default site, with its own `version`. A customer is **enabled for sales** (habilitado para vender) in a company when it is `preliminary` or `enabled` and that relationship is `active`. Its **contacts** (contactos) and **delivery sites** (sitios de entrega) move the customer's `version`.

The **organization** holds the **companies** (empresas), each a legal entity with a functional currency and a fixed country, and their **warehouses** (almacenes). You also read its **branches** (sucursales), document series, projects and cost centers, **reasons** (motivos), **exchange rates** (tipos de cambio), **attachments** (adjuntos), configuration history and **document chain** (cadena documental), and who keeps the record of each of a company's domains.

## Flows

### Find and read a product

1. Search with `erp_catalog_search_products` by SKU, identifier or name. Each match has `status`, `score` and `matched_field`.
2. Read one with `erp_catalog_read_product` for its identifiers, attributes, `managed_by` and `version`. When `redacted` lists `product_costs`, costs are hidden. Never estimate them.
3. Check an operation, such as `quote`, in one company with `erp_catalog_product_readiness`.

### Create a preliminary product and complete it

1. Search with `erp_catalog_search_products` using the customer's code and description. Show close matches. Create only when the person says none fits.
2. Confirm the name, type and base unit, then call `erp_catalog_create_preliminary_product` with `source_type` (such as `customer_rfq_line`), `source_id` and the matches you saw as `candidates`. Leave `sku` out unless the person gives one.
3. Name it on the RFQ line with `erp_sales_identify_rfq_line` (`fixor-sales`).
4. Read it with `erp_catalog_read_product` and check `erp_catalog_product_readiness` for `confirm_order`:
   - `field_missing` on `name`: call `erp_catalog_revise_product` with all five fields as you read them. A null clears one.
   - `field_missing` on `base_uom`: `erp_catalog_revise_product` cannot set the base unit. A person sets it in Fixor. Say so.
   - `attribute_missing`: call `erp_catalog_set_product_attributes` by attribute key.
   - A manufacturer code or barcode: call `erp_catalog_add_identifier`.
   - `status_not_allowed`, `company_product_missing`, `company_product_not_enabled`, `conversion_missing`, `bom_missing`: a person fixes these in Fixor. Say which and stop.
5. Tell the person a catalog manager must resolve the candidates (`catalog.resolve_duplicate_candidate`) and validate the product (`catalog.validate_product`) before an order takes it. When the person you act for is a catalog manager and asks you to, run those commands through `erp_commands_run` as any other write. Never validate on your own initiative.

### Change a product's critical data

1. Read the product with `erp_catalog_read_product` for its `status` and `version`, and confirm the change and its reason. A request is queued only for a `validated` or `discontinued` product. No tool queues one for an `inactive` product.
2. Call `erp_catalog_request_change` with the `command` and its `arguments`, reason included, such as `catalog.rename_sku` with `{"sku": "RD-6204", "reason": "Supplier code"}`.
3. Read the outcome:
   - A queued request waits for a catalog manager other than the person who asked (`catalog.decide_product_change`). Say so and stop. It expires after 30 days.
   - `change_not_critical`: the product is draft or preliminary, the attributes are not critical, or the change sets what is already there. For attribute values, call `erp_catalog_set_product_attributes`. No tool changes the SKU, base unit, tracking type, classification, status or bill of materials, so for every other command tell the person to make the change in Fixor, and stop.

### Brands

Read `references/brands.md` before you list, define, rename, retire or reactivate a brand (marca), or give a product its brand.

### Find and create a customer

1. Search with `erp_customers_find`, by tax number first when you have one. Pass `next_cursor` back as `cursor` for more.
2. Read a match with `erp_customers_read`: status, tax identity, contacts, sites, each company's relationship and `version`.
3. When nobody matches, confirm and call `erp_customers_create_preliminary` with the company, the name and any tax identity, such as `{"scheme": "pe.ruc", "number": "20512345678"}`. For a request by email or WhatsApp, pass `source_key` as `intake:<channel>:<reference>`. Fixor looks a RUC up in SUNAT: leave `legal_name` (razón social) out and the customer takes SUNAT's. Pass the customer's `fiscal_address` (domicilio fiscal) when the person or a previous system gives one: `{"line": "Av. Javier Prado Este 1234", "subdivisions": ["LIMA", "LIMA", "SAN ISIDRO"], "subdivision_code": {"scheme": "pe.ubigeo", "code": "150131"}}`, with the subdivisions' names largest first. A code its scheme refuses is `subdivision_code_invalid`: a `pe.ubigeo` has six digits. To change the address of an existing customer, run `customers.revise_customer` through `erp_commands_run` with the whole `fiscal_address`; leave it out to keep the stored one and send `clear_fiscal_address: true` to remove it. In a bulk load, send the same fields as `identity.fiscal_address` of `customers.create_preliminary_customer`.
4. Tell the person it can be quoted in that company but takes no order until someone with customers:enable enables it (`customers.enable_customer`). Offer that step when the person holds that permission. When the result's `sunat` has an estado (`status`) other than ACTIVO or a condición (`condition`) other than HABIDO, say so in one line. It is a warning, not a refusal. A `sunat` of null means SUNAT was not checked.

### Contacts and delivery sites

1. Read the customer with `erp_customers_read` for its `version` and its contact and site ids.
2. Add a contact with `erp_customers_add_contact`: name, an email or phone, and a role when the person gives one. Set `receives_e_invoices` to `true` on each contact that receives the customer's electronic invoices (a customer may have several); it needs an email (`contact_email_required`) and is separate from `role`, which stays the job title. Change one with `erp_customers_revise_contact`, sending every field as it should read; leave `receives_e_invoices` out to keep the stored role and send `false` to remove it. Through `erp_commands_run` the same input is `data.receives_e_invoices`.
3. Add a site with `erp_customers_add_site`: a `code` unique for the customer, a `name`, an `address` with `country`, `line` and `area` (such as `{"scheme": "pe.ubigeo", "code": "040101"}`), and optionally a `receiving_window` and a `recipient_contact_id`. Change one with `erp_customers_revise_site`. Documents keep the site they copied.
4. Keep the customer `version` each write returns.

### The names a customer uses for products

Fixor learns a customer's own words and codes for products (nombres que usa el cliente) from its purchase orders, from a pick on a quote and from what a person teaches in the assistant.

1. List them with `erp_queries_run`, query `customers.list_customer_aliases`, with the customer's id: each name with its product, where Fixor learned it (`customer_order_document`, `assistant_taught` or `assistant_picked`), who confirmed it and when.
2. When the person says a name is wrong, remove it with `erp_commands_run`, command `customers.remove_customer_alias`, with the customer's id and the name's `alias_id`. `alias_not_found` means the customer has no such learned name. The catalog's own aliases are the product's, not the customer's.

### Export a list to a file

When the person wants the products in a file (exportar, descargar en Excel, un archivo), or more rows than they would read in a chat, export the list instead of paging it. Page through `erp_queries_run` only when you must reason over the rows yourself.

1. Describe the list with `erp_queries_describe`, query `catalog.list_products`, and build its input from what the person asked: `scope` (send `active_catalog` for the products page's set; without it the file holds every product), `search`, `category_id`, `chip` (`unpriced`, `preliminary`, `changes` or `inactive`), `status`, `type`, `managed_by` and `sort` (`name_asc`, `name_desc`, `price_asc`, `price_desc`; without it the order is the products' ids).
2. Ask for the file with `erp_commands_run`, command `exports.request`, with `{"list": "catalog.list_products", "input": {...}}`. The answer has `export_id`, `status` `building`, `row_count`, `truncated` and the `columns` the file holds. A person without a cost permission gets no cost column. Say so when they expected one.
3. Read it with `erp_queries_run`, query `exports.read`, with `{"export": "<export_id>"}`. While `status` is `building`, wait `retry_after` seconds and read it again.
4. When `status` is `ready`, give the person the `download_url` with `file_name`, `row_count` and `filters_label`. The link works for an hour, and only for the person signed in to Fixor, so you cannot open it. For a new link, read the export again. After a day the file is deleted: `status` is `expired`, with no link, so request a new export. `truncated` means the file stops at 50,000 rows, so suggest narrower filters. `failed` carries a `failure` message to report.

An exported product file reads back through the product import with no column to map.

### Load many masters at once

Read `references/bulk-loads.md` before you load many categories, sellers, payment conditions, carriers, vehicles, drivers, suppliers or min-max policies at once in a batch (lote).

### A customer's relationship with a company

1. Read the relationship with `erp_customers_read`.
2. The terms are the person's decision. Confirm each field they want, such as status `active` or the payment condition, then call `erp_customers_configure_relationship` with the `version` you read.

### Companies and warehouses

1. List companies with `erp_list_companies`.
2. To create a company, confirm code, legal name, tax id, functional currency and country, then call `erp_create_company`. When the person's role needs an approval for it, Fixor answers `rejected` with kind `approval_required`. Report the message, say someone with rights approves it, and stop.
3. To create a warehouse, confirm company, code, name and type (`central`, `branch`, `project`, `transit`, `return`, `external`), then call `erp_create_warehouse`. A person sets its address, branch and capabilities in Fixor.
4. List branches with `erp_organization_list_branches` and numbering with `erp_organization_list_document_series` (`next_number` is the next document's number).
5. List projects and cost centers with `erp_organization_list_references`. Send an active one's id as `project_id` or `cost_center_id` on an order.
6. List reasons with `erp_organization_list_reasons`. Each has an `id` and a `code`. Send an active one in the field the tool names: `reason_id` takes the `id`, and a code field such as `reason_code` takes the `code`.

### Who keeps each domain's record

Read `references/domain-authority.md` before you work in a domain whose keeper you do not know, answer `authority_connector` or `authority_external`, prepare a change of a domain's authority mode (modo de autoridad), or read the accounting feed (eventos contables) of a company. Its first read is `organization.list_company_authorities` through `erp_queries_run`.

### Exchange rates

1. List rates with `erp_organization_list_exchange_rates` for the pair, date and source. A pair is never inverted: USD/PEN and PEN/USD are two rates. Each rate has a `rate_type`: `buy`, `sell`, `mid` or `official`. Quotes and purchase orders read the rate of their company's document rate rule: `official` reads the country's official source (in Peru, `sunat` `sell` on USD/PEN), `erp` the connector's `mid` rate, and `own` the only `mid` rate. Under `erp` and `own`, the newest rate up to seven days old holds until a later one is recorded; `official` reads only the day's own rate. Fixor's screens call the rule the company's exchange rate source ("Fuente"): SUNAT, the connector's name, or Manual.
2. When it is missing, confirm and call `erp_organization_record_exchange_rate` with `base` and `quote` (such as `USD` and `PEN`), `rate_date` as `YYYY-MM-DD`, the `rate` as a decimal string, such as `"3.752"`, and its `source`, such as `sbs`. Send `rate_type` for a buying, selling or official rate; leave it out for `mid`. Send `manual` only for a rate the person gives you, since it records their attestation.
3. To change which rate a company's documents read, confirm with the person and run `organization.set_document_rate_rule` through `erp_commands_run` with `company_id`, `rule` (`official`, `erp` or `own`), `effective_from` (today or later in the company's zone; an earlier date is `effective_date_past`) and a `reason`.

### Attachments

1. List a document's files with `erp_organization_list_attachments` by `entity_type` and `entity_id` (a product's ULID for a product).
2. Confirm the file, its company and the document. Upload it with `erp_organization_upload_attachment`: the file as base64 in `content_base64` (at most 5 MB decoded), its `file_name`, and its `sha256`. Use `restricted` only when the person asks. The result's `id` is the attachment, and `current_version.number` is the file's version.
3. Link it with `erp_organization_link_attachment`: send that `id` as `attachment_id`, with `entity_type`, `entity_id` and a `purpose`: `original`, `evidence`, `document` or `other`.

### A document's history and chain

- `erp_organization_read_history` gives each changed field with before, after, actor and reason. Narrow it by subject and window.
- `erp_organization_list_members`, `erp_organization_list_roles`, `erp_organization_read_role` and `erp_organization_list_invitations` read the team. They need the `org:admin` scope, which a connection grants on its own line; `missing_scope` means the person reconnects and approves it. Changing roles, members and invitations goes through `erp_commands_run` with the same `org:admin` scope, such as `organization.invite_user` or `organization.set_member_roles`, and which companies a member acts in through `organization.grant_company_access` and `organization.revoke_company_access` (refused with `company_roles_held` while the member holds a role in that company), for a person whose role manages members. Fixor tells the owner of each such change made through MCP.
- `erp_organization_read_document_chain` gives every document linked to one, from quote to proof of delivery. When `truncated` is true, read again from a document near the edge. A `restricted: true` node is hidden from the person. Never guess what it holds.

## Tools

| Tool | Does |
|---|---|
| `erp_catalog_search_products` | Search products by SKU, identifier or name |
| `erp_catalog_read_product` | Read one product with its `version` |
| `erp_catalog_product_readiness` | Say whether a product may enter one operation in one company |
| `erp_catalog_create_preliminary_product` | Create a preliminary product from a document line |
| `erp_catalog_revise_product` | Set a product's name, description, brand (`brand_id` or a brand text), manufacturer and part number |
| `erp_catalog_set_product_attributes` | Set or clear attribute values |
| `erp_catalog_add_identifier` | Add a manufacturer code, barcode or other identifier |
| `erp_catalog_request_change` | Ask a catalog manager to approve a critical product change |
| `erp_customers_find` | Find customers by name, code or tax number |
| `erp_customers_read` | Read a customer with contacts, sites, relationships and `version` |
| `erp_customers_create_preliminary` | Create a preliminary customer in a company |
| `erp_customers_add_contact` | Add a contact |
| `erp_customers_revise_contact` | Change an active contact |
| `erp_customers_add_site` | Add a delivery site |
| `erp_customers_revise_site` | Change an active delivery site |
| `erp_customers_configure_relationship` | Set a company's terms with a customer |
| `erp_list_companies` | List the companies the person may act in |
| `erp_create_company` | Create a company, pending an approval when the person's role needs one |
| `erp_create_warehouse` | Create a warehouse in a company |
| `erp_organization_list_branches` | List a company's branches |
| `erp_organization_list_document_series` | List how a company numbers each document type |
| `erp_organization_list_references` | List projects and cost centers |
| `erp_organization_list_reasons` | List reason codes by kind |
| `erp_organization_list_exchange_rates` | List exchange rates, newest first |
| `erp_organization_record_exchange_rate` | Record a public or connector exchange rate |
| `erp_organization_list_attachments` | List the files attached to a document or line |
| `erp_organization_upload_attachment` | Upload a file as an attachment |
| `erp_organization_link_attachment` | Link an uploaded file to a document or line |
| `erp_organization_read_history` | Read the configuration history |
| `erp_organization_read_document_chain` | Read every document linked to one |
| `erp_organization_list_members` | List the organization's members with their emails and roles. Needs `org:admin` |
| `erp_organization_list_roles` | List the organization's roles with their versions and how many hold each. Needs `org:admin` |
| `erp_organization_read_role` | Read a role's permissions, version and holders. Needs `org:admin` |
| `erp_organization_list_invitations` | List the organization's invitations by status. Needs `org:admin` |

## Rules of this context

- `product_managed_by_connector`: change those fields in the ERP. Attributes and identifiers still work. `product_inactive`: no request is queued for it. A catalog manager reactivates it (`catalog.reactivate_product`).
- `change_requires_approval`: send the same values through `erp_catalog_request_change`. `reason_required`: add a reason. `change_not_critical`: the product is draft or preliminary, or the change is not critical. For attribute values, call `erp_catalog_set_product_attributes`. For every other command, tell the person to make the change in Fixor, and stop. `change_request_exists`: one already waits, so do not ask again.
- `attribute_not_in_template` or `attribute_invalid`: fix the key or the value's type.
- `identifier_taken` and `sku_taken` name the product holding the value. Show it, since it may be the same item. `source_mismatch`: a product already came from that line, so read it.
- `tax_id_taken` names the customer holding the number, often the one the person means. A shared name, email or phone creates the customer anyway with a duplicate candidate for a person. Say so.
- A customer with `duplicate_of_customer_id` lost to that customer: use the survivor. A `suspended` customer takes no new quotes.
- When `redacted` lists `customer_personal_data`, do not revise contacts or sites, since you cannot send fields you cannot see. Ask a person.
- `contact_invalid` needs an email or phone. `address_incomplete` needs the area. `site_code_taken`, `company.code_taken` and `warehouse.code_taken` need another code.
- `customer_not_enabled_in_company`, from sales: the relationship is missing or `blocked`, or the customer is not `preliminary` or `enabled`. Read the customer. For a missing or `blocked` relationship, follow "A customer's relationship with a company" and confirm the status the person wants. For any other customer status, someone with customers:enable changes it (`customers.change_customer_status` through `erp_commands_run`), with a reason in their words.
- `source_reserved`: the source belongs to the daily import of a country's official rate, such as `sunat` in Peru. Fixor records that rate itself every day; record a figure of your own under another source, and leave a wrong official figure to an operator.
- `manual_rate_by_agent`: a person records it. `rate_exists`: a person corrects the rate. `currency_not_enabled`: a person enables the currency.
- `file_too_large` (over 5 MB), `mime_not_allowed` (PDF, images, text, CSV, XML, Word and Excel pass), `hash_mismatch` (upload again), `entity_not_in_company` (a company's file links only to its own documents).
- Branches, series, references and reasons are read-only here. A person changes them in Fixor.
- `authority_stage_one`: the mode of `inventory`, `procurement`, `sales` and `dispatch` follows the organization and cannot be set for one company. `authority_combination_unsupported` names the `rule` that failed and the `domains` that must be in `fixor` first. `authority_has_records`: the domain already has records, so its mode no longer changes here. `authority_mode_unsupported`: no connector keeps a stage 2 domain, so the mode is `fixor` or `external`.
- `exports_not_enabled`: list exports are not on for the organization yet. The person asks their Fixor contact. `too_many_exports`: three exports are being prepared already, so wait for one. `unknown_list`: only `catalog.list_products` can be exported today. `invalid_input`: the `input` has a filter or value the list does not take, so describe the list again and fix it. `export_not_found`: the export is not the person's, or the id is wrong.

## Examples

**Español.**

> Persona: Da de alta a Minera Andina, RUC 20512345678, con entrega en Av. Ejército 1020, Arequipa, ubigeo 040101.
>
> Llamas a `erp_list_companies` (una empresa) y a `erp_customers_find` con el RUC y con el nombre: sin resultados.
>
> Tú: Creo el cliente preliminar Minera Andina con RUC 20512345678 en tu empresa. ¿Confirmas?
>
> Persona: Sí.
>
> Llamas a `erp_customers_create_preliminary` con `request_id` `cust-minera-4b2d`: `applied`, versión 1.
>
> Tú: Listo. Agrego el sitio ARQ-1, de nombre "Planta Arequipa", en Av. Ejército 1020, ubigeo 040101. ¿Confirmas?
>
> Persona: Sí. Y ponle crédito a 30 días.
>
> Llamas a `erp_customers_add_site` con `expected_version` 1, `code` ARQ-1, `name` "Planta Arequipa" y la dirección con país PE y ubigeo 040101: `applied`, versión 2.
>
> Llamas a `erp_customers_read`: Minera Andina todavía no tiene relación con tu empresa.
>
> Tú: Agregué ARQ-1. Para venderle, activo su relación con tu empresa. El pago a 30 días es una condición de pago de Fixor, y desde aquí no puedo buscarla: elígela en Fixor al revisar la relación. ¿Activo la relación?
>
> Persona: Sí.
>
> Llamas a `erp_customers_configure_relationship` con estado `active` y sin `expected_version`, porque la relación no existía: `applied`, versión 1.
>
> Tú: Minera Andina está activa en tu empresa. Puedes cotizarle ya, pero una orden necesita que alguien lo habilite en Fixor.

**English.**

> Person: Line 3 of RFQ-0192 asks for a "hydraulic hose 1/2in, 10 m". We don't have it. Add it so I can quote it.
>
> You call `erp_list_companies` (one company), `erp_sales_read_rfq` for the line id, and `erp_catalog_search_products` with "hydraulic hose 1/2": a 3/8in hose (score 41) and a 1/2in fitting (score 38).
>
> You: Neither match fits. I will create the preliminary product "Hydraulic hose 1/2in, 10 m", goods, unit, from line 3, with those two as candidates. Go ahead?
>
> Person: Yes.
>
> You call `erp_catalog_create_preliminary_product` with `request_id` `prod-rfq0192-l3-9c1e`: `applied`, SKU P-000318, `preliminary`.
>
> You: Created P-000318. Shall I name it on line 3?
>
> Person: Yes.
>
> You call `erp_sales_identify_rfq_line`: `applied`. You call `erp_catalog_product_readiness` for `confirm_order`: `status_not_allowed`, and `attribute_missing` on `pressure_rating`.
>
> You: You can quote P-000318 now. Before an order takes it, a catalog manager must validate it, and it needs a pressure rating. Give me the rating and I will set it.

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

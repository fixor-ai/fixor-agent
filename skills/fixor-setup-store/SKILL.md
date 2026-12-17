---
name: fixor-setup-store
description: Set up a new Fixor store by chat, from an empty organization to one that can quote and sell. Finds what is missing with erp_setup_status, asks the owner for what each step needs, runs the steps the owner's role allows, approvals and validations included, and names the ones someone else does in Fixor. Load when the person asks to set up, configure or start a store, company or organization in Fixor, or asks what their store still lacks (configurar la tienda, empezar con Fixor, qué me falta).
compatibility: "Requires the Fixor MCP server. Uses erp_setup_status, erp_create_company, erp_commands_describe, erp_commands_run and erp_batches_run."
metadata:
  author: Fixor
  version: 0.3.1
---

# Setting up a store with Fixor

Follow the rules in `fixor-workflow` for every write. To load many records at once, follow `fixor-import-catalog`.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What a store needs

A **store** (tienda) can sell when it has a **company** (empresa) with its **tax ID** (RUC) and **time zone** (zona horaria), a **warehouse** (almacén) with its address, **sales settings** (configuración de ventas) that name the warehouse sales take stock from, **document series** (series) for **sales orders** (órdenes de venta, `SO`), **dispatch orders** (órdenes de despacho, `DO`) and **shipments** (envíos, `SH`), a **payment condition** (condición de pago), a **default sale tax code** (código de impuesto de venta por defecto) in an approved **tax profile** (perfil tributario), a **validated product** (producto validado) that a company sells, an **enabled customer** (cliente habilitado), and a **team** (equipo) beyond the **owner** (dueño). A **currency** (moneda) besides the company's own is optional, and so are the **unit codes** (códigos de unidad) of the units the products use, which fiscal documents name: `erp_setup_status` lists each unit without one with the code Fixor suggests, and a person accepts them in Settings, Dispatch, Fiscal documents.

`erp_setup_status` checks each of these. Every missing item names the commands that fix it, who runs each one and its policy:

- `by: "agent"`: the owner's role allows it, so you may run it, with `erp_commands_run` or, for many records, `erp_batches_run`. Validating products and enabling customers are among these for an owner.
- `by: "person"`: someone else does it, because the owner's role does not allow it, or a person does it in Fixor because Fixor has no command for it yet (a `command` of null).
- `policy: "control_change"`: the fix changes who may do what. Follow the control-change rule below.

An item marked `optional` is shown and not counted toward `complete`. Ask the owner whether they need it.

## Flows

### Set the store up

1. Call `erp_setup_status`. Tell the owner, in plain words and in the language of their latest message, what is missing. Do not list command names.
2. Ask for what the steps need before you start: each company's legal name, tax ID, currency and country; the warehouses with their addresses; the other currencies they quote or buy in; how they number orders; and whether they have a **file** (archivo) of products or customers.
3. Create each company first, since every other step names one. Confirm its code, legal name, tax ID, currency and country with the owner. The country cannot change later. Then call `erp_create_company`. Its result has the `company_id`.
4. For each step an agent may run, in the order `erp_setup_status` lists them:
   1. Read the command's input with `erp_commands_describe`.
   2. Say what you will write and wait for the owner's yes. For a control change, show its effect first, as the rule below says.
   3. Run it with `erp_commands_run`, or, when it writes many records, as a batch following `fixor-import-catalog`.
5. Load products and customers from a file with `fixor-import-catalog`. Give each customer a `source_key`, such as `intake:chat:<reference>`, so a request sent again finds the same customer.
6. Call `erp_setup_status` again. Read what is left to the owner, each item with who does it. Stop when `complete` is true, or when every item left is the owner's.

### Hand a step to another skill

A step loads another skill as `fixor-workflow` says in "When one skill loads another".

- **`fixor-import-catalog`, for a batch or a file.** Pass the `company_id`, the commands the step names and the records the owner gave. It runs its own dry run and confirmation, and hands back the outcome (`done`, or `done_in_part` with what applied and each refusal with its code), the batch's id and how many items applied. Fix or leave out the refused rows with the owner, then call `erp_setup_status` again (step 6).
- **`fixor-masters`, for one product, customer or warehouse.** Pass the `company_id` and what the owner gave. It hands back the outcome and the record with its code and version. Go on with the next item `erp_setup_status` lists.

## Tools

| Tool | Use |
|---|---|
| `erp_setup_status` | What the store still lacks, each item with its fixes, who runs them and their policy. `complete: true` means nothing required is missing |

The steps themselves run through `erp_commands_describe` and `erp_commands_run` (`fixor-workflow`), `erp_batches_run` (`fixor-import-catalog`), and `erp_list_companies` (`fixor-masters`).

## Rules of this context

- Ask before you assume. A wrong tax ID or currency is costly to undo.
- A step whose fix is `person` is not yours to run. Say who does it and where in Fixor, and go on with the next step.
- Validate a product, enable a customer or supplier, or approve stock only when the owner asks for it after you showed what it does. Each is a decision, so confirm it item by item or, for a batch, say how many records it decides.
- When `erp_commands_describe` answers `policy: "control_change"`, or the command sets who may do what or when a person must approve (a minimum margin, an approval rule, a role, an invitation), show the owner the effect before the yes: each value you will set, and each value you leave out and what it becomes. For `sales.configure_company_sales`, read the company's current settings first and send the values you do not change as they are.
- A quote's tax comes from its company's default sale tax code, not from a store setting. A Peruvian company applies its country's seed with `tax.apply_pack_seed`, and someone with the approval permission approves each draft. A company with one rate defines the tax (`tax.define_tax`), a rate version (`tax.draft_rate_version`), a sale code (`tax.define_tax_code`) and a profile that names the code (`tax.draft_tax_profile`). These are drafts, and quotes take no tax until a person with the approval permission approves the rate version (`tax.approve_rate_version`) and the profile (`tax.approve_tax_profile`) and activates the code (`tax.activate_tax_code`), in Fixor's tax settings. Those steps are `human_only`: name them and who runs them, then wait, and call `erp_setup_status` again once the owner says they are done. The first profile may allow one person to draft and approve, for a store run by one admin; say so to the owner before you send it.
- When `erp_setup_status` reports an item done, do not repeat it.

## Examples

**Español.**

> Persona: ¿Qué me falta para poder vender?
>
> Llamas a `erp_setup_status`: falta el código de impuesto de venta por defecto, y faltan productos validados y clientes habilitados, todos con `by: "agent"`.
>
> Tú: Te faltan tres cosas. Tu empresa no tiene impuesto de venta por defecto: lo aprueba quien tenga el permiso de aprobar impuestos, que en tu equipo es tu contadora. Los 120 productos que cargamos esperan validación, y el cliente Minera Los Andes espera que lo habiliten. Tu rol permite hacer ambas cosas. ¿Valido los 120 productos y habilito a Minera Los Andes en un lote?
>
> Persona: Sí. Y la contadora ya aprobó el IGV.
>
> Llamas a `erp_batches_run` con los 121 elementos y un `request_id` nuevo. Fixor responde que se aplicaron todos.
>
> Llamas a `erp_setup_status`: `complete: true`.
>
> Tú: Tu tienda ya puede cotizar y vender.

**English.**

> Person: I want to start using Fixor for my distribution business.
>
> You call `erp_setup_status`: twelve items missing, beginning with the company.
>
> You: Your store has nothing set up yet. We start with the company. What are its legal name, RUC, currency and country?
>
> Person: Andina SAC, RUC 20512345678, in soles, in Peru.
>
> You: I'll create the company AND, "Andina SAC", RUC 20512345678, in PEN, in Peru. The country cannot change later. Go ahead?
>
> Person: Yes.
>
> You call `erp_create_company` with a new `request_id`: `applied`, `company_id` `6f1c…`. You call `erp_commands_describe` for `organization.create_warehouse`.
>
> You: I'll create the warehouse LIM, "Lima central", type central, in Andina SAC. Go ahead?
>
> Person: Yes.
>
> You call `erp_commands_run` with `organization.create_warehouse` and a new `request_id`. Fixor answers `applied`.
>
> You: The warehouse is ready. Next, the sales settings: Andina SAC sells from LIM and allows partial deliveries. It has no minimum margin today and keeps none. Shall I set that?

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

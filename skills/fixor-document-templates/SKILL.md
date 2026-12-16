---
name: fixor-document-templates
description: Design the PDFs Fixor prints. Build or change the template of a quote, a sales order, a purchase order to a supplier or a supplier RFQ, from a description or from the person's own sample document, preview each page as an image before saving, and hand back the link to edit it in Fixor. Load when the person asks to set up, copy, match, change or fix how a document looks, shares a sample quote or order to reproduce, or says plantilla, formato de cotización, diseño del PDF, membrete, encabezado, pie de página or logo.
compatibility: "Requires the Fixor MCP server. Uses the erp_documents_* tools and the generic erp_commands_* tools for the documents.* commands."
metadata:
  author: Fixor
  version: 0.1.2
---

# Designing document templates with Fixor

Follow the rules in `fixor-workflow` for every write: read first, confirm with the person, one `request_id` per change. A template is an organization setting, so every tool and command here needs the `org:admin` scope and the permission to manage quote settings.

Answer in the language of the person's latest message. Fixor's records, such as warehouse, product and customer names, and a refusal's `message` may be in another language: quote a record's name as it is, and write everything else in the language of that message. Write as `fixor-workflow` says in "Voice": a message that needs the person's answer ends with one question, and nothing after it.

## What templates hold

A **document template** (plantilla) decides how one **document type** prints as a PDF: `quote` (cotización), `sales_order` (orden de venta, printed as the customer's orden de compra), `purchase_order` (orden de compra a proveedor) or `supplier_rfq` (solicitud de cotización a proveedor). Each type has one **default** template, and every document of that type prints with it. Changing the default changes what customers and suppliers receive from that moment.

A template has one of two **formats** (formatos):

| Format | It is | Choose it when |
|---|---|---|
| `html` | Liquid HTML in `template_html` and CSS in `custom_css` | The person wants an existing design matched closely. You write the page. |
| `blocks` | A `layout` of visual blocks, each with settings and a style | The person will keep editing without code, and a clean standard layout is enough. |

Both formats share the rest:

- **Liquid** is standard Liquid, as Shopify defines it, plus Fixor's filters: `money`, `number`, `date` with month names in the document's language, `amount_in_words`, `qr_code`. A blank field is nil. Output is not escaped, so end every text field with `| escape`. An unknown tag or filter is an error and the save is refused.
- **The page** (página, `layout.page`): paper, orientation, margins, font, accent color, a background image such as a letterhead paper (membrete), and which header the pages after the first print.
- **Pages** (páginas). Fixor lays the body out into pages itself. A table breaks between rows and repeats its head, text breaks between words, and CSS `break-before`, `break-after` and `break-inside` are followed. Never write `@page` rules, `position: fixed` or running headers.
- **Parts** are shared headers (encabezado) and footers (pie de página). A template names a header, an optional header for the following pages and a footer. One part serves many templates, so saving a part changes every template that uses it.
- **Images** (imágenes) are named: `asset:<name>` goes wherever an image address goes. The organization's logo is the field `organization.logo_url`.
- **Versions** (versiones). Each save keeps the template as a version, the last 50. Any of them can be restored.

Do not rely on this skill for field names, block settings or limits. `erp_documents_template_reference` answers them for the organization you are working in.

## Flows

### Reproduce the person's own document

This is the main flow: the person shares a sample, such as a quote they send today as a PDF, and wants Fixor to print the same.

1. Read the sample yourself, every page. Note the paper size and orientation, the margins, the font, the colors, what repeats on every page, each labelled field, the table's columns in order, the totals and the fixed text such as terms.
2. Call `erp_documents_list_templates` to see what the organization has. Ask whether to change an existing template or make a new one. Prefer a new one: the default stays as it is until the person decides.
3. Call `erp_documents_template_reference` with the document type. Map every variable piece of the sample to a field from it. Text that never changes stays as text.
4. Tell the person what has no field in Fixor before you build. Offer a fixed text, or leave it out. Never invent a field name: a field the document does not have prints nothing.
5. Write the template in `html` format unless the person asked for the visual format. Start from the reference's `starter` and change it.
6. Preview it with `erp_documents_preview_template`: `document_type`, `format`, `template_html`, `custom_css` and a `layout` with the page. Nothing is saved. Look at the pictures beside the sample and correct the differences. Repeat until they match.
7. Preview again with a real document from the reference's `preview_with`, and with the last page in `pages`. Real data is longer and has empty fields.
8. Resolve every error in `problems`: a template with one cannot be saved. Read each warning. A warning for a field of the organization's own that the sample lacks is fine. A warning for a mistyped field is not.
9. Confirm with the person: show the final picture and say what you will create.
10. Create it with `documents.create_template` (`start: "html"`, a `name`), then save your content with `documents.save_template` and the `template_id` it answered.
11. Report what you built, as the last flow says.

### Use a repeating header or footer

Use parts when the sample repeats a band on every page, or when two document types share it.

1. Look for a part to reuse in `erp_documents_list_templates`. Read it with `erp_documents_read_template` and `part_id`.
2. To make one, run `documents.add_part` with `kind` `header` or `footer`, then `documents.save_part` with its `blocks`. A part is always a list of blocks. An `html` block takes any Liquid HTML, and `custom_css` styles it. A new part prints nowhere until a template names it, so creating one changes no document.
3. Before you save a part that templates already use, tell the person which templates will change. `used_by_template_ids` names them.
4. The preview shows saved parts only. To see a part on a template, call `erp_documents_preview_template` with the `template_id` and the part's id as `header_part_id`, `continuation_header_part_id` or `footer_part_id`. That saves nothing on the template.
5. Once the person agrees with the picture, name the parts in the template with `documents.save_template`: `header_part_id`, `continuation_header_part_id`, `footer_part_id`. Set `continuation_header` in the page to `same`, `none` or `part`.
6. Put the page number in the footer: `{{ page.number }}` and `{{ page.total }}`.

### Add images

1. For the logo, use `{{ organization.logo_url }}`. When the reference says no logo is uploaded, ask the person to add it in Fixor's organization settings.
2. For any other image, such as a letterhead paper, a stamp or a signature, write `asset:<name>` in the template now.
3. A small image you hold as a file: upload it with `erp_organization_upload_attachment` (`fixor-masters`), then run `documents.upload_asset` with the `name` and the `attachment_id`.
4. An image too large to send, or one only the person has: ask them to upload it in the template's editor under the same name. Until then it prints nothing and the preview warns. Say this in your report.
5. For a letterhead paper, set `background` in the page to `asset:<name>` and widen the margins so the content clears the printed bands.

### Change an existing template

1. Read it with `erp_documents_read_template`. It answers everything `documents.save_template` takes.
2. Preview the change with `erp_documents_preview_template`: the `template_id` plus only the inputs that change.
3. Confirm with the person, then save with `documents.save_template`. Leave out every input you do not change: an input left out keeps its stored value.
4. To undo a save, read the template's `versions` and run `documents.restore_template_version`. The restore becomes the next version.

### Make a template the default

Only when the person asks. Say what it means first: every document of that type prints with this template from now on. Then run `documents.set_default_template`.

### Report what you built

After a save, give the person what they need to take over:

1. The template's name and whether it is the default yet.
2. Its `editor_url`, as a link: the page in Fixor where they keep editing it.
3. A table of what you mapped: each part of their sample and the field that fills it.
4. What you could not match, and why: a field Fixor does not have, an image still to upload, a font replaced by a close one.
5. What to check: a real long document, and one with empty fields.

## Tools

| Tool | Does |
|---|---|
| `erp_documents_list_templates` | List the templates, the shared headers and footers and the images, each with its `editor_url` |
| `erp_documents_read_template` | Read one template or one part whole, with its versions and what is wrong with it now |
| `erp_documents_template_reference` | Answer the fields, lists, Liquid rules, page settings, blocks, images, limits and a starter for a document type |
| `erp_documents_preview_template` | Render a saved template, a change or a new one, and answer pictures of the pages, the problems and the layout warnings. Saves nothing |

The changes are commands. Run each with `erp_commands_run` (`fixor-workflow`), and read its input with `erp_commands_describe` the first time:

| Command | Does |
|---|---|
| `documents.create_template` | Create a template for a document type, from the visual starter, a copy of the default or raw HTML |
| `documents.save_template` | Save a template's name, format, content, page and parts as its next version |
| `documents.duplicate_template` | Copy a template |
| `documents.set_default_template` | Make a template the default of its type |
| `documents.restore_template_version` | Bring back an earlier version as the next one |
| `documents.delete_template` | Delete a template |
| `documents.add_part`, `documents.save_part`, `documents.delete_part` | Add, save and delete a shared header or footer |
| `documents.upload_asset`, `documents.delete_asset` | Name an uploaded image, and delete one |

## Rules of this context

- **Look before you save.** Never save a template you have not previewed. The pictures are the only way to know what it prints.
- **Match what the sample shows, not what you assume.** Compare the picture with the sample for every region: the order of the columns, the labels' words, the alignment of the amounts, what is bold.
- **Money and dates.** Print an amount with `| money` and the currency from `document.currency_symbol`. Fields such as `document.date` are already written for the reader. For another format, use `document.date_iso` with `| date`.
- **The total in words** (son: … soles) is `document.total_in_words`.
- **`document.*` works for every type.** Prefer `document.number`, `document.date`, `document.billable_items` and `document.grand_total` over the type's own fields, so a part is reusable.
- `document_template_invalid` means Liquid refused the template. `detail.problems` lists every error with its line. Fix them all and preview again before you retry.
- `content_cut_off` in the layout warnings means something taller than a page cannot be cut. Give it rows or paragraphs, or remove `break-inside: avoid`.
- `body_too_small` means the header and footer leave too little room. Shorten them, or use a compact header after the first page.
- A warning that an image is not uploaded is not an error. The template saves and prints nothing in its place.
- **Do not delete or replace the default** without the person asking. To try a design, create another template and leave the default alone.
- **Only a person** approves how their documents look. Show the picture, wait for a yes, then save.

## Examples

**Español.**

> Persona: Quiero que el pie de página de mis cotizaciones diga el horario de atención y el número de página.
>
> Llamas a `erp_documents_list_templates`: la plantilla por defecto de cotización usa el pie "Pie principal" (part 4), que también usan dos plantillas más. Llamas a `erp_documents_read_template` con `part_id` 4.
>
> Tú: El pie "Pie principal" lo usan tres plantillas: Cotización estándar, Orden de compra y Solicitud a proveedor. Si lo cambio, cambia en las tres. ¿Lo cambio ahí, o creo un pie nuevo solo para las cotizaciones?
>
> Persona: Uno nuevo solo para cotizaciones.
>
> Tú: Creo el pie "Pie de cotizaciones" con el horario y el número de página. Mientras ninguna plantilla lo use no cambia ningún documento. ¿Lo creo para mostrarte cómo queda?
>
> Persona: Sí.
>
> Ejecutas `documents.add_part` (`kind` `footer`) y `documents.save_part` con sus bloques, cada uno con su `request_id`. Fixor responde `applied` con el pie nuevo, part 9. Llamas a `erp_documents_preview_template` con el `template_id` de la cotización y `footer_part_id` 9: la vista previa no guarda nada en la plantilla. La imagen muestra "Atención: lunes a viernes de 9 a 18 h" a la izquierda y "Página 1 de 2" a la derecha.
>
> Tú: Así queda el pie (imagen). ¿Lo pongo en la plantilla Cotización estándar?
>
> Persona: Sí.
>
> Ejecutas `documents.save_template` con `footer_part_id` 9 y su `request_id`. Fixor responde `applied`.
>
> Tú: Listo. Las cotizaciones imprimen el pie nuevo desde ahora y las otras dos plantillas siguen igual. Puedes editarlo aquí: (enlace).

**English.**

> Person: Here is the quote we send today (quote-sample.pdf). Set Fixor up to print the same.
>
> You read the PDF: A4, a logo top left, a boxed "QUOTATION No.", customer name and tax ID, a table of code, description, quantity, unit price and total, totals bottom right, bank details and a signature line. You call `erp_documents_list_templates` (one default quote template, "Fixor standard") and `erp_documents_template_reference` with `quote`.
>
> You: I can reproduce it as a new template and leave your current default as it is. Two things in your sample have no field in Fixor: the "Project" line and the salesperson's extension. I can leave them out or print fixed text. Which do you prefer?
>
> Person: Leave them out.
>
> You call `erp_documents_preview_template` with the draft, compare the picture with the PDF, move the totals to the right and fix the table's column order, and preview again with a real quote and its last page. No errors, no layout warnings.
>
> You: This is what it prints (pictures above). Shall I create it as "Customer quote"? It will not be the default until you say so.
>
> Person: Yes.
>
> You run `documents.create_template` and then `documents.save_template`. Fixor answers `applied`, version 2, with the `editor_url`.
>
> You: "Customer quote" is saved, not yet the default. Edit it here: (link). Mapping: customer → `customer.name`, tax ID → `customer.tax_id`, quote number → `document.number`, bank details → `organization.bank_details`. Left out: project and extension. Please check it with a long quote. Tell me when to make it the default.

Whatever the language of the examples above and of Fixor's records, answer in the language of the person's latest message.

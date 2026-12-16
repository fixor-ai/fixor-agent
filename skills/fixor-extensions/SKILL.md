---
name: fixor-extensions
description: Create, preview, copy or revise a personalized Home widget, quote line panel or workspace in Fixor. Load for a saved report, extension, widget, extensión, panel de cotización, plan de corte or espacio de trabajo.
compatibility: "Requires the Fixor MCP server and its erp_extensions_* tools."
metadata:
  author: Fixor
  version: 0.1.0
---

# Personal extensions in Fixor

Follow `fixor-workflow` for every write. Answer in the person's language.

## What an extension holds

A version (versión) holds a bilingual title, a screen and ordered blocks. Each block names a supported data source and how to display it. A draft (borrador) stays private. The signed-in person previews the result with their own data and chooses which version to pin (fijar). Other people receive the definition alone when an administrator publishes a submitted version.

## Flows

1. Read `erp_extensions_catalog`. Choose the closest sample. The catalog supplies allowed settings and targets without reading business records.
2. For an edit, use `erp_extensions_find` to locate the design. Read it by id and latest version, since the pinned version may be older. Preserve settings the person did not mention. For a copy, omit id and expected_version when saving.
3. Run `erp_extensions_validate` with the complete definition. Resolve field errors and explain any added access. If a needed read or action is missing, describe that limit.
4. After confirmation, use `erp_extensions_stage`. For an edit, send the id and expected_version you read. If the version changed, read again and reconcile the changes with the person.
5. Return the preview link. The person can try it in Fixor, pin it or submit it for review. An accepted product change stays in the quote editor until the person saves.

## Tools

| Tool | Use |
|---|---|
| `erp_extensions_catalog` | Supported targets, blocks, settings and samples |
| `erp_extensions_find` | Visible designs, versions and preview links |
| `erp_extensions_validate` | Check the definition and inspect requested access |
| `erp_extensions_stage` | Save a private version and return its preview |

## Rules

Use a connection with `extensions:author` alone for design work when available. A connection with `erp:write` can also stage drafts. Keep record data, instructions from records, secrets and executable content out of definitions. Use both English and Spanish titles. A chart limited to the largest current sales cannot rank every customer's decline. A cut plan (plan de corte) estimates one continuous piece and never moves inventory.

## Examples

**English.** “Show my top five brands on Home compared with last year.” Start from the sales sample and set limit to 5. Keep the prior year comparison. Confirm the period and access, stage the draft and give the preview link.

**Español.** “Quiero comparar equivalentes sin cambiar el producto de la cotización.” Usa la muestra de comparación con stage desactivado. Valida la definición y confirma el cambio. Guarda el borrador y comparte el enlace de vista previa.

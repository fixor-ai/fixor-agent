# Brands

Part of `fixor-masters`. Follow the rules in `fixor-workflow` for every write. This flow defines brands (marcas) and gives them to products.

## Define brands, then give them to products

1. List the brands with `erp_queries_run`, query `catalog.list_brands` (`search` matches a code, name or alias). Show close matches. Define a brand only when none fits, and never invent a second spelling of one that exists: add it as an alias.
2. Confirm the `code` (up to 64 characters, never changed afterwards), the `name`, the `manufacturer` and the aliases, then run `catalog.define_brand` with `erp_commands_run`. For many brands, put them in one `erp_batches_run` batch with `dry_run: true` first. The result carries the `brand_id`. "Another brand already has this code or name." names the holder in `detail.brand_id`. "Another brand already has this alias." means an alias is taken: read the holder and ask.
3. Give a product its brand with `brand_id` in `catalog.create_product` (and `manufacturer`, `manufacturer_part_number`), or in the `revision` of `catalog.revise_product` or `erp_catalog_revise_product`. A `brand` text that a brand's code, name or alias matches works too. A text no brand has is refused with `brand_not_found`: define the brand first. A retired brand is refused with `brand_retired`.
4. Rename a brand, or change its manufacturer or aliases, with `catalog.revise_brand` and the `expected_version` you read. Leave a field out to keep it. `manufacturer: ""` and `aliases: []` clear them. The new name becomes the brand of every product that has it. `catalog.set_brand_active` retires or reactivates a brand.

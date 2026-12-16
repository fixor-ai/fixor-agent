# Configure pricing

Part of `fixor-sales`. Follow the rules in `fixor-workflow` for every write. This flow sets up a company's pricing (configuración de precios): segments, base rules and the discount authority ladder.

## Configure pricing

1. Read `sales.read_pricing_configuration` with `erp_queries_run` for the version, authority levels, segments and configured base rules.
2. Use `erp_commands_run` with `customers.define_pricing_segment` to define a pricing segment (segmento de precios). Read each customer for its version, then run `customers.assign_pricing_segment`. A rule names its brand by the code, name or alias of a brand of the catalog (`catalog.define_brand`, see `fixor-masters`), and Fixor stores the brand's id: the rule keeps its discount when the brand is renamed. Check the brand exists with `catalog.list_brands` first. A brand the catalog does not have is refused with `pricing_brand_not_found`: define it, or use its alias. The rule matches the products that have that brand by id.
3. Describe `sales.configure_pricing` with `erp_commands_describe`. Use stable external keys and send the full authority ladder in order. Each rule needs a limit for each level. For lines without matching bounds, set `fallback_limits` with one `level` and `maximum` per authority level. The first configuration defaults these limits to zero. Later omissions preserve them. Read them back before changing the ladder, and send all fallback limits when changing its order or names. Preview the command with `erp_batches_run` and `dry_run: true`. Show the changes and any refusals before applying them with the version you read.
4. Read back the active rules and check a representative quote draft. Confirm that the price trail and authority limits match what the person approved.

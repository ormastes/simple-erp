# Tracking — `simple-erp`

Use this repository's SDN files as the record of product work. Run the Simple tracking commands from this checkout.

- Bugs use the [SDN database](bug/bug_db.sdn).
- Todos use [the todo database](todo/todo_db.sdn).
- Feature requests use [the feature database](feature/feature_db.sdn).

Use [GitHub Issues](https://github.com/ormastes/simple-erp/issues) for external reports and link them from the local records.

## Provenance from `ormastes/simple`
- Donor path: `examples/12_business/simple_erp/` on `release/1.0.0` (`e4b3a8fa0fbc2dae61c081ce1db44860a0d17571`)
- Reconciles all 13 business lanes (adding accounting, hr, inventory, manufacturing, project, purchasing, support alongside clinic, crm, market, reservation, restaurant, sale) and all 28 SSpec specs (with `doc/business_framework_guide.md` already ported in `ormastes/simple#17697`).

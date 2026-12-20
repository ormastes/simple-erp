<p align="center"><img src="https://raw.githubusercontent.com/ormastes/simple/release/1.0.0/assets/brand/simple-iceman.svg" width="72" alt="Simple"></p>

# Simple ERP

A unified business suite and ERP example in [Simple](https://github.com/ormastes/simple), with in-memory lanes for accounting, inventory, CRM, sales and more.

Part of the [Simple](https://github.com/ormastes/simple) ecosystem ([Simple language](https://github.com/ormastes/simple), [simply](https://github.com/ormastes/simply)).

## Status

Example / reference implementation (v0.1.0). State is in-memory; a durable store is not provided. Requires a Simple toolchain (`simple`).

## Features

- Two operator modes: **easy** (guided CRM, reservation, selling) and **pro** (operations, approval, accounting, inventory, audit)
- Business-suite kernel with pluggable lanes (`src/lanes/`, `src/framework/`, `src/kernel/`)
- RBAC, validation, audit events, idempotent ledger rules, guarded writes, recovery and readiness checks
- HTML dashboard and reports

## Quick start

```bash
simple run src/catalog.spl easy
simple run src/catalog.spl pro
simple run src/erp_suite.spl         # ERP baseline lanes
simple run src/business_suite.spl    # stock business suite
simple run src/dashboard_main.spl    # HTML dashboard to stdout
simple run src/extension_demo.spl
simple run src/bigbiz_demo.spl
```

## Layout

```
src/        catalog, suites, demos, kernel/, framework/, lanes/, dimensions/, report/, units/, web/
ubs_test/   kernel, lane and report specs
test/       system specs (test/03_system/app/simple_erp)
doc/        guides, design and plans
```

See the [Business Suite Framework Guide](doc/business_framework_guide.md).

## Testing

```bash
simple test test/03_system/app/simple_erp/feature/
simple test ubs_test/
```

## Screenshots

![ERP analytics](doc/screenshots/erp_analytics_liquid_dark.png)

## License

Apache-2.0 - see [LICENSE](LICENSE).

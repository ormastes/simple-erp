# Simple ERP example

Example planning module for a Simple ERP with two operator modes:

- Easy mode: guided CRM, reservation, and selling workflows for small teams.
- Pro mode: detailed operations, approval, accounting, inventory, and audit views.

Current scope is an in-memory Simple implementation: feature catalog, CRM lead
stage movement, reservation booking/cancel/no-show, selling payment totals, and
easy/pro dashboard summaries.
It now also includes production-core control examples for RBAC, validation,
audit events, inventory availability, and paid-stock fulfillment.
The latest slice adds tenant/session checks, idempotent ledger entry rules,
account balance math, and recovery checks.
Security/ops evidence now includes a tamper-evident audit chain, secret
redaction, health checks, and restore parity.
Persistence boundary evidence includes schema versioning, migration status,
repository snapshots, and restore/snapshot parity.
Guarded write evidence now proves CRM, reservation, and sale write attempts
pass through session, RBAC, validation, audit, and ledger/idempotency gates.
Write requests also produce decisions and receipts so accepted/denied outcomes
are explicit.
Readiness evidence aggregates identity, RBAC, validation, ledger, recovery,
security, and guarded-write gates for release handoff.
Durable-store readiness is intentionally blocked until the example has a
supported durable storage facade.

Run:

```bash
simple test test/03_system/app/simple_erp/feature/ --mode=interpreter      # all 6 system specs
simple run src/catalog.spl -- easy
simple run src/catalog.spl -- pro
simple test ubs_test/ --mode=interpreter   # kernel + 12-lane + report specs
simple run src/business_suite.spl              # 5-lane stock suite evidence
simple run src/erp_suite.spl                   # 12-lane open-source ERP baseline suite
simple run src/dashboard_main.spl              # HTML dashboard to stdout
simple run src/extension_demo.spl              # 6th business, zero framework edits
simple run src/bigbiz_demo.spl                 # durability/snapshot/queue/org evidence
```

Run these from the standalone ERP checkout with a Simple SDK that supplies the
standard library to external projects. The system specs use repository-local
entry points. Standalone release qualification requires a successful end-to-end
run with the candidate SDK.

## Open-Source ERP Baseline Coverage (`erp_suite.spl`)

Registered via `erp_lanes()` (12 lanes, zero framework edits):
- **Core ERP Lanes:** `accounting` (AR/AP invoices, fiscal period close, Trial Balance / Income Statement / Balance Sheet), `inventory` (multi-warehouse moves, moving-average cost, negative-stock guard), `purchasing` (PO lifecycle, partial receipts, 3-way match), `hr` (employees, PTO leave, timesheets, gross-to-net payroll), `manufacturing` (BOMs, work orders, yield), `project` (tasks, hours, margin, budget burn), `support` (tickets, SLA breach tracking).
- **Commercial & Vertical Lanes:** `crm` (leads, contacts, activities, weighted pipeline), `sale` (orders, quotes, credit notes), `reservation`, `market`, `restaurant`, plus `clinic` extension proof.

## Documentation

- [Business Suite Framework Guide](doc/business_framework_guide.md) — running specs/demos, adding lanes, RBAC policy, gate contract, and kernel guarantees.

## Phase 1 Reconciliation & Verification (`2026-12-16`)

- Reconciled from [`ormastes/simple`](https://github.com/ormastes/simple) `release/1.0.0` at commit `e4b3a8fa0fbc2dae61c081ce1db44860a0d17571` (all 13 lanes + 28 `ubs_test/*_spec.spl` files + `doc/business_framework_guide.md`).
- Standalone SDK check (`rc-1.0.0-rc.74` `linux-aarch64`): `compile src/dimensions/approval.spl --format=smf` PASS (`exit 0`, `sha256: dc748c18236590ee3db680af402152516f721a69d067682776c875f29b3b31d9`); deliberate arity error -> `exit 1`.

## Visual Gallery

`1280x800` Pure-Simple Engine2D captures showing the 12-lane ERP Analytics & balanced General Ledger (`$38,350.00` debits = credits), RBAC Guarded Write gate, tabular financial numerals, and `studio_icon_catalog_v2` iconography across Liquid & Aqua themes (`>= 16.5:1` WCAG AAA body contrast).

| Theme | Preview |
|---|---|
| **Liquid Dark** | ![Simple ERP Analytics Liquid Dark](doc/screenshots/erp_analytics_liquid_dark.png) |
| **Aqua Light** | ![Simple ERP Analytics Aqua Light](doc/screenshots/erp_analytics_aqua_light.png) |


<!-- codex-design -->
# Simple ERP Submodule Design

## Implemented Records

- `ErpFeature`: lane id and easy/pro descriptions.
- `CrmLead`: account, contact, stage, value, and next action.
- `CrmQuote`: lead id, amount, and approval state.
- `Reservation`: resource kind, capacity, booked seats, status, and deposit.
- `Sale`: channel, subtotal, tax, paid state, status, and audit note.
- `ErpUser`: user id, display name, and role.
- `AuditEvent`: user, action, target, and authorization result.
- `InventoryItem`: SKU, display name, on-hand count, and reserved count.
- `StoreOrder`: order id, SKU, quantity, and paid state.
- `TenantContext`: tenant id and display name.
- `ErpSession`: token, user id, tenant id, and active state.
- `LedgerEntry`: idempotency key, tenant id, debit account, credit account, and
  amount.
- `RecoveryCheck`: named backup/restore/replay check and pass/fail state.

## Production Slice

The production slice keeps a narrow shape:

- tenant-aware sessions decide who can write;
- append-only ledgers record every stock, sales, reservation, and payment change;
- idempotency keys prevent duplicate appends from double counting;
- balance checks derive from ledger history rather than mutable counters;
- backup and restore drills must prove the restored store matches expected balances.

## Implemented Workflows

- CRM pipeline excludes won leads and supports stage advancement.
- Quote totals include approved quotes only.
- Reservation booking rejects over-capacity requests.
- Reservation lifecycle supports booking, hold with deposit, cancel, and
  no-show.
- Selling totals include tax and distinguish paid from unpaid work.
- Payment audit coverage counts every sample selling channel.
- RBAC distinguishes admin, operator, and auditor permissions.
- Validation guards CRM, reservation, and sale sample records.
- Audit events record controlled actions.
- Inventory availability subtracts reserved stock, and fulfillment requires paid
  orders with enough available stock.
- Active session checks require matching tenant/user context.
- Ledger writes reject duplicate idempotency keys and derive account balances
  from append-only entries.
- Recovery readiness requires every backup/restore/replay check to pass.

## Production Roadmap

1. Add auth, session handling, tenant context, and RBAC before any durable
   write path.
2. Put validation and audit on every state change so bad input and untracked
   writes fail fast.
3. Introduce append-only ledgers with idempotency keys and balance checks for
   inventory, orders, payments, and reservation changes.
4. Connect CRM, store, and reservation actions to the shared ledger and audit
   path.
5. Add backup/restore verification that replays ledger state and checks
   expected balances after restore.
6. Add security hardening: least privilege, secret handling, tamper-evident
   audit records, and retention rules.
7. Add operations: health checks, logs, metrics, admin visibility, and
   recovery evidence.
8. Expand tests last, with permission, recovery, and invalid-input scenarios
   for each lane.

## Design Notes

- Keep the shared core small: one identity contract, one validation path, one
  audit format, and one ledger model.
- Let lane modules own business rules, but not permission policy or audit
  shape.
- Treat inventory and order state as ledgered facts rather than mutable ad hoc
  counters.
- Keep restore verification explicit: a restore is only good if the replayed
  balances match the pre-backup ledger totals.
- Keep the current in-memory example intact until the production slice needs a
  durable store.

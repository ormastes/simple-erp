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

## Production Roadmap

1. Add auth, session handling, tenant context, and RBAC before any durable
   write path.
2. Put validation and audit on every state change so bad input and untracked
   writes fail fast.
3. Introduce persistence with a simple repository layer and append-only ledgers
   for inventory, orders, payments, and reservation changes.
4. Connect CRM, store, and reservation actions to the shared ledger and audit
   path.
5. Add security hardening: least privilege, secret handling, tamper-evident
   audit records, and retention rules.
6. Add operations: health checks, logs, metrics, backups, restore drills, and
   admin visibility.
7. Expand tests last, with permission, recovery, and invalid-input scenarios
   for each lane.

## Design Notes

- Keep the shared core small: one identity contract, one validation path, one
  audit format, and one ledger model.
- Let lane modules own business rules, but not permission policy or audit
  shape.
- Treat inventory and order state as ledgered facts rather than mutable ad hoc
  counters.
- Keep the current in-memory example intact until the production slice needs a
  durable store.

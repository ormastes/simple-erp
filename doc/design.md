<!-- codex-design -->
# Simple ERP Submodule Design

## Slice Records

- `ErpFeature`: lane id and easy/pro descriptions.
- `CrmLead`: account, contact, stage, value, and next action.
- `CrmQuote`: lead id, amount, and approval state.
- `Reservation`: resource kind, capacity, booked seats, status, and deposit.
- `Sale`: channel, subtotal, tax, paid state, status, and audit note.
- `ErpUser`: user id, display name, and role.
- `AuditEvent`: user, action, target, authorization result, and redaction note.
- `InventoryItem`: SKU, display name, on-hand count, and reserved count.
- `StoreOrder`: order id, SKU, quantity, and paid state.
- `TenantContext`: tenant id and display name.
- `ErpSession`: token, user id, tenant id, issue time, expiry time, and active
  state.
- `LedgerEntry`: idempotency key, tenant id, debit account, credit account,
  amount, previous hash, and entry hash.
- `AuditChainEntry`: sequence, payload, previous hash, and deterministic hash
  for example-level tamper evidence.
- `SecretRedaction`: secret class, redaction rule, and output scope.
- `HealthCheck`: name, status, observed time, and freshness window.
- `RepositorySnapshot`: schema version, tenant id, domain counts, ledger count,
  and chain head.
- `MigrationStep`: schema version, migration name, and applied state.
- `RecoveryCheck`: named backup/restore/replay/parity check and pass/fail
  state.

## Production Slice

The production slice keeps a narrow shape:

- tenant-aware sessions decide who can write, and expired sessions fail closed;
- append-only ledgers record every stock, sales, reservation, and payment change;
- idempotency keys prevent duplicate appends from double counting;
- ledger and audit entries are chained so tampering breaks the hash trail;
- secret redaction happens before logs, exports, and restore evidence;
- balance checks derive from ledger history rather than mutable counters;
- backup and restore drills must prove the restored store matches expected
  balances and chain heads;
- health checks must expose live, ready, degraded, and unsafe states.

## Slice Workflows

- CRM pipeline excludes won leads and supports stage advancement.
- Quote totals include approved quotes only.
- Reservation booking rejects over-capacity requests.
- Reservation lifecycle supports booking, hold with deposit, cancel, and
  no-show.
- Selling totals include tax and distinguish paid from unpaid work.
- Payment audit coverage counts every sample selling channel.
- RBAC distinguishes admin, operator, and auditor permissions.
- Validation guards CRM, reservation, and sale sample records.
- Audit events record controlled actions and carry redaction markers.
- Inventory availability subtracts reserved stock, and fulfillment requires paid
  orders with enough available stock.
- Active session checks require matching tenant/user context and reject expired
  sessions.
- Ledger writes reject duplicate idempotency keys and derive account balances
  from append-only entries.
- Ledger chain checks fail when the previous hash does not match the current
  trail.
- Recovery readiness requires every backup/restore/replay/parity check to pass.
- Health checks stay read-only and report restore freshness and chain integrity.
- Repository snapshots expose the current schema, tenant, domain counts, ledger
  count, and audit-chain head.
- Migration checks require every step to be applied and the final version to
  match the current schema.

## Production Roadmap

1. Add auth, session expiry, tenant context, and RBAC before any durable write
   path.
2. Put validation, redaction, and audit on every state change so bad input and
   untracked writes fail fast.
3. Introduce append-only ledgers with idempotency keys, balance checks, and
   tamper-evident chain hashes for inventory, orders, payments, and reservation
   changes.
4. Connect CRM, store, and reservation actions to the shared ledger, audit,
   and redaction path.
5. Add backup/restore verification that replays ledger state, checks chain
   heads, and proves expected balances after restore.
6. Add security hardening: least privilege, secret handling, tamper-evident
   audit records, and retention rules.
7. Add operations: health checks, logs, metrics, admin visibility, and
   recovery evidence.
8. Expand tests last, with permission, expiry, recovery, tamper-evidence, and
   invalid-input scenarios for each lane.

## Design Notes

- Keep the shared core small: one identity contract, one validation path, one
  redaction policy, one audit format, and one ledger chain model.
- Let lane modules own business rules, but not permission policy, audit shape,
  or secret handling.
- Treat inventory and order state as ledgered facts rather than mutable ad hoc
  counters.
- Keep restore verification explicit: a restore is only good if the replayed
  balances and chain heads match the pre-backup ledger totals.
- Keep health checks read-only and fail closed when chain integrity or restore
  freshness is stale.
- Keep the current in-memory example intact until the production slice needs a
  durable store.

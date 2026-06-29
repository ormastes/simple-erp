<!-- codex-design -->
# Simple ERP Production Plan

This plan keeps the submodule practical: ship the next production ERP slice
that can prove its audit trail, redact secrets, age out sessions, restore with
parity, and expose health signals without turning into a platform project.

## Roadmap

| Step | Scope | Exit criteria |
|------|-------|---------------|
| 1. Identity hardening | auth, sessions, tenant context, RBAC, expiry | Every request resolves actor, tenant, and permission; expired sessions cannot write |
| 2. Ledger chain | append-only ledgers, idempotency keys, tamper-evident hashes | Writes are append-only; duplicate submits do not double count; each entry links to the previous one |
| 3. Redaction + audit | input validation, secret redaction, audit trail | Bad input is rejected before write paths; secrets do not appear in logs, exports, or restore evidence |
| 4. Persistence | schema versions, migrations, durable stores for users, customers, orders, reservations, inventory, audit | Data survives restart; read models rebuild from ledger, audit, snapshots, and chain history |
| 5. Recovery parity | backup/restore verification, restore drill, parity checks | A restored copy matches expected balances and chain heads and can resume normal writes safely |
| 6. Operations health | liveness/readiness, restore freshness, ledger integrity, redaction checks | Operators can tell healthy, degraded, and unsafe states from one shared health surface |
| 7. Inventory + order ledger | stock ledger, sales ledger, payments, adjustments | Every sale and stock movement is traceable from source event to final balance |
| 8. CRM + store + reservation | lead/account/contact, storefront orders, table/room/slot booking | Core business lanes share the same identity, validation, redaction, and ledger rules |
| 9. Tests | unit, integration, scenario, permission, recovery, ops | Each lane has repeatable coverage for expiry, tamper evidence, restore parity, and health behavior |

## Delivery Rules

- Keep one shared policy for auth, session expiry, validation, redaction, and audit across all lanes.
- Use append-only ledgers for stock, sales, reservation state transitions, and
  recovery verification.
- Every write path that can be retried must be idempotent.
- Balance checks happen against ledger-derived state, not ad hoc counters, and
  chain heads must stay consistent with the append history.
- Prefer explicit domain writes over hidden side effects.
- Do not add persistence or recovery flows before the identity, tenant context,
  and ledger contract are defined.
- Secret redaction is part of the production contract, not a later ops-only
  task.
- Backup and restore checks are part of the production contract, not a later
  ops-only task.

## Near-Term Priority

1. Lock auth/RBAC, session expiry, and tenant context.
2. Add the tamper-evident ledger chain with idempotency and balance checks.
3. Add validation, audit, and secret redaction on all write operations.
4. Introduce durable storage with restore parity verification and replay.
5. Add schema/migration and snapshot parity checks before broadening scope.
6. Add operational health checks before broadening scope.
7. Connect CRM, store, and reservation flows to the same transaction rules.

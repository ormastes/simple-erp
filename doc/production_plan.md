<!-- codex-design -->
# Simple ERP Production Plan

This plan keeps the submodule practical: ship the smallest production ERP slice
that can safely handle identity, transactions, and recovery without turning
into a platform project.

## Roadmap

| Step | Scope | Exit criteria |
|------|-------|---------------|
| 1. Foundation | auth, sessions, tenant context, RBAC roles | Every request resolves actor, tenant, and permission before write access |
| 2. Ledger core | append-only ledgers, idempotency keys, balance checks | Writes are append-only; duplicate submits do not double count; balances reconcile |
| 3. Validation + audit | input validation, domain invariants, audit trail | Bad input is rejected before write paths; every state change records who/what/when |
| 4. Persistence | durable stores for users, customers, orders, reservations, inventory, audit | Data survives restart; read models rebuild from ledger and audit history |
| 5. Recovery | backup/restore verification, restore drill, ledger replay checks | A restored copy matches expected balances and can resume normal writes safely |
| 6. Inventory + order ledger | stock ledger, sales ledger, payments, adjustments | Every sale and stock movement is traceable from source event to final balance |
| 7. CRM + store + reservation | lead/account/contact, storefront orders, table/room/slot booking | Core business lanes share the same identity, validation, and ledger rules |
| 8. Security + operations | least privilege, secret handling, tamper-evident audit, retention, metrics, logs | Privileged actions are restricted; operators can inspect health and recover data |
| 9. Tests | unit, integration, scenario, permission, recovery | Each lane has repeatable coverage for happy path, invalid input, and restore behavior |

## Delivery Rules

- Keep one shared policy for auth, validation, and audit across all lanes.
- Use append-only ledgers for stock, sales, reservation state transitions, and
  recovery verification.
- Every write path that can be retried must be idempotent.
- Balance checks happen against ledger-derived state, not ad hoc counters.
- Prefer explicit domain writes over hidden side effects.
- Do not add persistence or recovery flows before the identity, tenant context,
  and ledger contract are defined.
- Backup and restore checks are part of the production contract, not a later
  ops-only task.

## Near-Term Priority

1. Lock auth/RBAC, session handling, and tenant context.
2. Add the append-only ledger model with idempotency and balance checks.
3. Add validation and audit on all write operations.
4. Introduce durable storage with restore verification and ledger replay.
5. Connect CRM, store, and reservation flows to the same transaction rules.
6. Add operational checks and recovery tests before broadening scope.

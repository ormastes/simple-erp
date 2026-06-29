<!-- codex-design -->
# Simple ERP Production Plan

This plan keeps the submodule practical: ship the smallest production ERP slice
that can safely handle identity, transactions, and operations without turning
into a platform project.

## Roadmap

| Step | Scope | Exit criteria |
|------|-------|---------------|
| 1. Foundation | auth, sessions, tenant context, RBAC roles | Users can sign in and every action resolves an actor, tenant, and permission check |
| 2. Validation + audit | input validation, domain invariants, audit trail | Bad input is rejected before write paths; every state change records who/what/when |
| 3. Persistence | durable stores for users, customers, orders, reservations, inventory, audit | Data survives restart; writes are idempotent where needed; read models rebuild cleanly |
| 4. Inventory + order ledger | stock ledger, sales ledger, payments, adjustments | Every sale and stock movement is traceable from source event to final balance |
| 5. CRM + store + reservation | lead/account/contact, storefront orders, table/room/slot booking | Core business lanes share the same identity, validation, and ledger rules |
| 6. Security | least privilege, secret handling, tamper-evident audit, retention | Privileged actions are restricted; sensitive values are not logged; audit history is retained |
| 7. Operations | metrics, logs, backups, restore checks, admin tooling | Operators can inspect health, recover data, and prove the system still runs after restore |
| 8. Tests | unit, integration, scenario, permission, recovery | Each lane has repeatable coverage for happy path, invalid input, and recovery behavior |

## Delivery Rules

- Keep one shared policy for auth, validation, and audit across all lanes.
- Use append-only ledgers for stock, sales, and reservation state transitions.
- Prefer explicit domain writes over hidden side effects.
- Do not add persistence or security features before the identity and audit path
  is defined.

## Near-Term Priority

1. Lock auth/RBAC and tenant context.
2. Add validation and audit on all write operations.
3. Introduce durable storage with a simple ledger model.
4. Connect CRM, store, and reservation flows to the same transaction rules.
5. Add operational checks and recovery tests before broadening scope.

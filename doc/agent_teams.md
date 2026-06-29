<!-- codex-design -->
# Simple ERP Agent Teams

This submodule is small enough to keep ownership obvious. The point is not to
create a committee; the point is to keep each lane stable while the production
slice grows.

## Team Map

| Team | Owns | Main outputs | Review focus |
|------|------|--------------|--------------|
| Identity Team | auth, sessions, expiry, RBAC, tenant context | login flow, role policy, permission checks, session revocation | privilege boundaries, actor resolution, session invalidation |
| Core Ledger Team | validation, audit, persistence, append-only ledgers, balance checks, tamper-evident chains | domain validators, audit records, stock/order/payment writes | write ordering, idempotency, chain integrity, balance reconciliation |
| CRM Team | leads, accounts, contacts, tasks, quotes | customer records, pipeline state, follow-up actions | field validation, stage transitions, ownership rules |
| Commerce Team | store orders, inventory moves, pricing, tax | sell/return flows, stock decrement/increment, order status | stock consistency, payment state, pricing correctness |
| Reservation Team | rooms, tables, holds, deposits, no-show | booking lifecycle, capacity checks, cancellation rules | overbooking guards, hold expiry, refund/deposit handling |
| Recovery Team | backups, restore checks, ledger replay, parity verification | recovery drills, restore evidence, recovery runbooks | backup freshness, restore parity, ledger completeness |
| Security Ops Team | secret redaction, safe error output, operator-facing health policy | redaction rules, audit-safe logs, safe exports | secret leakage, unsafe diagnostics, operator exposure |
| Operations Team | metrics, logs, admin UX, health checks | health checks, dashboards, incident notes | observability, rollback, failure visibility, stale restore signals |
| QA Team | tests and scenario coverage | unit, integration, permission, recovery scenarios | missing cases, regression risk, production readiness |

## Ownership Rules

- Each write path has one primary owner and one reviewer.
- Shared concerns, especially auth, session expiry, validation, redaction,
  audit, persistence, idempotency, chain integrity, and balance checks, belong
  to the Core Ledger Team, Identity Team, and Security Ops Team and are
  consumed by the lane teams.
- Lane teams may extend their own domain records, but they do not redefine
  permission policy, audit shape, or redaction policy.
- The Recovery Team owns backup/restore verification and ledger replay checks.
- The Operations Team owns health reporting and incident visibility once the
  first durable store lands.
- The Security Ops Team owns secret-safe output and redaction policy review.

## Handoff Order

1. Identity Team defines the user, session expiry, and tenant contract.
2. Core Ledger Team defines validation, audit, idempotent writes, and ledger rules.
3. Security Ops Team defines redaction and safe operator output.
4. Lane teams implement their business flows on top of those shared rules.
5. Recovery Team proves backup and restore parity against ledger balances.
6. Operations Team adds observability and incident reporting.
7. QA Team closes the loop with scenario coverage across all lanes.

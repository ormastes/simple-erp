<!-- codex-design -->
# Simple ERP Agent Teams

This submodule is small enough to keep ownership obvious. The point is not to
create a committee; the point is to keep each lane stable while the production
slice grows.

## Team Map

| Team | Owns | Main outputs | Review focus |
|------|------|--------------|--------------|
| Identity Team | auth, sessions, RBAC, tenant context | login flow, role policy, permission checks | privilege boundaries, actor resolution, session invalidation |
| Core Ledger Team | validation, audit, persistence, ledgers | domain validators, audit records, stock/order/payment writes | write ordering, idempotency, tamper evidence |
| CRM Team | leads, accounts, contacts, tasks, quotes | customer records, pipeline state, follow-up actions | field validation, stage transitions, ownership rules |
| Commerce Team | store orders, inventory moves, pricing, tax | sell/return flows, stock decrement/increment, order status | stock consistency, payment state, pricing correctness |
| Reservation Team | rooms, tables, holds, deposits, no-show | booking lifecycle, capacity checks, cancellation rules | overbooking guards, hold expiry, refund/deposit handling |
| Operations Team | metrics, logs, backups, restore checks, admin UX | health checks, runbooks, recovery drills | observability, rollback, failure visibility |
| QA Team | tests and scenario coverage | unit, integration, permission, recovery scenarios | missing cases, regression risk, production readiness |

## Ownership Rules

- Each write path has one primary owner and one reviewer.
- Shared concerns, especially auth, validation, audit, and persistence, belong
  to the Core Ledger Team and are consumed by the lane teams.
- Lane teams may extend their own domain records, but they do not redefine
  permission policy or audit shape.
- The Operations Team owns backups, restores, and health reporting once the
  first durable store lands.

## Handoff Order

1. Identity Team defines the user and permission contract.
2. Core Ledger Team defines validation, audit, and durable write rules.
3. Lane teams implement their business flows on top of those shared rules.
4. Operations Team adds recovery and observability.
5. QA Team closes the loop with scenario coverage across all lanes.

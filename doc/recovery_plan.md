<!-- codex-design -->
# Simple ERP Recovery Plan

This plan covers the production recovery and ledger slice for the ERP example.
It is intentionally narrow: verify that the system can survive restarts, reject
duplicate writes, and prove ledger balances after restore.

## Goals

- Tenant-aware sessions must be present on every write and restore action.
- Appends to inventory, sales, payment, and reservation ledgers must be
  idempotent.
- Balance checks must derive from the ledger, not from ad hoc counters.
- A backup is only valid if a restore can replay the ledger and match expected
  balances.
- Recovery evidence must be understandable by operators and QA.

## Recovery Steps

1. Capture a backup of the durable store and ledger state.
2. Restore into a fresh target.
3. Replay ledger entries in order.
4. Check balances for inventory, open sales, paid sales, reservations, and
   other tracked totals.
5. Compare restore results to the pre-backup expected values.
6. Record the restore result and the actor that ran it.

## Responsibilities

- Identity Team: sessions, tenant context, and write authorization.
- Core Ledger Team: idempotent append-only writes and balance derivation.
- Recovery Team: backup, restore, replay, and parity verification.
- QA Team: scenario coverage for retry, restore, and duplicate-submit cases.

## Acceptance Checks

- A repeated write with the same idempotency key does not change totals twice.
- A restored database matches ledger-derived balances.
- A backup without restore evidence is not treated as production ready.
- Recovery failures stop release until the ledger parity issue is explained.

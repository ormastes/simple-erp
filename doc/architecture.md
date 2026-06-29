<!-- codex-architecture -->
# Simple ERP Submodule Architecture

This submodule starts as a small in-memory ERP example, but the production plan
is to grow it into a shared-core ERP with three business lanes and common
platform concerns.

- CRM: lead/account/contact ownership, quote approval, stage movement, and next
  action.
- Reservation: meeting room, hotel room, restaurant table, capacity, hold,
  deposit, cancel, and no-show state.
- Selling: online shop, unmanned shop, restaurant coffee/meal/bakery, auction,
  retail shop, payment state, tax, and audit note.

## Layers

- `src/catalog.spl`: seed records, workflow helpers, and CLI interface
  selection.
- Shared core: auth/RBAC, validation, audit, persistence, and ledgers.
- Domain lanes: CRM, store/commerce, and reservation rules built on the shared
  core.
- Easy interface: one operator summary for open leads, open slots, and unpaid
  work.
- Pro interface: numeric control view for pipeline, approved quotes, reservation
  slots, unpaid sales, selling channels, inventory movement, and payment audits.

## Constraints

- Stay dependency-free and in-memory until the production plan explicitly
  introduces persistence.
- Use one auth and audit policy across all lanes instead of per-feature rules.
- Reuse the parent repo restaurant/payment/database examples when the store,
  ledger, or durable storage slice grows beyond the example seed.

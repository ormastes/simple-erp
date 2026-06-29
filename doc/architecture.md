# Simple ERP Submodule Architecture

This submodule is a small in-memory ERP example with three business lanes:

- CRM: lead/account/contact ownership, quote approval, stage movement, and next
  action.
- Reservation: meeting room, hotel room, restaurant table, capacity, hold,
  deposit, cancel, and no-show state.
- Selling: online shop, unmanned shop, restaurant coffee/meal/bakery, auction,
  retail shop, payment state, tax, and audit note.

## Layers

- `src/catalog.spl`: data records, sample records, workflow helpers, and CLI
  interface selection.
- Easy interface: one operator summary for open leads, open slots, and unpaid
  work.
- Pro interface: numeric control view for pipeline, approved quotes, reservation
  slots, unpaid sales, selling channels, and payment audits.

## Constraints

- Stay dependency-free and in-memory until persistence is explicitly requested.
- Reuse the parent repo restaurant/payment/database examples when this grows
  into a web or stored-state app.

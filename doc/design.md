# Simple ERP Submodule Design

## Implemented Records

- `ErpFeature`: lane id and easy/pro descriptions.
- `CrmLead`: account, contact, stage, value, and next action.
- `CrmQuote`: lead id, amount, and approval state.
- `Reservation`: resource kind, capacity, booked seats, status, and deposit.
- `Sale`: channel, subtotal, tax, paid state, status, and audit note.

## Implemented Workflows

- CRM pipeline excludes won leads and supports stage advancement.
- Quote totals include approved quotes only.
- Reservation booking rejects over-capacity requests.
- Reservation lifecycle supports booking, hold with deposit, cancel, and
  no-show.
- Selling totals include tax and distinguish paid from unpaid work.
- Payment audit coverage counts every sample selling channel.

## Six-Hour Expansion Plan

1. Hour 1: lock the current in-memory acceptance and docs.
2. Hour 2: split CRM helpers into a lane module if growth requires it.
3. Hour 3: add reservation CRUD around the existing lifecycle helpers.
4. Hour 4: add selling order CRUD around the existing payment helpers.
5. Hour 5: build a tiny TUI/web wrapper over `render_interface`.
6. Hour 6: add persistence only if a real workflow needs it.

# ERP Server: operator guide

One process serves one company from one database file. Run a second process
with a second file and a second `--listen` port for a second company; they
share nothing. A file can be used by one process at a time: stop the server
before `check` or `passwd`.

## Install

```bash
SIMPLE_HOME=/path/to/simple sh scripts/build-server.shs /opt/erp/erp-server
ERP_PASSWORD='choose a long one' /opt/erp/erp-server init --db /var/lib/erp/company.db --company "My Company" --currency USD
/opt/erp/erp-server serve --db /var/lib/erp/company.db
```

`SIMPLE_HOME` must be at or after commit `e2552bef568` of `ormastes/simple`
(branch `release/1.0.0`); older libraries cannot reopen the books.

`serve` listens on `127.0.0.1:8080` (`--listen` changes it) and speaks plain
HTTP. For access from other machines put a TLS-terminating reverse proxy in
front, on the same host, and add `--behind-https`; this marks the session
cookie `Secure`. Without that flag the server refuses any address other than
loopback. The proxy must append the client address to `X-Forwarded-For`;
sign-in limits use it.

Run the server under a service manager that restarts it. `/etc/systemd/system/erp.service`:

```ini
[Unit]
StartLimitIntervalSec=0

[Service]
User=erp
UMask=0077
ExecStart=/opt/erp/erp-server serve --db /var/lib/erp/company.db --behind-https
Restart=always
RestartSec=2
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

A proxy that waits while the server restarts, here Caddy (`/etc/caddy/Caddyfile`):

```
erp.example.com {
    reverse_proxy 127.0.0.1:8080 {
        lb_try_duration 20s
    }
}
```

**The restarts are part of normal operation.** Native Simple programs do not
give memory back, so at 1024 MB (`--restart-at MB`) the server finishes the
current request, exits and is started again. Sign-ins, forms and sign-in
limits survive, and a commit is on disk before the user sees it succeed.
A form sent in the last moment before a restart may show a proxy error; go
back and send it again, it is recorded once.
`/healthz` answers 503 when the database refuses writes; restart the server
then.

## Upgrade

Stop the server, replace the program, start it. A version 1 company file is
upgraded the first time the new program opens it, also by `check`; the old
file stays beside it as `company.db.before-v2`. An older server refuses an
upgraded file: to go back, move the database file and its `.wal` file aside and
put that copy in place, which loses what was entered since.

## First day

1. Settings: company details and UTC offset (it decides what "today" is), then
   one user per person.
2. Items: SKU, sale price, tax rate. Enter opening stock with a stock count;
   until an item is first bought or sold, its counts go to Owner Equity.
3. Contacts: customers and suppliers.
4. Unpaid invoices and bills from the old system: enter each with its open
   amount on a description-only line, then move the totals out of this year's
   result with a journal entry between 400 or 510 and 300.
5. Journal: opening bank balance and equity (accounts 105 and 300).

| Role | May |
|---|---|
| admin | everything, including users, settings and backup |
| accountant | all documents, payments, credits, voids, journal, reports, period close, audit trail |
| sales | contacts, quotes, invoices, customer payments |
| warehouse | contacts, items, bills, stock counts |
| viewer | read everything, including reports |

## Rules the server keeps

- Every document posts one balanced journal entry in the same transaction as
  its stock movement and audit row. Nothing posted is edited; a void posts a
  reversal.
- Money is whole cents and quantities are thousandths. Tax is rounded per line.
- Stock cannot go negative. Issues are costed at moving average.
- A form submitted twice is recorded once.
- A bill line that is not stock is posted to the account chosen on the line:
  an expense, or an asset such as equipment. A price credit goes to the same one.
- A credit note takes back part of an invoice or bill line, optionally with
  the goods. It reduces what is still owed; what was already paid is refunded
  from Cash or Bank.
- A stock count is compared with today's quantity, so it cannot be dated before
  the item's last movement, nor a sale or bill before the item's last count.
- Documents keep the contact's name and address from the day they were made.
- After "Close books" nothing can be dated on or before that day. A close
  cannot be undone.
- Ten failed sign-ins from one address (IPv6: one /64 network) block
  that address for up to 15 minutes. Accounts are never locked, so choose long
  passwords.

## Bank reconciliation

Under Bank, tick the lines that appear on the bank statement (or choose "All up
to the statement date, except the ticked ones" and tick what is missing on it), enter its date and closing balance. The server accepts
it only when the previous statement plus these lines give that balance to the
cent, and otherwise names the difference. The page lists the
newest 500 open lines up to the chosen date. The last reconciliation can be undone.
Bank charges and interest are entered in the Journal first. Reconciling changes
no ledger entry, so it also works in a closed period. A new company starts from zero: reconcile the
opening balance entry with the first statement. Cash works the same way.

## Import from a PC bang venue server

[simple-pcbang](https://github.com/ormastes/simple-pcbang) leaves one JSON file
per bill line, payment, purchase and shift end. Stop `serve` first (the company
file has one owner at a time), then:

```bash
erp-server import-pcbang --db FILE --site gangnam --spool /srv/pcbang/spool
```

- The company must keep its books in `KRW`. Give each venue its own `--site`.
- Each file is posted once, however often you run the import. Files stay as they
  are. A file that cannot be booked is named, the others are posted, and the
  command ends with 1.
- The first run adds the accounts 115 open bills, 116 card sales not yet paid
  out, 215 purchases not yet paid, 401 play time, 402 food, 403 bill
  adjustments and 540 cash over and short. It stops if you use one of these
  numbers for something else.
- Sales are booked as charged, VAT included. Purchases go to 510. Ask your
  accountant for the VAT entry, and post card payouts and supplier payments as
  journal entries against 116 and 215.

## Backup, restore, check

The first request of each day writes a copy to `<database>.backups/`
(`--backups` changes the directory). Settings has a "Back up now" button. A
second process then opens and checks the copy while people keep working;
Settings shows the date once that has succeeded. Copy that directory to another machine; the server does
not delete old copies. A failed backup is shown on the Home page.

To restore: stop the server, move the database file and its `.wal` file
aside, copy a backup into place, then run `erp-server check --db FILE`. It
prints `books tie out` when every entry balances, receivables, payables,
stock, daily totals and bank statements agree with the ledger, and the audit trail is intact.

A forgotten password: stop the server, then
`ERP_PASSWORD='new one' erp-server passwd --db FILE --user NAME`.

## Limits

- One currency per company. No payroll, bank import, e-mail or PDF export
  (print an invoice from the browser).
- A sale may be dated before the purchase that supplied it.
- Tax is a rate per line and a ledger account (210 collected, 130 paid). Check
  the invoice layout and reports against your local rules.
- Requests are handled one at a time; while one runs, everyone else waits.
  Measured with the native server, 10,000 invoices and 10,000 payments, on a
  busy 14-core ARM machine (load 20 to 26):

  | Home | Sales list | Reports | Account ledger | Reconcile 10,000 lines | Books check |
  |---|---|---|---|---|---|
  | 4-9 ms | 7-12 ms | 3-5 ms | 150 ms | about 1 s | 1.3 s |

  Larger books were not tested. At this size everyone waits 4 to 6 s (once
  10 s) while the daily backup is copied; checking the copy runs beside normal
  work. A restart takes at least 5 s, the upgrade from version 1 about 8 s.
- Memory: 10,000 invoices need about 840 MB just to be open. If the books need
  more than half of `--restart-at`, the server uses twice what they need
  instead. Checking a backup briefly needs about as much again. Plan 4 GB of
  RAM, and with large books raise `--restart-at` (2048 or more) for fewer
  restarts: at this size a Home view leaves about 4 MB behind, a ledger 14 MB,
  the reconciliation page 41 MB, "Check the books" 107 MB.
- The audit trail detects edits; it does not stop someone who can write to the
  database file from rebuilding the whole chain. Protect the file and keep
  backups elsewhere.

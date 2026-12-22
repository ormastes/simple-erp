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

`SIMPLE_HOME` must be at or after commit `e70a63ab27c` of `ormastes/simple`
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

## Backup, restore, check

The first request of each day writes a verified copy to
`<database>.backups/` (`--backups` changes the directory). Settings has a
"Back up now" button. Copy that directory to another machine; the server does
not delete old copies. A failed backup is shown on the Home page.

To restore: stop the server, move the database file and its `.wal` file
aside, copy a backup into place, then run `erp-server check --db FILE`. It
prints `books tie out` when every entry balances, receivables, payables and
stock agree with the ledger, and the audit trail is intact.

A forgotten password: stop the server, then
`ERP_PASSWORD='new one' erp-server passwd --db FILE --user NAME`.

## Limits

- One currency per company. No payroll, bank import, e-mail or PDF export
  (print an invoice from the browser).
- Bills for services post to 510 Operating Expense; move them to another
  account with a journal entry. No bank reconciliation.
- A sale may be dated before the purchase that supplied it.
- Tax is a rate per line and a ledger account (210 collected, 130 paid). Check
  the invoice layout and reports against your local rules.
- Requests are handled one at a time; while one runs, everyone else waits.
  Measured with the native server on a busy 14-core ARM machine:

  | Books | Post | Home | Reports | Account ledger |
  |---|---|---|---|---|
  | 2,000 invoices, 2,000 payments | 3 ms | 70 ms | 101 ms | 158 ms |
  | 10,000 invoices, 10,000 payments | 11 ms | 343 ms | 549 ms | 1.0 s |

  Larger books were not tested. With 10,000 invoices the daily backup takes
  7 s and an automatic restart 7 to 9 s.
- Memory: 10,000 invoices need about 800 MB just to be open. If the books need
  more than half of `--restart-at`, the server uses twice what they need
  instead. A backup briefly adds about 1 GB. Plan 4 GB of RAM, and with large
  books raise `--restart-at` (2048 or more) for fewer restarts: at this size
  a Home view leaves about 11 MB behind, Reports 55 MB, a large ledger 100 MB.
- The audit trail detects edits; it does not stop someone who can write to the
  database file from rebuilding the whole chain. Protect the file and keep
  backups elsewhere.

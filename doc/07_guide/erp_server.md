# ERP Server: operator guide

One process serves one company from one database file. Run a second process
with a second file for a second company; they share nothing.

## Install

```bash
SIMPLE_HOME=/path/to/simple sh scripts/build-server.shs /opt/erp/erp-server
ERP_PASSWORD='choose a long one' /opt/erp/erp-server init --db /var/lib/erp/company.db --company "My Company" --currency USD
/opt/erp/erp-server serve --db /var/lib/erp/company.db
```

`serve` listens on `127.0.0.1:8080` (`--listen` changes it) and speaks plain
HTTP. For access from other machines put a TLS-terminating reverse proxy in
front, on the same host, and add `--behind-https`; this marks the session
cookie `Secure`. Without that flag the server refuses any address other than
loopback. Let the service manager restart the process on failure: a commit is
on disk before the user sees it succeed.

## First day

1. Settings: company details, then one user per person.
2. Items: SKU, sale price, tax rate. Enter opening stock with a stock count.
3. Contacts: customers and suppliers.
4. Journal: opening bank balance and equity (accounts 105 and 300).

| Role | May |
|---|---|
| admin | everything, including users, settings and backup |
| accountant | all documents, payments, voids, journal, period close, audit trail |
| sales | contacts, quotes, invoices, payments |
| warehouse | contacts, items, bills, stock counts |
| viewer | read only |

## Rules the server keeps

- Every document posts one balanced journal entry in the same transaction as
  its stock movement and audit row. Nothing posted is edited; a void posts a
  reversal.
- Money is whole cents and quantities are thousandths. Tax is rounded per line.
- Stock cannot go negative. Issues are costed at moving average.
- A form submitted twice is recorded once.
- After "Close books" nothing can be dated on or before that day. A close
  cannot be undone.
- Five failed sign-ins lock an account for 15 minutes.

## Backup, restore, check

The first request of each day writes a verified copy to
`<database>.backups/` (`--backups` changes the directory). Settings has a
"Back up now" button. Copy that directory to another machine; the server does
not delete old copies.

To restore: stop the server, move the database file and its `.wal` file
aside, copy a backup into place, then run `erp-server check --db FILE`. It
prints `books tie out` when every entry balances, receivables, payables and
stock agree with the ledger, and the audit trail is intact.

A forgotten password: stop the server, then
`ERP_PASSWORD='new one' erp-server passwd --db FILE --user NAME`.

## Limits

- One currency per company. No payroll, bank import, e-mail or PDF export
  (print an invoice from the browser).
- No partial credit note: void the payment and the invoice, then reissue.
- Tax is a rate per line and a ledger account (210 collected, 130 paid). Check
  the invoice layout and reports against your local rules.
- Requests are handled one at a time.
- The audit trail detects edits; it does not stop someone who can write to the
  database file from rebuilding the whole chain. Protect the file and keep
  backups elsewhere.

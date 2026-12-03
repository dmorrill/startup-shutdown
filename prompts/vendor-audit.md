# Vendor audit prompt

```
Build our vendor inventory using templates/vendor-inventory.csv.

Sources, for the last 12 months: card statements, bank statements and direct debits,
payment processor debits, receipts in every company mailbox (including departed people's),
and the accounting system. Note the last date the accounting system's bank and card feeds
updated; if a feed is stale, rely on statements and receipts instead.

For each vendor: what it does, how it bills (flat monthly, per seat, yearly, or by usage),
monthly cost, next renewal date, who owns the login, what depends on it, and your
recommendation: cancel now, cancel the day customer data is deleted, or keep until the
wind-down is done.

List separately: every usage-billed service, every renewal before year end, every yearly
plan, add-ons and extra seats billed apart from the main plan, and anything that looks like
a personal subscription on a company card.

Sort by monthly cost, largest first. Flag anything billed to a departed person's account.
Check sent mail for cancellations already requested. Do not cancel anything.
```

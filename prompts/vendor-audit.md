# Vendor audit prompt

```
Build our vendor inventory using templates/vendor-inventory.csv.

Sources: card statements, bank statements, receipts in email, and the accounting system,
for the last 12 months.

For each vendor: what it does, monthly cost, renewal date, who owns the login, what depends
on it, and your recommendation (cut now, cut on <DATE>, keep to the end).

Sort by monthly cost, largest first. Flag anything billed to a departed person's account.
Do not cancel anything.
```

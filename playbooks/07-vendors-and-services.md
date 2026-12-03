# 7. Vendors and services

## Goal
Every paid service is cut or moved, nothing renews unexpectedly, and nothing you need later is lost.

## Before you start
- Statements and receipts for the last 12 months.

## Steps
1. **Agent:** build the inventory with [templates/vendor-inventory.csv](../templates/vendor-inventory.csv) from card statements, receipts and accounting: what it does, monthly cost, renewal date, who owns the login, what depends on it, keep or cut. Prompt: [prompts/vendor-audit.md](../prompts/vendor-audit.md).
2. **Founder:** cut the biggest costs first, then whatever nothing depends on.
3. **Founder:** keep until the end: accounting, payroll, email, password manager, cloud drive. Close outside services first, and keep a locked core of the product (database, file storage, email sending, payments) running until data copies and deletion are done.
4. **Agent:** draft one handoff request to anyone who departed and still owns logins or billing.
5. **Agent:** before each cancellation, list what to export: receipts, records, data.
6. **Founder:** remove saved cards from vendors, then close company cards.

## Done when
Every row in the inventory is marked cancelled or kept until a named date.

## Records to keep
- The inventory.
- Each cancellation confirmation.

## What went wrong for us
- Many accounts sat under a co-founder's or ex-employee's login. Ask for all of them in one request, early.
- The biggest costs were forgotten ones: CI overage, a legacy cloud account, a platform minimum fee.

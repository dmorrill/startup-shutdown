# The critical path

The order that worked. Steps on the same line of the "Can run alongside" column can happen in parallel.

| # | Step | Waits on | Can run alongside | Who |
|---|---|---|---|---|
| 1 | Board decides to dissolve, approves any asset sale, the plan of distribution, ending benefit plans, and who may act | Decision on path | Gathering documents | Founder, **Professional check** |
| 2 | Stockholders approve. Investors get a personal email before any envelope | 1 | Vendor inventory | Founder, Agent drafts |
| 3 | Asset or IP sale signed, if there is one | 1 | 2 | Founder, **Professional check** |
| 4 | Customers told; sign-ups stop; refunds; data-copy window; deletion date announced | 1 (and 3, if the product is sold) | 5, 6 | Founder sends, Agent drafts, build session |
| 5 | Vendors cut, biggest costs and least depended on first | Inventory | 4, 6 | Founder approves each, Agent prepares |
| 6 | Final payroll; benefit plans ended | 1 | 4, 5 | Founder, provider |
| 7 | Customer data deleted on the announced date, including vendor copies | 4 and the data-copy window | 8 | Founder approves |
| 8 | Asset sale paid and closed | 3 | 7 | Founder |
| 9 | State annual report and franchise tax brought current; certificate of dissolution filed | 1, 2 | 10 | Founder, **Professional check** |
| 10 | Known debts paid; reserve held back | Final costs known | 9 | Founder, **Professional check** |
| 11 | Investor tax forms collected; banker told; distributions paid | 10, tax forms | | Founder |
| 12 | Payment processor closed; bank account closed last | Refunds cleared, 11 | | Founder |
| 13 | Final federal and state returns; investor tax forms issued; state withdrawals; tax ID closed | Year end | | Accountant, **Professional check** |

## Dates to set early

- `<LAST_DAY_OF_SERVICE>`
- `<DATA_REQUEST_DEADLINE>`
- `<DATA_DELETION_DATE>`
- `<LAST_PAY_DATE>`
- `<DISSOLUTION_FILING_DATE>`
- `<VENDOR_CUTOFF_DATE>` (every usage-billed or auto-renewing service cancelled, capped or moved by this date)
- `<DISTRIBUTION_DATE>`
- `<RESERVE_PAYOUT_DATE>` (an internal target only. Tell investors it comes after the final bills, not a date)

## A 30-day version, starting December 1

This is roughly how a small company with agents did the work it controlled. Days are approximate. The tail (the state's certificate, the slowest bill, the last payout) ran past day 30; see [03-why-it-takes-longer.md](./03-why-it-takes-longer.md).

| When | What happens |
|---|---|
| Days 1 to 3 | Board decides. Investors get a personal email. Stockholder consents go out. Asset sale signed, if any. Vendor inventory built. Dissolution filed with the state. |
| Days 3 to 5 | Customers told; one last day of service for everyone; sign-ups stop the next day. Refunds to paying customers. Investor tax-form envelopes go out with a due date. Outside services that nothing depends on are cancelled. |
| Days 5 to 10 | The product is taken down to a download-or-delete page. Final payroll run. Payment processor drawn to zero and its records exported. Company cards paid in full. |
| Day 10 | Customer data deleted, including vendor copies. The remaining infrastructure is cancelled or moved the same day. |
| Days 10 to 12 | Distribution wires, after every tax form is in and the banker is told. |
| Days 12 to 28 | Final card bill paid and cards closed. Payroll provider and retirement plan closed. Remaining state withdrawals. Books closed for the year. |
| Days 28 to 30 | Reserve paid out once the last bills are known. Processor and the paying bank account closed after the last debits clear. In our case, late bills pushed this into the next year. |

After year end: final returns, 1099-DIVs and the letter closing the tax ID.

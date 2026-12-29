# Why a shutdown takes longer than planned

The work you control can be done in about a month. The last steps can't: the state's queue, the bank's reviews, the slowest bill and the year end decide when you actually finish. Plan that tail on its own, and don't promise anyone a date that depends on it.

The ranges on this page are one small company's experience, not a rule.

## What waits on what

Each arrow means "can't finish until". The dotted arrow is a charge that keeps a card open.

```mermaid
flowchart TD
  A[Board and stockholders approve] --> B[Dissolution filed with the state]
  B --> C[Stamped certificate arrives]
  C --> D[Withdraw from other states]
  C --> E[Certificate copies to investors and fund administrators]
  C --> F[Final notices to holders]
  A --> G[Vendors cut, payroll ended, retirement plan ended]
  G --> H[Last bills arrive]
  H --> I[Final card bill paid, card closed]
  B -. state fee charged when the filing is processed .-> I
  I --> J[Leftover cash paid out]
  J --> K[Bank account closed]
  J --> L[Investor tax forms for each year with a payout]
  K --> M[Books closed and exported]
  D --> N[Final returns, tax ID closed]
  L --> N
  M --> N
```

The longest chain usually runs through the last bill, not through the filing. A single late notice from a payroll or benefits provider can hold up the card, the payout, the bank and the books.

## A realistic timeline by phase

| Phase | What happens | How long it took us |
|---|---|---|
| Work you control | Approvals, notices, vendor cuts, final payroll, data deletion | About two weeks |
| First distribution | Tax forms collected, wires sent and verified | A few days for most wires; nearly three weeks for one wire that the bank held and cancelled twice |
| Last bills | Retirement plan, payroll tax notices, final usage charges, renewals | Several weeks after the work you control was done |
| State's queue | The stamped certificate after the filing took effect | Not back after nearly four weeks |
| Final payout | Leftover cash, after the last bill | Moved into the next year |
| Year end | Investor tax forms, final returns, closing the tax ID | Months, by the filing calendar |

## Where the time goes

### The state's queue
- **Filing sets the effective date, but the stamped certificate can come weeks later.** Delaware says regular processing time "varies based upon the volume of items received" ([FAQ](https://corp.delaware.gov/faqs/)).
- **Other steps wait for the certificate:** withdrawing from other states, some investors' and fund administrators' records, and the final notices to holders.
- **Expedited service is the lever you have.** Delaware sells same-day, next-day, two-hour and one-hour service for corporate filings, on top of the filing fee ([expedited services](https://corp.delaware.gov/expserv/)). It speeds up processing, not the steps around it. Decide at filing time whether it is worth it.
- **Franchise taxes and annual reports must be paid first.** Delaware won't dissolve a corporation until they are ([Title 8, § 277](https://delcode.delaware.gov/title8/c001/sc10/index.shtml)). Taxes keep accruing until a filing ends the corporation ([FAQ](https://corp.delaware.gov/faqs/)).

### Addresses
- **The certificate and government mail go to the addresses on file.** Fix every address before you file, not after, or ask the state in writing where to send the certificate.
- **Old mailboxes are hard to forward from.** A mailbox store or a box someone else rented has to forward the mail itself, and a virtual mailbox may need paperwork before it can receive anything. See [playbook 11](../playbooks/11-dissolution-and-state-filings.md).

### The bank
- **Banks hold and sometimes cancel first-time wires to new recipients** after a security review. Each try can cost days, and a cancelled wire has to be sent again.
- **Callbacks, holidays and slow replies add days.** Leave slack between the wire day and any date you have given a recipient, and tell recipients a wire may take longer the first time. See [playbook 9](../playbooks/09-banking-and-payments.md).

### The slowest bill
- **The leftover cash waits on the slowest bill, not the average one.**
- **The slow bills we met:**
  - ending the retirement plan: testing, distributions, a final filing, and fees until the plan is empty;
  - payroll tax notices that arrive weeks after the last payroll, including penalties when the payroll provider filed on the wrong schedule;
  - state tax accounts left over from former employees in other states;
  - final usage charges and annual renewals that bill partway through the shutdown.
- **Don't promise investors a date for the last payout.** Say it comes "after the final bills". Moving a promised date means another round of emails to every holder.

### Closing order
- **Keep one payment card open for the last charges,** including the state's filing fee, which may be charged only when the filing is processed.
- **Close in this order:** card, then the leftover payout, then the bank account, then the books. Each step needs the one before it to be final.

### Crossing the year end
- **Each year with a payout needs its own investor tax forms.** A last payout in the new year means a second set (**Professional check**).
- **A short final tax return may follow.** Form 966 asks for the "last month, day, and year of final tax year" on line 7a, and is due within 30 days after the plan is adopted ([Form 966](https://www.irs.gov/pub/irs-pdf/f966.pdf)). Set that date to allow for the slowest item. If the plan changes, another Form 966 is due within 30 days of the change (**Professional check**).

### Software and accounts
- **Export before you close,** and check what an export leaves out. See [the bookkeeping checklist](../checklists/before-cancelling-the-bookkeeping-tool.md).
- **Renewals bill partway through.** Find each service's next billing date before you set a deadline for closing it.
- **Logins tied to people who have left** need a handoff request, and that waits on them.

### Investor communication
- **It continues to the end:** a status update when the tail runs long, a copy of the certificate, tax forms, and the final payout notice. Budget an email for each. See [templates/investor-email-sequence.md](../templates/investor-email-sequence.md).

## Sources

Opened on the day this page was written:
- [Delaware Division of Corporations, Frequently Asked Questions](https://corp.delaware.gov/faqs/)
- [Delaware Division of Corporations, Expedited Services](https://corp.delaware.gov/expserv/)
- [Delaware Code, Title 8, Chapter 1, Subchapter X (§§ 275 to 278)](https://delcode.delaware.gov/title8/c001/sc10/index.shtml)
- [IRS Form 966, Corporate Dissolution or Liquidation](https://www.irs.gov/pub/irs-pdf/f966.pdf)

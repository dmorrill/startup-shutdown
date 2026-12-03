# Lessons learned

General lessons from a real shutdown. Each phase's playbook has its own "What went wrong for us" section; the ones here apply across phases.

## Approvals and signing

- **Email investors yourself before their signature envelopes arrive.** A surprise envelope reads badly.
- **Type every date in an envelope as fixed text.** A date that fills in later, or is left blank, can force a resend to everyone.
- **Settle who the buyer is before drafting a sale agreement** (the founder personally or a new company). Changing it means new copies and new signatures, and every superseded copy has to be voided.

## Money

- **Don't share estimated figures outside the company** until everything is final.
- **Collect investor tax forms (W-9 or W-8) before wiring anything.**
- **Tell your banker before large outgoing wires,** or they may be held.
- **Close the bank account last,** after any refund or chargeback can no longer pull money from it.
- **The largest costs are often forgotten ones:** CI overage, a legacy cloud account, a platform minimum fee.

## Customers

- **Cancelling a subscription can cut off a customer's access immediately.** Refund instead, then cancel after access ends.
- **Only paying customers need to hear about refunds.** Everyone else gets a plain closing note.
- **Payment processors may want a separate approval for each refund.** Plan the time, and check the refund list rather than trusting the approval screen.
- **Send the customer notice before downgrading the email service,** or a free plan's daily cap will throttle it.

## Product

- **The product sends far more automatic emails than you think.** Switching them off is a code change, not just cancelling the email vendor. Keep sign-in and security emails until the very end.
- **Deleting database rows doesn't delete the data.** List every other copy too: storage buckets, search indexes, email contact lists, error logs and backups.
- **Before you move or repoint a domain,** check which address the links you've already emailed to users point to.

## Vendors and people

- **Close outside services first, and keep a locked core running** (database, file storage, email, payments) until customers' data copies and the deletion are done.
- **Many vendor accounts sit under a co-founder's or ex-employee's login.** Send one handoff request covering all of them, early.
- **A last payroll period that runs past the last day of work causes trouble.** Set the last pay date first.

## Records

- **Write down every completed step the day it happens.** Rebuilding the record later is slow and error prone.

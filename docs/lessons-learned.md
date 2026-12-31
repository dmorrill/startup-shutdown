# Lessons learned

General lessons from a real shutdown. Each phase's playbook has its own "What went wrong for us" section; the ones here apply across phases.

## Set these up long before you shut down

These are habits a company can start on its first day. Each one made the shutdown faster where we had it, and slower where we didn't.

- **Keep every login in one company password manager,** with shared vaults, not in anyone's head or personal browser. At shutdown you need every account, including ones a co-founder or ex-employee opened, and you need to move the ones you keep into a personal vault before cancelling the company one.
- **Never delete company email.** Receipts, renewal notices, tax letters and old vendor threads were how we found forgotten subscriptions, proved what was paid, and answered state notices. Archive instead, and save a departing person's mailbox before removing them.
- **Keep a named contact at your bank** while the balance is still high. When a balance drops, the account can lose its assigned banker, and a heads-up to a former banker reaches nobody.
- **Keep every record in one shared drive** the company owns: board consents, contracts, tax returns, filings, statements and confirmations. Anything in a personal folder or an ex-employee's account had to be chased.
- **Treat government work as the critical path.** State and federal filings, tax accounts, clearances and notices have fixed deadlines, set forms and slow replies, and you can't speed them up. List every one at the start (every state you registered in, for tax, payroll or as a foreign corporation), start the slowest first, and expect them, not the vendors or the product, to decide when you finish.

## Timing

- **Investors often want the company finished before December 31,** so they can take the loss in that tax year. About 30 days is realistic for the work a small company with agents controls. See [docs/00-start-here.md](./00-start-here.md).
- **The tail takes longer than the work.** The state's certificate, bank reviews, the slowest bill and the year end set when you finish. See [docs/03-why-it-takes-longer.md](./03-why-it-takes-longer.md).
- **Don't promise a date for the last payout.** Say "after the final bills". A moved date means another email to every holder.
- **Every bill that can arrive after the payout is money you must hold back.** Cancel or cap usage-billed and auto-renewing services early, and the reserve can be small and paid out before year end.
- **State offices slow down in December.** File the dissolution early in the month.
- **Expect a final settlement in January.** Services billed in arrears post after December 31. Keep one card open for them and plan the last payout from the reserve after they land.
- **Mail IRS forms by the Postal Service or a designated private delivery service** near a deadline, and keep the dated receipt. Ground services don't count.
- **Send stockholders who didn't sign the consent their notice promptly,** and check that any certificate you sign only certifies notices actually sent.
- **When a promised date slips, send one general update to all holders in Bcc,** with no estimated amounts.
- **Fix every address before you file the dissolution.** The stamped certificate and government mail go to the addresses on file.
- **Assume the dissolution slips into the new year.** Keep a reserve for late bills and plan one final settlement, rather than promising everything closes by December 31.
- **Final returns can't be filed in December.** Draft them from year-to-date books and pick e-file software before January.
- **Holidays empty the last two weeks of December.** Do anything that needs a founder at a desk before then.

## Approvals and signing

- **Email investors yourself before their signature envelopes arrive.** A surprise envelope reads badly.
- **Make sure you can read every field the signer fills in.** An account number stored masked meant confirming every holder's details again by phone.
- **Type every date in an envelope as fixed text.** A date that fills in later, or is left blank, can force a resend to everyone.
- **Put a fillable tax form inside the signature envelope** instead of asking investors to upload one. Collect wire details in the same envelope.
- **Expect some funds to mail a signed paper packet anyway,** whatever the envelope offers. Watch the mail and the mailbox service, and log paper forms in the tracker like any other.
- **Unopened envelopes are often in spam.** A short email naming the subject line fixes it; a reminder resends without using up the envelope allowance.
- **Settle who the buyer is before drafting a sale agreement** (the founder personally or a new company). Changing it means new copies and new signatures, and every superseded copy has to be voided.

## Money

- **Don't share estimated figures outside the company** until everything is final.
- **Collect investor tax forms (W-9 or W-8) before wiring anything.** Hold the wire for anyone missing one, and keep a running list.
- **Tell your banker before large outgoing wires,** or they may be held.
- **Banks may call to confirm each wire before it goes out.** Book those callbacks early, and be reachable at the number the bank has on file on the day the wires go.
- **Clear the whole day the wires go out,** and stay near your phone. Expect back and forth with the bank all day.
- **Ask for the per-wire limit too,** not only the daily limit, and which login has the higher limit. Adding a new recipient may need a code from the bank.
- **A "wire sent" alert is not proof the wire was released.** The fraud team may still hold it until a call. Confirm to the recipient only once it is released.
- **Move savings into the sending account before wire day.** A transfer from another bank may need a second approver.
- **Set up each fund as its own recipient,** and check name and amount before each send when an investor has several similar fund names.
- **Close the bank account last,** after any refund or chargeback can no longer pull money from it.
- **The largest costs are often forgotten ones:** CI overage, a legacy cloud account, a platform minimum fee.
- **Pay company cards in full early,** so the reserve is based on real numbers, then take one final bill after the vendor cuts.
- **Refunds can exceed the processor balance;** the processor then debits the bank account. Keep it open until that clears.

## Customers

- **Cancelling a subscription can cut off a customer's access immediately.** Refund instead, then cancel after access ends.
- **Only paying customers need to hear about refunds.** Everyone else gets a plain closing note.
- **Payment processors may want a separate approval for each refund.** Plan the time, and check the refund list rather than trusting the approval screen.
- **Send the customer notice before downgrading the email service,** or a free plan's daily cap will throttle it.

## Product

- **The product sends far more automatic emails than you think.** Switching them off is a code change, not just cancelling the email vendor. Keep sign-in and security emails until the very end.
- **Deleting database rows doesn't delete the data.** List every other copy too: storage buckets, search indexes, email contact lists, error logs and backups.
- **Before you move or repoint a domain,** check which address the links you've already emailed to users point to.
- **Test the data export on your own account before the window opens,** then delete your own account the same way a customer would.
- **Keep the "your download is ready" email working** even when every other message is off, or downloads fail silently.
- **Test every way to sign up after closing sign-ups.** A switch that only reached a development branch does nothing in production.
- **Build the lockout with an exempt list that fails closed,** or the founder's own app breaks too.
- **Build deletion as a held job** with a dry run, a hard-coded keep list and a second session's review. The first version had a hole.
- **Price the scale-down from the real bills.** The biggest lines were automated code review and the database, not the parts anyone expected.
- **If the founder keeps the product,** settle the buyer and the clean break early, and move every account before closing the company's. See [playbook 13](../playbooks/13-founder-keeps-the-product.md).

## Vendors and people

- **Close outside services first, and keep a locked core running** (database, file storage, email, payments) until customers' data copies and the deletion are done.
- **Many vendor accounts sit under a co-founder's or ex-employee's login.** Send one handoff request covering all of them, early.
- **A last payroll period that runs past the last day of work causes trouble.** Set the last pay date first.
- **Check whether a cancellation was already sent** before sending another.
- **Add-ons and extra seats can keep billing** after the main plan is cancelled, and deleting a user does not always stop their seat charge.
- **Keep the email and document workspace** as the records home, and save a user's mail before deleting them.

- **App store subscriptions on work accounts hide on the card as the app store.** Find and move them before the cards close, or they fail without warning.
- **Compare each state's withholding schedule with the payroll tool's** before payroll shuts down. A state can move you to a more frequent schedule while the tool keeps paying on the old one.
- **Check each state's own tax site for failed filings from earlier years** before the final payout.
- **A state account closing service closes accounts; it doesn't settle past-due tax.** Get its list of accounts and dates, and close what it leaves out.
- **Check domain renewal dates before closing company cards.**
- **Before closing the payroll tool early,** get in writing which year-end filings it still makes, and check every state and local tax account yourself. An add-on that closes state payroll accounts may cover only some states.
- **Move the logins you still need into your personal password manager** before cancelling the company one.
- **When the founder is the last employee,** end their own employment in the payroll tool like anyone else's, and keep the tool open for the year-end W-2s.
- **Move or cancel the card on every service before the company card closes.** A failed payment can suspend an account you still need.

## Records

- **Look up the bookkeeping tool's next billing date before you set a deadline for closing it.** Ours billed a few days before month end. Work back from that date.
- **A full data export from the bookkeeping tool isn't everything.** Receipts, reconciliation reports and the audit log are separate downloads. Make a trial export early. See [the checklist](../checklists/before-cancelling-the-bookkeeping-tool.md).
- **List every address the company has used and who runs each one.** The Postal Service can't change the address for a mailbox store. The store has to forward the mail, so set that up before you close the box.
- **Write down every completed step the day it happens.** Rebuilding the record later is slow and error prone.
- **Log every decision in one issue tracker outside the agent tool.** If you lose access to the agent, its chats and memory go with it. The tracker is the single source of truth.

## Working with agents

- **Plan for agent usage limits.** Running out of usage partway through a task stalled steps that had deadlines. Know your plan's limits, keep spare capacity for the busy weeks, and do the deadline-bound steps first.

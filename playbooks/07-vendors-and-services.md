# 7. Vendors and services

## Goal
Every paid service is cut or moved, nothing renews or bills by usage after the payout, and nothing you need later is lost.

This is one of the most important playbooks. Every bill that can still arrive after the investors are paid is money you have to hold back, and the reserve you hold back is money that cannot go out before year end. The faster vendors are cut, the smaller the reserve.

## Before you start
- Card statements, bank statements and receipts for the last 12 months.
- Admin access to the email account that receives receipts.

## Steps

### Find every vendor
1. **Agent:** build the inventory with [templates/vendor-inventory.csv](../templates/vendor-inventory.csv). Prompt: [prompts/vendor-audit.md](../prompts/vendor-audit.md). Combine at least four sources, because each one misses something:
   - card and bank statements (the accounting tool's bank feed can stop updating weeks before you notice, so check its last date);
   - receipts in every company mailbox, including departed people's;
   - payment processor debits and bank direct debits (small services billed straight to the bank account rarely send receipts);
   - the accounting tool's vendor list, and a year of history for anything billed yearly.
2. **Agent:** for each row, record how it bills: flat monthly, per seat, yearly, or by usage. Record the next renewal date and the login that owns it.
3. **Agent:** flag personal subscriptions that ended up on a company card. They are the founder's to move or cancel, not the company's.
4. **Founder:** check the subscriptions billed through an app store on every work account: the work phone's app store account, the developer account, and any shared team account. These charges show on the card as the app store, not as the app, so they hide inside the statement. List each one and decide: cancel, or move it to a personal account and a personal card before the company cards close.

### Sort into three groups
5. **Agent:** propose a group for each row:
   - **Cancel now:** nothing depends on it.
   - **Cancel the day data is deleted:** hosting, database, storage, email sending, error tracking, transcription or AI APIs, and anything else that still holds or processes customer data. These wait for the deletion, then go the same day.
   - **Keep until the wind-down is done:** accounting, payroll, e-signature, the mail-forwarding service, insurance until its end date, the email and document workspace, the password manager.
6. **Founder:** approve the groups. A voice or chat "yes" covering a named list is enough for the agent to work through it.

### Get ahead of usage and renewals
7. **Agent:** list every service that bills by usage (cloud, hosting, CI minutes, email sending, error tracking, API calls) and every renewal that falls before year end. Put the dates on the founder's calendar.
8. **Founder:** for usage-billed services you must keep a little longer, set a spending cap or drop to the free plan now, so a surprise bill cannot arrive after the payout.
9. **Founder:** turn off auto-renew on yearly plans now, even if the renewal is months away. Yearly plans are the easiest to forget.

### Cancel
10. **Agent:** before each cancellation, check whether a cancellation was already sent (search sent mail and the vendor's account), and list what to export first: receipts, records, data.
11. **Agent:** draft one handoff request to anyone who departed and still owns logins or billing. Find out who holds each login early; a login on an old company domain may not be able to receive the sign-in code any more.
12. **Founder:** cancel, or tell the agent to. Cancel add-ons and extra seats separately: cancelling the main plan may leave them billing, and removing a user does not always stop that user's seat charge.
13. **Founder:** for insurance, cancel through the broker or account manager you last dealt with. Ask in writing for the end date, any refund of unused premium, and confirmation that no other policies (such as directors and officers or cyber) are active.
14. **Founder:** keep the mail-forwarding service until the IRS and the states have the new mailing address. Move to a cheaper mailbox first if the current one is expensive, then change the address with each agency, then cancel.

### Close the cards
15. **Founder:** pay company cards in full early, so the reserve is based on real numbers. Use any card rewards as a statement credit; they usually cannot move to a personal account.
16. **Founder:** go through every service that still has a company card on file and either cancel it or move it to the card that will pay for it from now on. Do this before the card closes, because a failed payment can suspend an account you still need.
17. **Founder:** after the last vendor is cut, wait for the final statement, pay it, then close the cards. Keep one open for state filing fees: some state offices charge the card when they process a filing, which can be weeks after you send it.

### The email and document workspace
18. **Founder:** keep the company's email and document workspace as the home for records. Cut it down to the seats you need.
19. **Agent:** before any user is deleted, run [checklists/before-deleting-a-workspace-user.md](../checklists/before-deleting-a-workspace-user.md).

### Final bills, refunds and leftovers
20. **Agent:** for each service billed in arrears, ask it to send the final bill now. If it won't, keep one company card open into January for those charges and pay them from the reserve.
21. **Agent:** ask for refunds of prepaid balances and unused insurance premium. Let each refund post before you close the card it goes back to. Ask the insurer to confirm in writing that no other policy is still in force.
22. **Agent:** a plan downgrade usually takes effect at the end of the billing cycle, with one more charge at the old price. Count it in the reserve.
23. **Founder:** some vendors close an account only by email to their support team. Ask in the same email for your data to be deleted and confirmed in writing. Revoke the API key right away rather than waiting for the reply.
24. **Agent:** check accounts nobody uses against the books too. Old hosting accounts can still hold running servers. Deleting an analytics account or tag container stops the tracking, but the site keeps loading its script until the code is removed.
25. **Founder:** before cancelling the company password manager, move the logins you still need into a vault in your personal one. Recover any account whose sign-in goes through a departed person's single sign-on before that sign-on is removed, or it locks.
26. **Founder:** in the expense tool, export expenses and reports first (receipt images may only be links). Pay the final reimbursements while the bank account is open and funded, then downgrade the plan and expect one last bill. Your own final expense report is paid from the reserve, before the last payout.
27. **Agent:** list every domain with its renewal date. One that renews during the wind-down charges a company card, or lapses if the card is closed. Decide for each: let it lapse, move it to whoever keeps it, or renew it on a card that stays open.

## Done when
Every row in the inventory is marked cancelled, capped, or kept until a named date, and no usage-billed service can bill after the payout.

## Records to keep
- The inventory.
- Each cancellation confirmation.
- A completed-step record for each group of cancellations.

## What went wrong for us
- Many accounts sat under a co-founder's or ex-employee's login. Ask for all of them in one request, early.
- The biggest costs were forgotten ones: CI overage, a legacy cloud account, a platform minimum fee.
- App subscriptions bought on a work app store account renew on the company card. Once the cards close, the renewals fail, and the app or developer tool stops without warning. Find them before closing the cards and move or cancel each one on purpose.
- The accounting tool's card feed had stopped updating weeks earlier, so the books understated what was on the card. Read the vendor list from mail receipts and statements too.
- Personal subscriptions had crept onto the company cards.
- Add-ons and extra seats kept billing after the main plan was cancelled.
- Yearly plans (security reviews, cap table tools, domains, code-signing certificates) were invisible in a month of statements. Look back a full year.
- Several services bill a month in arrears, so their last charge lands after the account is closed. Keeping one card open into January and planning a final settlement then was simpler than chasing each one.
- A card-linked autopay for a fee (such as a plan termination fee) fails once the card closes. List autopays before closing cards.
- Some logins went through a departed person's single sign-on and locked once that person was removed. Recover those early.

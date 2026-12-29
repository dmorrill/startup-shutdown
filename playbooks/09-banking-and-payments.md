# 9. Banking and payments

## Goal
Money sits in one account ready to pay out, nothing is left that can still debit you, and accounts close in the right order.

## Before you start
- You know which account will pay distributions.

## Steps
1. **Founder:** move funds to the account that will pay distributions. Move money out of savings into it at least a day before the wires. A transfer in from another bank may need a second person to approve it, and that can take a day.
2. **Founder:** point payment processor payouts at it.
3. **Agent:** draft a heads-up to the banker about upcoming wires with [templates/banker-heads-up.md](../templates/banker-heads-up.md). Ask:
   - the daily limit for several wires on one day, and any limit on a single wire;
   - which login on the account has the higher limit;
   - whether adding each new wire recipient needs a code from the bank;
   - how wire verification works (an automated check may ask for a debit card the company does not have, so set it up in advance);
   - whether they need the board resolution;
   - whether they call to confirm each wire. Book those callbacks before the wire day.
4. **Founder:** check that you still have an assigned banker before you rely on the heads-up. When a balance drops, the account can move to a general service team, and nobody there knows your wires are coming. Line up a named contact while balances are still high.
5. **Founder:** before the wire day, sign in with the login you will use for the wires and add the recipients you can. Make sure a second person with access can step in if that login locks.
6. **Founder:** clear the whole wire day. Stay at your desk and near the phone number the bank has on file. See [On wire day](#on-wire-day) below.
7. **Agent:** draw the processor balance to zero, and export customer and payment records **before** customer data is deleted.
8. **Founder:** close the processor after refunds clear and the balance is zero.
9. **Founder:** pay card balances down early. Keep one card open into January for charges billed in arrears, and plan one final settlement from the reserve once they land.
10. **Agent:** before any old account closes, list everything that still pays into it or draws on it. The payment processor is easy to miss: it may still send payouts there, and debit it to cover a negative balance. Switch those first.
11. **Founder:** run [checklists/before-closing-the-bank-account.md](../checklists/before-closing-the-bank-account.md), then close other accounts. Close the paying account last. Ask the bank to confirm each closure in writing, and disconnect the account from the accounting tool.

### On wire day
- **Set up each recipient on its own,** even when one investor has several funds with similar names. Before each send, check the recipient's name and the amount against your list.
- **Expect the bank's fraud team to hold some wires** and call to verify them, often one call per wire.
- **A "wire sent" alert does not mean the wire is released.** A held wire can show as sent until the verification call. Check its status in the bank before telling the recipient.
- **A declined wire can lock the account** until the bank calls back. Stop and call the bank rather than trying again.
- **Wires abroad need more than a domestic wire:** the international wire type, the receiving bank's SWIFT code, and often a local clearing code. For Canada, the clearing code is built from the institution number and the transit (branch) number. Ask the recipient which currency to send.
- **The bank may hold debits from payees it hasn't seen before,** such as a final tax payment or a card payment, for review with a same-day deadline. Watch for those alerts on the same days.
- **Keep a running list of every wire:** sent, scheduled, or held and why, with a running total.

## Done when
Only the paying account remains, and it closes after the last distribution and the last debit.

## Records to keep
- Exports from the processor.
- The wire list, with each wire's date, amount and bank reference.
- Closure confirmations.

## What went wrong for us
- Paying the company card from the old bank account meant that account had to stay open until the card payment debit cleared. Close accounts only after every pending debit (card payment, processor refunds) has cleared.
- Card rewards could not be moved to a personal account. Use them as a statement credit before closing the card.
- The heads-up went to a banker who no longer managed the account, because its balance had dropped. It didn't help on the day.
- The daily wire limit ran out mid-morning, and one wire was over a per-wire limit. A login with a higher limit fixed it, and then that login locked partway through the day, with a wait for a callback.
- Adding new wire recipients needed codes from the bank, which meant time on hold.
- One fund received a sibling fund's amount because their names were close. An extra wire fixed it.
- A "wire sent" alert arrived hours before the fraud team actually released that wire.
- The payment processor was the last thing still tied to the old bank account. Its payout account had to be switched before that account could close.

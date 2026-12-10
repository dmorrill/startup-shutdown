# 9. Banking and payments

## Goal
Money sits in one account ready to pay out, nothing is left that can still debit you, and accounts close in the right order.

## Before you start
- You know which account will pay distributions.

## Steps
1. **Founder:** move funds to the account that will pay distributions.
2. **Founder:** point payment processor payouts at it.
3. **Agent:** draft a heads-up to the banker about upcoming wires with [templates/banker-heads-up.md](../templates/banker-heads-up.md). Ask three things: the daily limit for several wires on one day, how wire verification works (an automated check may ask for a debit card the company does not have, so set it up in advance), and whether they need the board resolution. Ask too whether they call to confirm each wire, and book those callbacks before the wire day.
4. **Agent:** draw the processor balance to zero, and export customer and payment records **before** customer data is deleted.
5. **Founder:** close the processor after refunds clear and the balance is zero.
6. **Founder:** pay card balances down early. Keep one card open into January for charges billed in arrears, and plan one final settlement from the reserve once they land.
7. **Founder:** run [checklists/before-closing-the-bank-account.md](../checklists/before-closing-the-bank-account.md), then close other accounts. Close the paying account last.

## Done when
Only the paying account remains, and it closes after the last distribution and the last debit.

## Records to keep
- Exports from the processor.
- Closure confirmations.

## What went wrong for us
- Paying the company card from the old bank account meant that account had to stay open until the card payment debit cleared. Close accounts only after every pending debit (card payment, processor refunds) has cleared.
- Card rewards could not be moved to a personal account. Use them as a statement credit before closing the card.

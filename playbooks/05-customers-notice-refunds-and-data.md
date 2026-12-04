# 5. Customers: notice, refunds and data

## Goal
Every customer knows when service ends, paying customers get fair refunds, everyone can get a copy of their data, and the data is deleted on the date you said.

## Before you start
- You have decided whether service ends or continues under a new owner.
- You have set `<LAST_DAY_OF_SERVICE>`, `<DATA_REQUEST_DEADLINE>` and `<DATA_DELETION_DATE>`.

## Steps
1. **Agent:** count and split the audience before writing anything: paying customers, people with data in the product, and everyone else. Each group gets a different message.
   - A clean plan that worked: one last day of service for everyone, sign-ups stopped the next day, a fixed window where people can only download or delete their data, then deletion with no backups kept. Name an alternative product people can move to.
2. **Agent:** draft the notice from [templates/customer-notice.md](../templates/customer-notice.md): a refund line for paying customers only, a plain closing note for everyone else, a support address, and an alternative product if you have one in mind. The template also has a "closing now" version for a clean break, and a per-feature notice if you are scaling down one feature at a time.
3. **Founder:** before the notice goes out, test the data export end to end on your own account: ask for a copy the way a customer would, wait for it to arrive, open the file, and check that it holds what the notice promises (people, notes, files, whatever the product stores) in a format someone could use elsewhere. Then delete your own account the same way a customer would, so you know the deletion path works too. Fix anything broken before you announce the window.
4. **Agent:** check the email service's sending limits, its contact cap and its cancel or renewal date, and make sure all three cover the notice send. Send the notice before downgrading that service.
5. **Founder:** send the notice.
6. **Founder:** billing: pause collection on every subscription, refund only the latest payment of recent payers (or whatever rule you choose, applied the same to everyone), and cancel subscriptions only after access ends.
7. **Agent:** handle data-copy requests with [templates/data-copy-email.md](../templates/data-copy-email.md). Links to copies expire no later than the deletion date.
8. **Agent:** list every place customer data lives: the database, old full-database backups in object storage, snapshots, copies on laptops, storage buckets, search indexes, email contact lists, error logs, backups, and vendors (recording, transcription, AI, analytics and cloud providers).
9. **Founder:** run [checklists/before-deleting-customer-data.md](../checklists/before-deleting-customer-data.md), then delete on the announced date.
10. **Agent:** update the terms and privacy policy to match.

## Done when
Refunds have cleared and all customer data, including vendor copies, is deleted.

## Records to keep
- The notice as sent, with counts (not names).
- The refund list and the processor's confirmation.
- Proof of deletion from each system.
- A completed-step record for each.

## What went wrong for us
- Cancelling a subscription can cut off access at once. Refund first, cancel later.
- Only paying customers need to hear about refunds.
- The processor wanted a separate approval for each refund. Check the refund list, not the approval screen.
- Deleting database rows doesn't delete the data. List every other copy too: storage buckets, search indexes, email contact lists, error logs and backups.
- Refunds can be larger than the balance held by the payment processor. The processor then pulls the difference from the linked bank account, so keep that account open until the debit clears.
- The processor's approval links for refunds kept looping when an agent drove them. Doing the refunds by hand in the processor's dashboard was faster.
- Old full-database backups sat in object storage long after anyone remembered them. Delete them on the founder's yes and record it.
- Test the export before the window opens, on your own account. An export path that nobody has used for months can be broken, slow, or missing whole kinds of data, and you only find out when a customer asks for their copy.

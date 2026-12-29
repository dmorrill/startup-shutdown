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
9. **Founder:** decide, as policy and before anything is built, what happens to shared records: meetings or documents a kept account shares with deleted ones, and workspaces owned by people being deleted. The code cannot answer this for you.
10. **Build session:** build the deletion as a held job, not a one-off script:
    - a dry run that writes nothing and prints what it would delete;
    - a hard-coded list of accounts to keep, and the job refuses to run without it;
    - a check of the end state, row by row, by who created each row;
    - for file storage: a cap on how much one run deletes, a re-check before each batch, a check of whether versioning is on (versioned storage keeps deleted files), and a listing afterwards that should show nothing left.
11. **Agent:** have a second, independent session review the job with tests that try to break it, before it runs for real.
12. **Agent:** before deleting, export the record of who got the notice: address, which message, when it was sent, and whether they unsubscribed. Check the counts match, and stop if they don't. It is your only proof that notice was given, and unsubscribes must still be honoured if the product ever comes back.
13. **Founder:** run [checklists/before-deleting-customer-data.md](../checklists/before-deleting-customer-data.md), then delete on the announced date. Tell anyone using a kept account that it may show errors while the job runs, and give the servers extra capacity for the run, then scale them back down.
14. **Agent:** update the terms and privacy policy to match, before the notice goes out.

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
- The first version of the deletion job would have kept other customers' shared connections and content inside shared workspaces. An independent review session caught it.
- An agent first described a set of stored recordings as unattached. They were the founder's own meeting audio, and the only copy. Check what files actually are before calling them junk.
- Bounces from the shutdown email came close to the email provider's limit. Clean bounced and long-dormant addresses before any further send.
- The first draft's refund sentence was false for part of the list. Send a different version to people who were not refunded, and leave test and staff accounts out of every count.
- Test the export before the window opens, on your own account. An export path that nobody has used for months can be broken, slow, or missing whole kinds of data, and you only find out when a customer asks for their copy.
- A deletion run that reports success has not necessarily finished. Afterwards, count what is left and how many items failed, and check the leftovers that shared records create (workspace links, logs, public files). Ours needed a second pass and a code fix for those.
- Kept accounts showed errors during the run, and one briefly saw the shutdown screen meant for deleted accounts. Check kept accounts as soon as the run ends.

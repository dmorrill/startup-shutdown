# Example prompts for Claude Duet and Claude Code

These are the kinds of things the founder said during the shutdown, made generic. Say them by voice or type them. Replace anything in `<ANGLE_BRACKETS>`.

## Setting up the Claude Duet channel

```
Make a channel for shutting down <COMPANY>. Enumerate every shutdown task, make a task for
each, and use the <RECORDS_REPO> repo for records. Work out what it would cost me to keep
running <PRODUCT> personally after the company closes.
```

```
Sub-steps get their own tasks and threads, so I can see each one on the Tasks page.
```

## Standing rules (said once, kept in memory)

```
Don't send estimated numbers to anyone outside the company until everything is wrapped.
```

```
Every document you make in this channel also goes into <SHUTDOWN_FOLDER> as a PDF, so there
is one source of truth.
```

```
Record every completed step as a comment on <RECORDS_ISSUE>: what, when, and the proof. No
account numbers.
```

```
Put anything that needs me signed in at a desk on my calendar during work hours. Evenings
I'm on my phone.
```

```
We want everything distributed and the dissolution filed before December 31. Work backward
from that and tell me what has to happen this week.
```

## Asking for work

```
Go through the company card statements, the receipts in my mail, the bank debits and a year
of the accounting history. List every vendor: what it does, how it bills, when it renews,
whose login it is, and whether to cancel now, cancel the day customer data is deleted, or
keep until the end. Don't cancel anything yet.
```

```
Which services bill by usage or renew before December 31? I want to get ahead of all of them
so we don't need a big reserve.
```

```
Draft the email to the preferred investors explaining the dissolution, what they'll receive
and the timeline. It goes out before any signature envelope. Don't send it.
```

```
Set up the tax-form envelopes so investors don't have to upload any files. Write every date
as fixed text.
```

```
Only paying customers need a refund message. Draft the notice for them and a plain closing
note for everyone else.
```

```
Check the reserve covers every bill still owed after the distributions, and tell me what's
missing.
```

```
What needs me today?
```

## Handing code work to Claude Code

Said in the Claude Duet channel:

```
Write a brief for the build session: stop sign-ups on web and mobile, switch off every
automatic email except sign-in and security, and add a closing banner that links to
<ANNOUNCEMENT_URL>. Show me the brief before you send it.
```

Said in Claude Code, opened in the product's repository:

```
On a new branch, stop sign-ups everywhere: web, mobile, desktop and the API. Then list every
automatic email or notification the product sends, with where it is triggered. Open a pull
request. Don't deploy.
```

```
Build a page where signed-in users can only download or delete their data, and turn off
every other route. Open a pull request and tell me exactly what changes for a user.
```

```
List every place customer data lives outside the main database: storage buckets, search
indexes, email contact lists, error logs, backups and vendors. Don't delete anything.
```

## Keeping this guide current

```
Keep a generic shutdown guide as we go. Fold in each lesson we learn, with no names, amounts,
dates or account details, and open a pull request for me to read.
```

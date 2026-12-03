# Build session prompt

For the session that changes the product's code.

```
You are making shutdown changes to <PRODUCT>'s code. Follow AGENTS.md.

Changes, in order:
1. Stop sign-ups on every entry point: <ENTRY_POINTS>.
2. List every automatic email and push notification the product sends, with where it is
   triggered. Switch them all off except sign-in and security messages.
3. Add a closing notice in the product: "<NOTICE_TEXT>".

Rules:
- Work on a branch and open a pull request for each change.
- Nothing is deployed without my yes.
- Do not delete data. Deletion is a separate, approved step on <DATA_DELETION_DATE>.
```

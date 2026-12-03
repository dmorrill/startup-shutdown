# Before publishing this repo

- [ ] Search every file for names of people and companies, and remove them.
- [ ] Search for email addresses, domains and links to private documents.
- [ ] Search for dollar figures, share counts and percentages from a real shutdown.
- [ ] Search for real dates from a real shutdown.
- [ ] Search for account numbers, ID numbers and anything that looks like a credential.
- [ ] Check the git history too, not just the current files.
- [ ] A lawyer has read the disclaimer, if you want one.
- [ ] A license is chosen.
- [ ] The founder has said the shutdown is done and to publish.

Helpful searches:

```bash
grep -rniE '@|https?://|\$[0-9]|[0-9]{4}-[0-9]{2}-[0-9]{2}' --include='*.md' --include='*.csv' .
```

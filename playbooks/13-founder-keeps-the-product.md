# 13. When the founder keeps the product

## Goal
If the founder wants to keep using or running the product after the company closes, they buy it properly, move it into their own accounts, and run it at a cost they can afford personally, without taking on the company's customers by accident.

Skip this playbook if nobody is keeping the product.

## Before you start
- [Playbook 4](./04-selling-assets-or-ip.md) is underway: the founder is the buyer, the conflict is disclosed, and directors who are not the buyer approve the sale.
- The founder has decided what they actually want to keep: the code, the brand and domains, the app listing, or only a private copy for themselves.
- The founder has decided whether any customers or customer data come with it. The simplest answer is no.

## Steps

### Buy it
1. **Founder:** decide who buys: the founder personally, or a company the founder owns. Settle this before anything is drafted, because changing the buyer means new copies and new signatures.
2. **Professional check:** set a price that can be justified independently. A small, simple price for code that has little resale value is common; what matters is that it is fair, approved and documented.
3. **Agent:** list exactly what transfers: code repositories, trademarks, domains, app store listings, the developer account, social accounts, design files. List separately what does not transfer, such as customer data and the company's own contracts and liabilities.
4. **Professional check:** the purchase agreement. Keep it plain. Claims that arose before the transfer usually stay with the company.
5. **Founder:** sign and pay. The sale closes the day the payment lands in the company account, and that payment becomes part of what is distributed.

### Decide how much keeps running
6. **Founder:** choose one:
   - **Scale down, not off:** keep a smaller service running, usually for the founder alone, and switch off the expensive parts.
   - **Private copy only:** rebuild or run it for yourself, with no customers.
   - **Off:** keep the code and brand, run nothing.
   Whichever you choose, the company's customers still get the notice, refunds and data deletion in [playbook 5](./05-customers-notice-refunds-and-data.md). A clean break is simpler than carrying customers over: the founder takes on no one else's data and no one else's support.
7. **Agent:** price the smaller service. Start from the real monthly bill, then list every line that goes away when features are switched off: meeting bots, transcription, outbound email, AI usage, CI, paid monitoring, extra hosting capacity. Set a target monthly cost the founder is happy to pay out of pocket.
8. **Build session:** switch off the expensive features in code, behind switches first, then remove the code once nothing depends on it. Check the bill a week later to confirm each cut actually stopped the charge.

### Move it into the founder's accounts
9. **Agent:** list every account the product runs on and who owns it: hosting, database, domain registrar, DNS, email sending, source control, the app store developer account, error tracking, analytics.
10. **Founder:** create personal accounts where needed, on the smallest plans that fit the smaller service.
11. **Founder:** before you delete any departed person's workspace user, move cloud project ownership and billing contacts to yourself, and map every vendor that person signed in to with that account. Deleting the user first can lock you out.
12. **Build session:** move the service over one piece at a time, testing after each move. Copy storage buckets rather than moving them, replace the keys in CI secrets, and check that no saved credential in your shell or tools still points at the old or a co-founder's account before you deploy.
13. **Build session:** stage the public website on your own account at a temporary address and compare it page by page with the live site before you move the domain.
14. **Founder:** before moving a domain between DNS or registrar accounts, export its settings: every record, redirect and email-routing rule. Keep the mail records. Move DNS last, after the new hosting works. Let unused domains lapse rather than renewing them.
15. **Founder:** move the mobile app:
    - If the app should stay listed, transfer it between developer accounts with the app store's own transfer process. Both accounts must meet the store's requirements, and an organisation account may need a business identity number that a personal account does not.
    - If only you (or a few friends) will use it, take it off sale (on the Apple App Store, untick every country; existing installs and beta builds keep working, and removal can take a day to apply) and use the store's beta testing service instead.
    - Before an Apple App Store transfer, clear what blocks it: no version in review, beta builds and testers removed, in-app purchases, Sign in with Apple and cloud build settings checked. The receiving account then has a limited time to accept. Check the store's current rules; they change.
    - Turn off auto-renew on the company's developer membership once the app is moved.
16. **Build session:** once the public help docs are gone, write the setup steps for any command-line tools or AI connectors you still use into the repo. The help docs were the only place that explained them.
17. **Founder:** revoke every access token, API key and AI-connector grant, including your own old ones. Keep only the sign-in on your phone, so the app doesn't sign you out. Then sign in again on purpose to each tool you still use.
    - **Build session:** your other apps (desktop, command line, AI connectors) each sign in their own way. Check that each one gets through the lockout for you, and only for you. Test it with a second account that must be refused.

### Cut the vendors you no longer need
18. **Agent:** for each outside service, find what still calls it: transcription, meeting bots, live-update services, ad tracking. Check whether any feature you still use depends on it. Also look for keys left over from a service you already replaced; they often still sit in the settings.
19. **Build session:** blank that service's keys in the product's settings and redeploy, before the founder cancels the account. Then a forgotten feature fails in your own logs, not with a surprise bill. Leave removing the code for a later cleanup issue.
20. **Founder:** cancel the vendor account.

### Keep the apps updatable
21. **Agent:** if you keep a desktop or mobile app, write down what each new version depends on: the machines that build it, the developer membership, and whose account signs it. Builds often sign with one person's login. Move signing to the founder before that person leaves.
22. **Founder:** before you set CI spending to zero, check which build jobs still need paid hosted machines. A zero limit quietly stops app updates.
23. **Founder:** close the company's own accounts for each service once the move is confirmed, so nothing keeps billing the company.

### Size it for one person
24. **Agent:** run a single-user pass: list everything sized for customers or a team (analytics, ads, marketing email, support, billing, meeting tools, team tools, company-sized monitoring) and cut it.
25. **Founder:** move what you keep to a personal card and set spending caps. Some providers enforce a hard cap; others only send an alert, so check which. Rotate every key and delete the ones you don't use.
26. **Build session:** move CI to machines you own, so the hosted CI budget can be zero without stopping app builds.

## Done when
The sale has closed and the payment landed, the service (if any) runs entirely on the founder's own accounts, and every company account it used to run on is closed.

## Records to keep
- The signed purchase agreement and proof of payment.
- The list of what transferred and what did not.
- The before and after monthly cost.
- A completed-step record for each account moved and each company account closed.

## What went wrong for us
- The plan changed several times, from carrying customers over on a paid plan to a clean break where no customer accounts or data move. Decide this early; every later step (notice, refunds, data, terms) depends on it.
- The buyer changed from a new company to the founder personally. Settle the buyer before anything is drafted.
- Keeping the public app listing looked likely to need business paperwork the founder would not have as an individual. Private beta distribution sidesteps that question.
- A token left in the shell environment would have deployed to a co-founder's account. Check which account every saved credential points at before the first deploy from a new account.
- The lockout for customers also locked out the founder's own mobile app. Decide how the founder keeps access before the lockout goes on (see [playbook 6](./06-winding-down-the-product.md)).
- Expensive features were easy to forget because they ran in the background: meeting bots, transcription, automatic emails, CI minutes. Price the smaller service from the real bill, not from memory.
- The founder's desktop app stayed locked out after the phone app was fixed. It signs in a different way, so it needed its own fix and its own test.
- The founder couldn't tell whether one AI-connector request was theirs, because the logs didn't record which token made it. Revoking everything, then signing in again on purpose, settled it.
- The keys for a live-update service replaced months earlier were still in the settings. Look for leftovers like this when you cut vendors.
- The plan to set CI spending to zero would have stopped the desktop app's updates. Its build still ran on paid hosted machines.
- The domain's DNS sat in a different account from the one the founder was moving to. Check where each domain lives before you plan the move.
- A sweep for stray recordings found nothing left to delete. Run the dry run first, and don't assume there is junk.

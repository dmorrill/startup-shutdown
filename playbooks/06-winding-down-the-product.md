# 6. Winding down the product

## Goal
The product stops taking new users, stops sending messages, tells everyone it is closing, gives customers a window to take their data, and comes down cleanly, in an order where nothing breaks without anyone noticing.

## Before you start
- The customer notice is drafted and the last day of service is set.
- You know whether anyone (often the founder) keeps using the product afterwards. If so, read [playbook 13](./13-founder-keeps-the-product.md) first: it changes the lockout step below.
- There is one end-to-end test of the product that you can re-run after every change.

## Steps

### Freeze first
1. **Founder:** pause any automation that changes the product on its own: agent sessions that build or merge, scheduled releases, scheduled blog and social posts. No new work, no merges, no publishing until the plan is set. Hold scheduled posts as drafts so nothing announces a feature after the shutdown.
2. **Agent:** build a cost table from real bills, not memory: each service, its monthly cost, billing date, keep, cut or shrink, and who can cancel it. Cut in order of money saved.

### Close the doors
3. **Agent:** list every way in for new users: the sign-up form, social sign-in on first use, mobile, desktop, invites, the API and partner integrations.
4. **Build session:** close each one, then test each one. A switch that only reached a development branch does nothing in production.
5. **Founder:** pause paid ads, and switch off dormant tracking: the ad pixel, server-side conversion uploads and their keys. They keep sending user data to ad platforms after the product stops.

### Stop the messages
6. **Agent:** list every message the product sends and sort it into groups: security and account rights (sign-in links, password resets, re-sign-in codes, "your download is ready"), messages a user triggers to someone else, scheduled mail, marketing, and internal mail.
7. **Build session:** switch off scheduled and marketing mail through settings first. Then add one master switch that refuses every send except an allowlist of the security and account-rights messages. Remove any nightly test send, and fix screen text that promises an email that will no longer come.
8. **Build session:** make sure a paused mail queue drops the old messages rather than holding them. A queue that is held and later released sends a burst of stale notices.

### The download-or-delete window
9. **Build session:** turn on self-serve data download for every user before the notice goes out, and test it end to end, including the email that delivers the link.
10. **Build session:** build the lockout as one switch: sign-in, download and account deletion still work; every other request gets a clear "this service has shut down" response. Before you switch it on, check that nobody is mid-recording or mid-upload.
11. **Build session:** if anyone keeps using the product, give them an exempt list. Make it fail closed: if the setting is malformed, everyone is blocked. The founder's own mobile app otherwise keeps retrying the shutdown response.
12. **Agent:** keep one test account that can still sign in after sign-ups close, or check the signed-in experience before closing them.
13. **Agent:** publish the updated terms and privacy policy before the notice, and update the help pages, the in-product banner, and machine-readable summaries such as sitemaps and llms.txt, so AI tools stop describing the product as live.
14. **Agent:** run a read-only check on a schedule through the whole window: errors, failed jobs, and whether customers can sign in and download.

### Shrink, then take down
15. **Agent:** read actual usage by component (compute, database, storage, queues) before choosing cuts. Change one resource at a time and watch response times after each change.
16. **Build session:** keep enough capacity while downloads and the deletion job are still running.
17. **Build session:** delete customer data first ([playbook 5](./05-customers-notice-refunds-and-data.md)), and take down the infrastructure only after the deletion date. The deletion job needs the infrastructure to run and to check its own result.
18. **Founder:** remove the apps from the app stores, or transfer them ([playbook 13](./13-founder-keeps-the-product.md)).
    - **Build session:** in the same step, take down every website link that points to an app you removed: download buttons, app store badges, and "get the app" banners. Otherwise they send people to nothing.
19. **Founder:** revoke every access token, API key and AI-connector grant that is no longer needed. If the product used restricted sign-in permissions with an identity provider, drop them, and revoke the grants users already gave: removing a permission does not cancel existing grants. **Professional check** with the identity provider before you submit the change, if it affects a security review.
20. **Founder:** approve each change before it goes live, and re-run the end-to-end test after each one.

## Done when
No sign-ups are possible, only allowlisted messages go out, the window has closed, customer data is deleted, the infrastructure is down or shrunk to what is kept, and the apps are removed or transferred.

## Records to keep
- The cost table, before and after.
- The list of messages, with what was switched off and what stayed.
- Links to each code change, each with the command or setting that undoes it.
- A completed-step record for each.

## What went wrong for us
- The product sent far more automatic emails than expected. Switching them off was a code change, not just cancelling the email vendor. Scheduled mail used the same mailer as sign-in, so a blunt switch would have broken sign-in too.
- The settings screen told users to check their email for the download link. Without that one email, downloads would have failed silently.
- Two sign-ups arrived after the notice, because the "close sign-ups" switch had only reached the development branch.
- The lockout broke the founder's own mobile app, which retried the shutdown response forever. The fix was an exempt list that blocks everyone if it is misconfigured.
- Once sign-ups were closed, nobody could make a fresh test account, so the signed-in experience was only confirmed when the first real customer signed in.
- The cost estimate missed the largest line: almost all of the AI bill was automated code review on pull requests, not the product itself. The hosting bill was mostly the database, not compute.
- One cut slowed pages from under a second to many seconds. A watch after each change caught it.
- The logs could not show which token made a request, so data access through a forgotten token could not be ruled out until every unused token was revoked.
- Before you move or repoint a domain, check which address the links you've already emailed to users point to, so data-copy and notice links keep working.
- We planned a blog post announcing the closure and replaced it with a splash page on the main site. The page kept a sign-in link for downloads, hid the sign-up and app store links, was switched on by a build setting, and its wording changed from "is shutting down" to "has shut down" once the window closed. One page did the job of a post, a banner and a redirect.
- Cancelling the paid subscriptions one at a time was slow. Cancel them all at once, effective immediately, with no final invoice and no proration, and add a note to each saying why, so the processor's records explain themselves.
- Switching off a vendor's keys was quick; removing its code was not. File the code cleanup as separate issues and leave it for later. It does not block the shutdown.

# How to set up your agents

This is how the work was organised. Copy what is useful.

## The pieces

- **One coordinator conversation.** This is where the founder talks. It splits the work into one thread per task and keeps a short memory of decisions and standing rules, in the founder's own words. Prompt: [prompts/coordinator.md](../prompts/coordinator.md).
- **One task thread per job.** Each starts with a brief that stands on its own: what is wanted, what is already known, what needs a yes, and where records go. Template: [prompts/task-thread-brief.md](../prompts/task-thread-brief.md).
- **A build session on the founder's computer** for changes to the product's code: stop sign-ups, switch off automatic emails, add a closing notice. Prompt: [prompts/build-session.md](../prompts/build-session.md).
- **A records issue** (for example on GitHub) with one comment per completed step and every decision, so nothing has to be reconstructed later and nothing is lost if agent access ends. Template: [templates/completed-step-record.md](../templates/completed-step-record.md).
- **One cloud folder** as the single source of truth for every draft, signed PDF and export.
- **A tracker sheet** for who has signed what. Template: [templates/stakeholder-tracker.csv](../templates/stakeholder-tracker.csv).
- **Calendar blocks** for steps that need the founder at a desk, such as signing in to the bank, payroll or government sites.

## Setting it up with Claude

This shutdown ran on two Claude products working together. Any capable agent setup can follow the same shape; this is the one that was used.

### Claude Duet: the conversation, the tasks and the drafts

- **A channel for the shutdown.** One Claude Duet channel holds the whole subject. You talk to it the way you'd text a chief of staff: by voice or text, from your phone, whenever something comes up. It acts as the coordinator.
- **A thread for each piece of longer work.** When you ask for something that takes more than a quick answer (a vendor sweep, a signing package, a reserve calculation), the channel starts a thread for it. The thread does the work and reports back with the result or the one question it needs you to answer.
- **A Tasks page.** Every task shows where it stands: working, ready for you, waiting on someone, or done. "What needs me?" gets you a short list instead of a status meeting.
- **Memory for standing rules.** Rules you give once ("don't send estimated numbers to anyone outside the company", "every document goes into the shutdown folder as a PDF") are kept in your own words and passed to every new thread.
- **Connectors.** Mail, calendar, cloud drive, e-signature, accounting, payroll and payments, so the agent reads the source instead of asking you.
- **A morning brief and check-ins** that surface what is due and what is waiting on you.
- **A second channel for side work,** such as this guide, so it doesn't crowd the main one.

Nothing outward happens without your yes: the agent drafts the email, prepares the envelope, fills the cart or lines up the cancellation, and you approve the exact step.

### Claude Code: the product's code

- **A build session on your computer,** opened in the product's repositories. It stops sign-ups, switches off automatic emails, adds the closing notice, builds the download-or-delete page and takes the service down, each on a branch with a pull request you approve.
- **A session for any job that needs your own machine,** such as a state filing in a browser where you are signed in.
- **How they talk:** the Claude Duet channel writes the brief and, on your word, passes it to the Claude Code session. The Claude Code session reports back when the pull request is ready. You stay the one who approves the merge and the deploy.

### How the work actually split

- **The Claude Duet channel and its threads** took investor, legal, tax, vendor, bookkeeping and email-drafting work, much of it in the founder's own browser and connected accounts.
- **The Claude Code session** took builds, merges, deploys, production settings, the scale-down, and coordinating any other coding sessions.
- **Issues were the shared record between them.** A thread handed a production task to the build session as an issue comment that quoted the founder's yes, because a message between two agents is never approval on its own. The yes has to travel with the request.
- **Log every change of plan in the founder's own words.** The plan changed several times; quoted decisions kept every session working from the same one.
- **An independent review session** checked the riskiest changes (the lockout and the deletion job) with tests that tried to break them. It caught a real hole.
- **Name one session as the only one that changes production.** When production work moved to another machine, the founder sent every production change there, so two agents never changed the same settings.
- **After changing production settings, tell every other active session** what changed and what still works. Otherwise their picture of the system is out of date.
- **Before archiving a session, have it write what it learned into the guide.** Once archived, its lessons are gone.
- **Before committing lessons to a public guide, search them for names, addresses, links, amounts and dates.** Remove every hit first.
- **When two decisions conflict, say so.** "Stop all email" conflicted with "tell customers before each feature goes". The agent raised the conflict instead of quietly picking one.

### Records

- **A records issue on GitHub** (or a single shared document) gets one comment per completed step: what, when, and the proof.
- **One cloud folder** gets a PDF of every document the agents make.

Example prompts for each piece are in [prompts/claude-setup-examples.md](../prompts/claude-setup-examples.md).

## Connectors worth having

Email, calendar, e-signature, payments, payroll, accounting, cloud drive and GitHub. The more the agent can read directly, the less the founder has to look up.

## What the agent may do alone, and what needs a yes

| The agent may do alone | Always needs the founder's yes |
|---|---|
| Read, search, research | Send any message outside the company |
| Draft documents and messages | Sign anything |
| Track status and keep records | Pay, refund or wire money |
| Prepare signature envelopes as drafts | Cancel a service or close an account |
| Build checklists and inventories | File anything with a government |
| | Delete data |

## What went wrong for us

- Connector sign-ins lapse in the middle of a task. Confirm results from the receipt email or the account page.
- A tool that sends something must never be called twice. When a result is unclear, check before retrying.
- Parallel threads can end up editing the same document. Name one thread as the owner of each document.
- The founder's evenings were not desk time. Steps that need a sign-in went on the calendar for desk hours.
- An automated fleet of coding agents was itself one of the biggest costs. Pause it first (no new work, no merges, no publishing), then retire sessions one at a time, each with a handoff note.
- A retired session that stayed on the list of running sessions kept getting flagged as gone quiet. Retire properly: delete its schedule, post a retirement note, mark it retired, and log how to restart it. Mark any reason the founder did not state as needing their confirmation.
- Every session ran on one laptop, which ran low on battery. A monitoring session could not reach the founder's phone and had to ask another session to pass the message on. Don't run everything on one machine, or keep it plugged in.
- Moving CI to self-hosted machines saved money but made runs much slower, and a job sent to an offline machine waited a day with no fallback. Keep release and hotfix jobs on hosted runners, write down how to undo the move, and turn off frequent scheduled jobs.
- Some steps stayed with the founder however capable the agents were: app store transfers, identity-provider console changes, card and billing changes, banks (one refused agent access), sign-ins behind two-factor codes, sending each broadcast email, signing filings, restarting physical machines, and any dashboard step that would show every secret on screen.

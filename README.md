# startup-shutdown

Use this repo with your agent to shut down your startup.

*Made with [Claude](https://claude.ai). This guide was written with Claude during a real shutdown, and Claude did much of the shutdown's legwork too.*

A practical guide for founders who are closing a company and want their AI agents to do most of the legwork: the research, the drafts, the tracking and the record keeping. The founder still signs, sends, pays and files. The agents make sure nothing is missed and nothing has to be done twice.

> **This is not legal, tax or financial advice.** Read [DISCLAIMER.md](./DISCLAIMER.md) first. Every step that a lawyer or accountant should confirm is marked **Professional check**.

## Who it is for

A founder of a small US company (written from a Delaware C corporation with preferred stock, a live product with paying customers, a payroll provider and a 401(k)) who has decided to wind down and has more cash than debts.

It does **not** cover bankruptcy, an assignment for the benefit of creditors, a company that can't pay its debts, or non-US entities. If any of those apply, stop and talk to a lawyer.

## The order of things

1. Board decides to dissolve, and approves any asset sale.
2. Stockholders approve. Investors hear from you before any signature request arrives.
3. Any asset or IP sale is signed.
4. Customers are told, sign-ups stop, refunds go out, and customers get a window to download their data before a deletion date.
5. Vendors are cut, biggest costs first.
6. Final payroll runs and benefit plans end.
7. Customer data is deleted on the announced date.
8. Any asset sale is paid and closed.
9. State fees are brought current and the certificate of dissolution is filed.
10. Known debts are paid and a reserve is held back.
11. Investor tax forms are collected, the banker is told, and distributions are paid.
12. The payment processor is closed, and the bank account is closed last.
13. Final returns, investor tax forms, state withdrawals and closing the tax ID.

If the founder keeps the product, the move to their own accounts runs alongside steps 3 to 8. See [playbooks/13-founder-keeps-the-product.md](./playbooks/13-founder-keeps-the-product.md).

The full version, with what can run side by side, is in [docs/02-critical-path.md](./docs/02-critical-path.md). Why the last steps take longer than the rest, and what waits on what, is in [docs/03-why-it-takes-longer.md](./docs/03-why-it-takes-longer.md).

## How to use it with an agent

1. Give your agent [AGENTS.md](./AGENTS.md). These are the standing rules for the whole shutdown.
2. Start with [docs/00-start-here.md](./docs/00-start-here.md) and [docs/01-agent-setup.md](./docs/01-agent-setup.md).
3. For each phase, give the agent that phase's playbook from [playbooks/](./playbooks/) and the matching prompt from [prompts/](./prompts/).
4. Before any step that is hard to undo, run the matching checklist from [checklists/](./checklists/).
5. Track everything with [checklists/master-checklist.md](./checklists/master-checklist.md).

## What is in here

| Folder | What it holds |
|---|---|
| `docs/` | Where to start, how to set up the agents, the order of steps, why the last steps take longer, lessons and a glossary |
| `playbooks/` | One file per phase: goal, what comes first, steps, when it is done, what to keep |
| `prompts/` | Copy-ready prompts for the agents |
| `templates/` | Outlines and forms with placeholders |
| `checklists/` | Short checks to run before steps that are hard to undo |

Placeholders look like `<COMPANY>`, `<DATE>` and `<AMOUNT>`.

## How this came about

<!-- One paragraph, written last. No names. -->
This guide was written during a real shutdown, done by one founder working with AI agents and without outside counsel. The agents were Claude: Claude Duet projects for the conversation, the tasks and the drafts, and Claude Code for changes to the product's code. Claude also wrote this guide from the records as the shutdown went, and kept it current as the process was refined. Each lesson in it cost something to learn. [docs/01-agent-setup.md](./docs/01-agent-setup.md) shows how it was set up and [prompts/claude-setup-examples.md](./prompts/claude-setup-examples.md) has example prompts.

## License

[CC BY 4.0](./LICENSE). Use it, copy it and adapt it for your own shutdown, with credit.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). Playbooks for other entity types, states and countries are especially welcome.

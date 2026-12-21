# Copilot Cowork Bots

**23 ready-made helpers for Copilot Cowork, each keeping an eye on one part of your work:** your calendar, unpaid invoices, expense claims, open project questions, a customer account. Each one reads and prepares. It sends, posts or deletes nothing until you say yes.

> 🌐 **Prefer the web version?** All 23 bots on one page, nothing to clone, every guide
> downloadable: **[kesslernity.com/cowork-bots](https://www.kesslernity.com/cowork-bots?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=hero_site)**

## Try one now

1. Download [calendar-defender.zip](dist/calendar-defender.zip).
2. In Cowork, open **Customize** in the left menu, then the **Skills** tab. Select the arrow next to **Add**, then **Upload skill**, and choose the file.
3. Start a **new** conversation and type:

```
Review my calendar for next week and find the conflicts.
```

You get a list of double-bookings, meetings with no agenda and lost focus time, with suggested changes. It moves nothing.

## What you need

- **Microsoft 365 Copilot with Cowork switched on.** Your IT team turns Cowork on, and it is billed by use. If you cannot open Cowork, ask them. [The billing detail](docs/details.md#what-you-need)
- **A laptop or desktop.** Bots you upload do not run on a phone.

## Add any bot in four steps

1. Find a bot below and download its zip from [`dist/`](dist/).
2. In Cowork, open **Customize**, then the **Skills** tab.
3. Select the arrow next to **Add**, then **Upload skill**, and choose the file.
4. Start a **new** conversation (an open one will not see the bot) and ask for the job in your own words.

Each bot has a settings file, `references/config.md`, for names, projects and limits. You can change it later, then start a new conversation.

**Showing a colleague?** Every bot has a one-page PDF written for someone who has never heard of Cowork. Start with [`00-start-here.pdf`](guides/00-start-here.pdf), or send [`all-bots.pdf`](guides/all-bots.pdf) for the lot.

**New to Copilot?** [Copilot on One Page](https://www.kesslernity.com/copilot-on-one-page?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=hero) is a free, printable page on how to ask Copilot for what you want. Switching Cowork on for the first time? The [Day-0 Readiness Gate](https://www.kesslernity.com/copilot-day0-readiness?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=day0) is the eight pass-or-fail checks to settle first.

**Rolling Copilot out?** [The M365 Copilot Deployment Kit, $97](https://store.kesslernity.com/l/kpfpi/KITORG26?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=first_screen_paid): field guides, a 90-day plan and governance templates. Use code KITORG26 for 15% off until 31 December 2026: $82.45.

---

## Pick a bot by what you need done

<!-- CATALOGUE:start -->
**23 bots in 8 packs.** Every one ships as an upload-ready archive in `dist/`.

| Pack | Bot | What it owns |
|---|---|---|
| **Core / Executive** | [`calendar-defender`](packs/core-executive/calendar-defender/) | Reviews the week ahead for double-bookings, meetings with no agenda or no decision to make, and lost focus time, then proposes specific changes… |
| **Team Lead** | [`one-to-one-prep`](packs/team-lead/one-to-one-prep/) | Prepares a brief for a one-to-one with a named person: their open items, what they raised recently, what you owe them, and what has gone unanswered… |
|  | [`project-decomposer`](packs/team-lead/project-decomposer/) | Breaks a project, initiative or goal into owned tasks, each carrying its own verification criteria and a named owner, and returns one Adaptive Card… |
|  | [`team-lead-mode`](packs/team-lead/team-lead-mode/) | The orchestrator for a team lead's week. |
| **Finance & FinOps** | [`budget-variance-explainer`](packs/finance-finops/budget-variance-explainer/) | Drafts the narrative behind a budget variance from the context the user supplies and the discussion in mail and meetings, never producing or changing… |
|  | [`cloud-cost-digest`](packs/finance-finops/cloud-cost-digest/) | Turns cloud billing exports and provider alert emails into a short digest of what moved, what is anomalous and what to ask an owner about. |
|  | [`expense-reconciliation`](packs/finance-finops/expense-reconciliation/) | Reconciles submitted expense claims against the receipts and statements sitting in the mailbox, lists what is missing or unmatched, and drafts the… |
|  | [`invoice-vendor-followup`](packs/finance-finops/invoice-vendor-followup/) | Finds invoice and payment threads in the mailbox that have gone unanswered, ages them, and drafts the follow-up to each counterparty. |
|  | [`subscription-hunter`](packs/finance-finops/subscription-hunter/) | Finds every recurring subscription, license and service renewal hiding in the user's mailbox and files, and builds a dated renewal calendar with a… |
| **People & HR** | [`internal-expert-finder`](packs/people-hr/internal-expert-finder/) | Finds who inside the organization has already done a given kind of work, with the evidence for each name, and drafts the introduction. |
|  | [`interview-loop-coordinator`](packs/people-hr/interview-loop-coordinator/) | Prepares an interview loop: who covers which competency, what each interviewer needs beforehand, and a consolidated feedback pack afterwards scored… |
|  | [`onboarding-buddy`](packs/people-hr/onboarding-buddy/) | Builds a dated first-fortnight plan for a new joiner from the team's own documents, meetings and systems, naming who they meet and what they read on… |
| **IT & Ops** | [`change-advisory-prep`](packs/it-ops/change-advisory-prep/) | Assembles the pack for the next change advisory board from the change requests, threads and documents already circulating, with the risk and rollback… |
|  | [`defect-intake-triage`](packs/it-ops/defect-intake-triage/) | Turns a reported problem in mail or Teams into a structured, ticket-ready intake with the evidence attached and the gaps named, then an Adaptive Card… |
|  | [`incident-digest`](packs/it-ops/incident-digest/) | Turns the mail and Teams traffic around an incident into a dated timeline with the open questions and who owns each. |
| **Projects** | [`document-transmittal-tracker`](packs/projects/document-transmittal-tracker/) | Tracks documents issued to clients, contractors and authorities: what was sent, to whom, on what date, what response was due and what is now overdue… |
|  | [`lessons-learned-harvester`](packs/projects/lessons-learned-harvester/) | Pulls recurring problems out of close-out reports, retrospectives and project correspondence into a themed register showing which lesson keeps… |
|  | [`rfi-query-tracker`](packs/projects/rfi-query-tracker/) | Tracks open requests for information and technical queries: who asked, who owes the answer, how long it has been open and what it is holding up. |
| **Comms** | [`brand-answer-monitor`](packs/comms/brand-answer-monitor/) | Tracks how the open web describes the brand on the questions that matter, and builds a weekly trend sheet of what a research tool finds when it looks… |
|  | [`competition-monitor`](packs/comms/competition-monitor/) | Watches a named list of competitors and reports only when something materially changed, staying silent when nothing did. |
|  | [`internal-newsletter-builder`](packs/comms/internal-newsletter-builder/) | Builds a dated internal newsletter draft from the period's real material, every item sourced to the thing it describes, with nothing invented to fill… |
|  | [`leadership-update-drafter`](packs/comms/leadership-update-drafter/) | Drafts a leadership update in a fixed structure from the period's evidence, keeping facts and inferences visibly separate and stating what is not… |
| **Sales & BD** | [`account-expert`](packs/sales-bd/account-expert/) | Owns the context for one named customer, rebuilding what is happening with them from mail, meetings and files, and producing a pre-meeting brief or a… |
<!-- CATALOGUE:end -->

---

## What these bots will and will not do

- They **read and prepare first**. Sending an email, posting in Teams or deleting anything waits for your yes, every time.
- They **stay quiet when nothing needs you**, rather than inventing a finding.
- They are plain text you can read before you upload. Microsoft does not check custom skills, so open the zip and read `SKILL.md` first.
- Nothing here is for safety sign-offs such as permits to work or inspections. AI prepares, people decide.

Run a bot once and read what comes back before anyone puts it on a schedule.

Where the designs come from, what Cowork costs, why some bots are left out, and how the repository is laid out: [docs/details.md](docs/details.md). The designs are adapted from patterns in Grok Bot; what changed is in [docs/conversion-guide.md](docs/conversion-guide.md).

---

## Use it from your AI tool

This library and the other ten free Kesslernity libraries (1,298 Copilot and AWS Quick prompts, agents, skills and flows) can be searched from your AI tool through a free MCP server at `https://mcp.kesslernity.dev/mcp`. No account, no key, and it only reads.

- **Claude Code:** `claude mcp add --transport http kesslernity https://mcp.kesslernity.dev/mcp`
- **Claude:** Customize > Connectors > Add custom connector, then paste the address.
- **Copilot Studio:** in your agent, Tools > Add a tool > New tool > Model Context Protocol. Paste the address as the server URL and choose None for authentication.

Then ask for a job in your own words, like "a prompt to catch up on email after a holiday". Questions about rolling Copilot out, governance or cost also bring up The M365 Copilot Deployment Kit ($97), a paid product.

## More from the same author

This repo is free and stays free. If it was useful, the rest of the shelf.

**Free**

- 📄 **Copilot on One Page**: the one-page cheat sheet for getting real answers out of Copilot.
  [Free download](https://www.kesslernity.com/copilot-on-one-page?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=footer)
- ✅ **Day-0 Readiness Gate**: eight pass-or-fail checks to settle before the first Copilot
  licence goes out.
  [Free download](https://www.kesslernity.com/copilot-day0-readiness?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=footer_day0)
- ⊘ **Should this process exist?**: before you hand a process to a bot, check the process should
  exist at all. Ten evidence questions, six gates, and the first one that catches it decides.
  Runs in your browser, nothing you type leaves the page, no signup.
  [Free tool](https://www.kesslernity.com/tools/triage-floor?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=tool_triage_floor)
- 📘 **M365 Copilot Field Guide**: 29 interactive reference guides, a decision map and a failure
  triage table. Browser-readable, print-ready, no account.
  [kesslernity.com/guides](https://www.kesslernity.com/guides?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=footer_guides)
- 📺 **YouTube**: Copilot walkthroughs, agent builds, and what actually changed in the roadmap
  this month. [@Kesslernity](https://www.youtube.com/@Kesslernity?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=footer)
- 🏢 **Kesslernity on LinkedIn**: Copilot governance and rollout notes as they ship.
  [Company Page](https://www.linkedin.com/company/kesslernity/?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=footer)

**The other free Copilot repos**

- [awesome-copilot-cowork-skills](https://github.com/kesslernity/awesome-copilot-cowork-skills):
  37 Cowork skills, the direct sibling to this repo. Inbox triage, meeting prep,
  transcript-to-actions, and the 16-persona executive review suite.
- [awesome-microsoft-copilot-prompts](https://github.com/kesslernity/awesome-microsoft-copilot-prompts):
  500+ tested Copilot prompts, for the jobs that fit in one message and need no bot at all.
- [awesome-copilot-chat-agents](https://github.com/kesslernity/awesome-copilot-chat-agents):
  82 agents that run on the free Copilot Chat tier, no premium licence and no Cowork.
- [awesome-copilot-studio-agents](https://github.com/kesslernity/awesome-copilot-studio-agents):
  103 Copilot Studio agents, for when you want one governed agent for the org rather than a
  personal skill per person.
- [awesome-copilot-office-skills](https://github.com/kesslernity/awesome-copilot-office-skills):
  27 skills that run inside Copilot in Excel and Copilot in PowerPoint. Same `SKILL.md` shape, a
  different surface and a different install path.
- [awesome-copilot-agent-skills](https://github.com/kesslernity/awesome-copilot-agent-skills):
  Agent Skills for Copilot declarative agents and Cowork.

**Evaluating something other than Copilot?**

- [awesome-mistral-vibe-skills](https://github.com/kesslernity/awesome-mistral-vibe-skills?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=mistral_lane):
  137 Agent Skills for Mistral Vibe
- [awesome-mistral-vibe-agents](https://github.com/kesslernity/awesome-mistral-vibe-agents?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=mistral_lane):
  17 agent profiles, each one run through the loader first, because a broken profile is dropped
  in silence rather than reported
- [awesome-mistral-vibe-prompts](https://github.com/kesslernity/awesome-mistral-vibe-prompts?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=mistral_lane):
  49 prompts for Vibe Work, scheduled tasks and Chat

Same bar, a different runtime. Vendor-neutral is only worth claiming if you have read more than
one vendor's documentation.

**Rolling Copilot out for a team?**

🛒 Deployment kits, governance playbooks and the honest "when not to use it" guides, built so you
can do it without a consultant:
**[kesslernity.com/store](https://www.kesslernity.com/store?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=footer_store)**

Delivering Copilot work for clients? [Partner Practice](https://www.kesslernity.com/partners?utm_source=github&utm_medium=readme&utm_campaign=awesome-copilot-cowork-bots&utm_content=footer) licenses the kits for paid client work.

Independent. Not affiliated with Microsoft, xAI, Cursor or Mistral AI.

**Paid**

- **[Agent Instruction Block Design Guide](https://store.kesslernity.com/l/eyeauo/BLOCK12?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=paid_instruction_block)**
  ($19): twelve patterns for writing an instruction block, and the failure modes behind each one.
  The closest paid thing to what the `SKILL.md` files here are doing, for when your own one is
  not behaving. Code BLOCK12, 15% off until 31 December 2026: $16.15.
- **[The M365 Copilot Deployment Kit](https://store.kesslernity.com/l/kpfpi/KITORG26?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=paid_kit)**
  ($97): IT prerequisites, governance before you publish, a 90-day rollout roadmap, field guides
  and agent templates. Org-wide internal use is included in the price, not a seat upgrade.
- **[The Copilot Rollout Bundle](https://store.kesslernity.com/l/copilot-rollout-bundle/BUNDLEQ4?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=paid_bundle)**
  ($134): the Deployment Kit with The Real Cost of Copilot and the Honest Kit, which is $31 less
  than the three apart. Code BUNDLEQ4, 15% off until 31 December 2026: $113.90.

**Which one first:** the Design Guide if your bots misbehave, the Deployment Kit if you are taking Copilot to the whole tenant.

**Newsletter and a free course**

- 📬 **AI at Work** is a biweekly briefing on Microsoft Copilot and enterprise AI: verified news, tested prompts, and one honest insight. When something in this repo stops being true because Microsoft changed it, that is where the correction gets explained. **[Subscribe free](https://newsletter.kesslernity.com/?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=newsletter)**.
- 🎓 **AI Quick Start Essentials** is a free 35-minute course on using AI at work without creating a governance problem for someone else to find. **[Start the free course](https://trainings.kesslernity.com/?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=course)**: no credit card, you just need an account.


---

Contributions and corrections welcome. If something here contradicts Microsoft's documentation,
the documentation wins: open an issue and it gets fixed.

**Licence: MIT.** See [LICENSE](LICENSE).

*Built by [Mathieu Kessler](https://www.linkedin.com/in/mathieukessler) ·
[kesslernity.com](https://www.kesslernity.com/?utm_source=github&utm_medium=readme&utm_campaign=cowork_bots_repo&utm_content=byline)*

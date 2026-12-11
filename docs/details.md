# Background, install details and design notes

This page holds the detail that used to sit at the top of the README: where the designs come from, what Cowork needs and costs, the full install notes, why some bots are left out, and how the repository is laid out. The README now starts with the bots themselves.

[Back to the bot list](../README.md)

## Why the bots work this way

Cowork can send an email, post in Teams, create a document and run a multistep job while you are
not watching. That is useful and it is also the reason every bot here ships **read-and-prepare
first**, with sending, posting and deleting behind an approval you give each time. The governance
is not a disclaimer at the bottom of this file. It is the design.

The designs are adapted from patterns proven in **Grok Bot**, which is reached through X
Subscription tiers and Cursor plans and runs on Cursor-operated infrastructure. Credit where it is
due: their documentation's discipline, automate preparation before execution, define the no-data
case, create a routine only once failure cases are defined, is better than most material written
about Copilot. What changed in the move is set out honestly in
[docs/conversion-guide.md](./conversion-guide.md), including the four of their seven published
roles that **do not port at all**.

---

## What you need

- A **Microsoft 365 Copilot** license, and **Cowork enabled by your admin**. Since general
  availability that means usage-based billing switched on plus a **spending policy that selects
  Cowork**, in Microsoft 365 admin center, Copilot, Cost management. The per-agent allow list
  from the preview is deprecated.
- 🔴 **That policy is an access control, not only a budget.** Anyone in its scope can use Cowork
  however small the limit; a one-credit limit still grants access. Enforcement is asynchronous,
  so a cap is a boundary rather than an instant stop.
- Cowork bills **Copilot Credits**: model responses, tool and skill calls and browser tasks all
  count.
- Cowork is limited to **Anthropic-supported regions**.
- **Cowork runs on mobile; uploaded custom skills do not.** Install and run these on a laptop.

---

## Install a bot in about two minutes

1. Download the bot's `.zip` from [`dist/`](../dist/).
2. In Cowork, open **Customize** in the **left navigation**, then the **Skills** tab.
3. Select the arrow next to **Add**, then **Upload skill**, and choose the file.
4. Cowork validates it and saves it to your OneDrive at `/Documents/Cowork/skills/`.
5. **Start a new conversation.** Skills are discovered when a session begins, so one already open
   will not see it.

Then open the bot's `skill/references/config.md`, which is where the thresholds, names and
projects live. One skill serves many people because that file differs.

**Read before you upload.** Microsoft's own note: a skill runs as instructions to the AI, so
only upload skills from sources you trust, and Microsoft does not validate custom skills created
by users. Everything here is plain text; open the zip and read `SKILL.md` first. It takes about
two minutes.

**Test before you schedule.** Run a skill once on a quiet period and read what comes back before
anyone puts it on a clock. After editing `references/config.md`, re-upload or edit in place, then
start a **new** conversation: changes apply to new sessions only.

Full detail, including the manual OneDrive route: [docs/install.md](./install.md).

---

## Sending one to a colleague

[`guides/`](../guides/) holds a one-page PDF for every bot, written for someone who has never
heard of Cowork: what it is, what this bot does, the five steps to install it, and what it will
never do without asking. Start with
[`00-start-here.pdf`](../guides/00-start-here.pdf), or send
[`all-bots.pdf`](../guides/all-bots.pdf) for the lot.

They are generated from the `SKILL.md` files, so they cannot quietly drift from the skills they
describe. How that works, and the two blocks that are written by hand instead:
[guides/README.md](../guides/README.md).

---

## The budget nobody mentions

You can hold **50 custom skills** but only **25 scheduled prompts**. Skills are cheap, schedules
are scarce. Every bot here runs on demand, and a schedule is optional unless the bot card argues
for one. Installing all 23 costs under half your skill allowance.

---

## What is deliberately absent

Four of the seven published Grok Bot roles are not here, because they need a terminal, a staging
environment or an ad platform, and Cowork has none of those. The reasoning and the right
alternative tool for each is in [docs/portability.md](./portability.md).

Nine more were cut because **Microsoft already ships them**. Legal for Cowork carries 20 skills
including `extract-obligations-and-deadlines`; Sales for Cowork carries 9 including
`pipeline-prioritizer`. A contract-obligation bot here would be a worse copy of something already
in your tenant. Nine others were cut because they duplicate skills in
[awesome-copilot-cowork-skills](https://github.com/kesslernity/awesome-copilot-cowork-skills),
which is a sibling repository and the place to look for inbox triage, meeting prep and
transcript-to-actions.

A catalog is more useful when it says what it is not.

## The shape every bot passes

A workflow that survives past the demo has five marks, and a bot that fails three of them is not
in this repo:

- **One narrow job**, nameable in eight words
- **A recurring trigger**, or an honest "on demand"
- **An obvious definition of done**
- **Reviewable in seconds**
- **Silence as the success state**

That last one is required in every `SKILL.md` and tested in every `tests.md`. A bot that
manufactures a finding to look useful teaches its reader to stop reading it.

## Safety boundary

Nothing here advises using AI for safety authorisation: permit to work, lock-out tag-out, confined
space, job safety analysis, incident classification or inspection sign-off. AI prepares, people
decide. Those records live in systems Cowork cannot reach, and that is the correct arrangement.

---

## Repository

| Path | What |
|---|---|
| `packs/<pack>/<bot>/` | The bot: card, skill, prompts, examples, tests |
| `dist/` | Upload-ready archives, one per bot |
| `guides/` | A shareable one-page PDF per bot, plus a cover page and a bundle |
| `docs/` | Conversion guide, portability verdicts, governance, install, writing your own |
| `research/` | The verified facts behind every claim, with sources and access dates |
| `templates/bot-template/` | Copy-me skeleton |
| `tools/` | `lint_skills.py` validates and builds; `build_readmes.py` generates this table; `build_guides.py` renders the PDFs |

Contributions and corrections welcome. If something here contradicts Microsoft's documentation,
the documentation wins: open an issue and it gets fixed.

---

## Badges

[![GitHub stars](https://img.shields.io/github/stars/kesslernity/awesome-copilot-cowork-bots?style=flat-square)](https://github.com/kesslernity/awesome-copilot-cowork-bots/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](../LICENSE)
[![23 bots in 8 packs](https://img.shields.io/badge/bots-23%20in%208%20packs-blue.svg?style=flat-square)](../README.md#pick-a-bot-by-what-you-need-done)
[![One-page PDF per bot](https://img.shields.io/badge/guides-one%20page%20per%20bot-orange.svg?style=flat-square)](../guides/)

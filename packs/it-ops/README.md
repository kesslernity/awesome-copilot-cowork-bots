# IT & Ops

3 bots. Generated from the skills on disk by `tools/build_readmes.py`; do not edit by hand.

| Bot | What it owns | Guide |
|---|---|---|
| [`change-advisory-prep`](change-advisory-prep/) | Assembles the pack for the next change advisory board from the change requests, threads and documents already circulating, with the risk and rollback… | [PDF](../../guides/change-advisory-prep.pdf) |
| [`defect-intake-triage`](defect-intake-triage/) | Turns a reported problem in mail or Teams into a structured, ticket-ready intake with the evidence attached and the gaps named, then an Adaptive Card… | [PDF](../../guides/defect-intake-triage.pdf) |
| [`incident-digest`](incident-digest/) | Turns the mail and Teams traffic around an incident into a dated timeline with the open questions and who owns each. | [PDF](../../guides/incident-digest.pdf) |

## Installing this pack

Each bot is a separate archive. Download the ones you want from `dist/`, then in Cowork: **Customize** → **Skills** → the arrow next to **Add** → **Upload skill**. Cowork validates each file and writes it to your OneDrive.

The **Guide** column is a one-page PDF written for someone who has never used Cowork. Send it with the archive and they will not need to ask you anything.

This pack costs **3 of your 50 custom skills**. Scheduling is optional on every bot; each schedule you create costs one of your 25.

Optional, paid: if you edit a bot's `SKILL.md` for your own team and it stops behaving, the [Agent Instruction Block Design Guide](https://store.kesslernity.com/l/eyeauo?utm_source=github&utm_medium=pack_page&utm_campaign=cowork_bots_repo&utm_content=design_guide_pack_it_ops), $19, covers twelve patterns for writing an instruction block, and the failure modes behind each one. I am the author and the seller.

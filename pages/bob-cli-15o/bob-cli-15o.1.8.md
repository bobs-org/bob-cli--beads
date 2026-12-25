# Bead: bob-cli-15o.1.8 — Switch the live album

[Bead Pages](../README.md) / [bob-cli-15o.1](bob-cli-15o.1.md) / bob-cli-15o.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15o.plan.md) · **Assignee:** `bob-cli-15o.1.8` · **Size:** medium
**Created:** 2026-12-24 08:42:57 EST · **Closed:** 2026-12-25 08:12:20 EST
**Plan:** [202612/question\_root\_field.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md)

## Description

switch: update every computer, then change the question album and its four records in one vault commit after Bryan approves the exact diff. It edits only the vault, so it lands no repository commit.

## Notes

[2026-12-24T21:30:14Z · bob-cli-15o.1.8] Switch NOT done yet: the live vault is unchanged, waiting on the Mac. athena: bob 0.10.0+253.g5284715 installed with just install; bob-ledger-tools synced from bob-plugins 074396e4. apollo: same plugins synced; its first bob install was stopped by SIGTERM while the machine was low on memory (earlyoom prefers rustc there), so a retry waits for free memory. mac: offline (SSH timeout), so root-field, question-root and the plugin marker cannot be checked. Inventory: five records, not four; the fifth (the Keep limit question, filed Dec 24) answers sase_bob#^explain-gkeep-limit, so its root is sase_bob. The dev slice will therefore count 4, not 3, and job 1.

[2026-12-24T21:30:25Z · bob-cli-15o.1.8] Rehearsed in private clones of the vault with bob 5284715: one commit of 7 files, then albums sync (10 notes) deletes the four topic pages; second sync is empty; albums, records question, questions and areas checks are clean; dry runs of both answered questions (critique-sase-recipes, q-question-task-edits) report nothing missing; podcasts and quotes unchanged. An edited record stops it before any write, and a failed check puts every file back. Kit: /home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/24/20261224084510/question-root-switch (prepare.py, make_gate.py, switch, rehearse.sh, verify.sh). Mac app: CI run 51667602566 for 2e5fd29 failed only because GitHub gave it no Mac runner; the same tree passed run 51661521376.

[2026-12-24T21:36:41Z · bob-cli-15o.1.8] Properties check, done in a scratch Obsidian on the rehearsed album: root shows as a text property holding a clickable link, in the note and in the Properties sidebar, with no type warning. sase_blog's root: true still shows as a checkbox. question.base groups by root (checked in the All Questions view). Apollo's install now waits under that machine's compile rule (13 GB free, one large compile at a time): ~/.cache/bob-switch/install.sh there, log beside it, ends with exit=0. NEXT: once the Mac is updated and reachable, run bob-host-currency for all three, check BobGitCommit in the Mac app contains 2e5fd291, then rebuild the manifest with prepare.py, rehearse, run make_gate.py, and open the gate.

[2026-12-25T12:39:54Z · bob-cli-15o.1.8--1] Dec 25: Mac is updated and passes root-field, question-root and the plugin marker (bob 0.10.0+259.g8996147); its Bob Mac Capture is BobGitCommit 2e5fd291 and running. athena passes all four checks. apollo's overnight retry failed at the link step because the killed first build left damaged incremental files; cleared bob-obsidian's local-install artifacts and rebuilding. Manifest rebuilt from today's vault is byte-identical to the Dec 24 one. Rehearsed again in private clones, including the exact embedded gate command: switched with no problems, every done-when check clean, drift stops before any write, a bad root puts every file back. dev slice counts 4, job 1. No epic symbols. Kit is now /home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/25/20261225072651/question-root-switch.

[2026-12-25T12:42:10Z · bob-cli-15o.1.8--1] All three computers now pass bob-host-currency (rc=0); apollo is on 0.10.0+253.g5284715. Live album unchanged and identical to the rehearsed manifest. Approval gate with the exact diff created; the switch itself runs when Bryan approves it.

[2026-12-25T13:12:20Z · bob-cli-15o.1.8--2] Switched the live question album from topics to roots after Bryan approved the exact diff: vault commit 25dc4718f (question.md, question.base, five records), then albums sync 41f0fc229, which deleted the four topic pages. Verified on the live vault: roots are bob, sase_bob, sase_bob, dev, job_2026; no record keeps topic or area; albums check, records check question, questions check and areas check are clean; a second sync changes nothing; the album walks and indexes by root; dev slice counts 4 and job 1 (five records, not the plan's four and three); dry runs of bob questions file on sase_bob#^critique-sase-recipes and #^q-question-task-edits report nothing missing. athena, apollo and the Mac all have both commits, and the same checks pass on each. The sync also refreshed three sase_blog_zettel track pages that were behind a Mac edit from 07:43; unrelated to the switch. podcasts and quotes still walk by area. Properties sidebar result is in note 3. Backup of the old files: athena ~/.local/state/bob-cli/question-root-switch/20261225-080856. Removed ~/.cache/bob-switch on apollo. No epic symbols, no repository commit.

## Dependencies

- **Depends on:** [bob-cli-15o.1.6](bob-cli-15o.1.6.md) ✓ · ⧖ 2026-12-24
- **Depends on:** [bob-cli-15o.1.7](bob-cli-15o.1.7.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15o.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15o.1.8.md) | [bob-cli-15o.1.8](bob-cli-15o.1.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15o.1.7--1][1] | Check whether the next phase is waiting on this one | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15o.1.7.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-152.1.7 — Mac cards and pickers for note destinations

[Bead Pages](../README.md) / [bob-cli-152.1](bob-cli-152.1.md) / bob-cli-152.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-152.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-152.plan.md) · **Assignee:** `bob-cli-152.1.7` · **Size:** medium
**Created:** 2026-12-23 14:47:58 EST · **Closed:** 2026-12-24 13:21:38 EST
**Plan:** [202612/transfer\_tasks\_into\_notes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/transfer_tasks_into_notes_1.md)

## Description

mac: bob-mac-capture renders note destinations with their emoji, shows Link and `stays Ready` for readings, picks records without field entry, and places the new section cards.

## Notes

[2026-12-24T13:47:19Z · bob-cli-152.1.7] PROPOSED FOLLOW-UP: a transfer written as one list bullet is filed as text — `- @dev+noodle > @lab#ideas` dry-runs as a notebook_note whose text is "- @dev+noodle >", and `> @work` as a new task with that text, while the same line without the bullet is a task_merge/task_move. Seen with bob-cli 72f190ee6 (grammar 62) in a scratch vault; not caused by this phase.

[2026-12-24T13:47:27Z · bob-cli-152.1.7] PROPOSED FOLLOW-UP: the Mac route menu after `>` closes on the first letter typed — `> @` lists every destination, but `> @q` asks for nothing, as before this phase. Asking Bob per key would break decisions:capture-keystrokes-have-latency-budgets (complete-transfer-route p50 is about 450 ms), so it needs a local filter over the rows Bob returned for `> @`, or a faster Bob lane.

[2026-12-24T14:11:49Z · bob-cli-152.1.7] Progress: the Mac work is written and uncommitted in bob-mac-capture; the required Scripts/macos-ci-check runs next through a monitor. A relaunch at 08:52 EST cleared the checkout before the first CI run started; the work was restored from the SASE rescue patch 20261224T135257Z-ws10-linked-bob-mac-capture-efaf06f6. Added since: section cards for several items sent to one notebook now stay with their own source (matched by note title and bullet block ID, not by line), with two fixtures from bob-cli f4ceee3f8.

[2026-12-24T15:43:27Z · bob-cli-152.1.7--1] Progress: the first Scripts/macos-ci-check (run 51602107563) had one red test, DrawerHeaderDesignTests.testDrawerHeadersKeepVerbatimTitles, which still expected the drawer title "FUTURE WORK"; the regenerated drawer-merge fixture carries the current Bob title "Future Work". Expectation updated; every other test, lint, bundle and launch step was green. The work is uncommitted in the workspace #0 checkout of bob-mac-capture, with a backup in the run artifacts 20261224101442/mac-work (base.txt, tracked.patch, untracked.tar). A second macos-ci-check follows through a monitor.

[2026-12-24T16:44:29Z · bob-cli-152.1.7--2] Progress: the second Scripts/macos-ci-check passed (run 51618929188); its tree fa23cd11a8533ef8fc7a90ab1638e85bbb438eef is exactly the tree being committed, and origin/master had not moved from f2189e95. The commit lands from this turn through /sase_final, and Scripts/macos-ci-check --landed follows through monitor 16wq9dtfm766. The bead stays open until that run is green.

[2026-12-24T18:21:29Z · bob-cli-152.1.7--3] PROPOSED FOLLOW-UP: `sase stitch create` added an empty bead store to a linked repo's commit. bob-mac-capture f9bdd1e21 carries sdd/beads/{beads.db,config.json,issues.jsonl} (two empty files and a default config). They were written at 16:45:04 UTC, after the turn ended and before the create_commit step at 16:45:05; they are in neither the submitted dirty paths nor the tree CI tested before landing. Impact: `sase bead list` run from bob-mac-capture now answers "No issues found"; the app, its build and its tests are unaffected. Likely source, not pinned: bead code run with the linked repo as cwd reaches get_project() in sase src/sase/bead/cli_common.py, which creates a missing store. Two parts: fix that in sase, then remove sdd/ from bob-mac-capture. Removing it first may not last, since the cleanup commit goes through the same step. Without sdd/, the tree is again fa23cd11, which passed run 51618929188.

[2026-12-24T18:21:38Z · bob-cli-152.1.7--3] Verified: landed as bob-mac-capture f9bdd1e219de295409a3e0ccf53edf578eb60332, the head of origin/master when checked. Scripts/macos-ci-check --landed passed on that SHA (run 51627622345): build, both test halves, shard comparison, Swift format lint, bundle, plist and signature, launch smoke test, install and reinstall, and the scripts job. Before landing, Scripts/macos-ci-check passed (run 51618929188) on tree fa23cd11a8533ef8fc7a90ab1638e85bbb438eef. The landed tree is 5a0433e0db288cf4cf2860d974294d518f3ef355; a diff shows it differs only by three stray sdd/beads files that the commit step added (see the PROPOSED FOLLOW-UP note). Earlier turns of this phase also passed the 4,072 portable tests, the Mac bundle and type-check, docs-check and check-scripts on these sources. Three PROPOSED FOLLOW-UP notes are left for the epic to triage.

## Dependencies

- **Depends on:** [bob-cli-152.1.5](bob-cli-152.1.5.md) ✓ · ⧖ 2026-12-23
- **Depends on:** [bob-cli-152.1.6](bob-cli-152.1.6.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-152.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-152.1.7.md) | [bob-cli-152.1.7](bob-cli-152.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@f9bdd1e`](https://github.com/bobs-org/bob-mac-capture/commit/f9bdd1e219de295409a3e0ccf53edf578eb60332) | feat(capture): show and pick note destinations after \`\>\` | [bob-cli-152.1.7](bob-cli-152.1.7.md) | 2026-12-24 11:45:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-152.1.7--2][1] | Confirm scope and state before landing the Mac work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-152.1.7.md

<!-- sase:referenced-by:end -->

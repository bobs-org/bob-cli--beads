# Bead: bob-cli-13d.1.5 — Memory records, deploy and live check

[Bead Pages](../README.md) / [bob-cli-13d.1](bob-cli-13d.1.md) / bob-cli-13d.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13d](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13d.md) · **Assignee:** `bob-cli-13d.1.5` · **Size:** small
**Created:** 2026-12-22 14:21:40 EST · **Closed:** 2026-12-23 02:59:23 EST
**Plan:** [202612/gmail\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gmail_review_group.md)

## Description

rollout: make the accepted memory edits, confirm the deployed versions, compare Rust with Obsidian on real data, and write the check steps for Bryan.

## Notes

[2026-12-23T00:01:08Z · bob-cli-129.1.land--4] Athena vault state for the rollout, from the bob-cli-129.1 landing (2026-12-22 23:56 UTC): bob-navigation-hotkeys is now 2.122.1, clean 0d00aeff. bob-ledger-tools is still 1.193.0 (bytes of 1ebd4395), so athena has no GMAIL group yet. An ordinary dry run of 1.194.0 from 0d00aeff is accepted without -F; I left it to this phase. The installed bob on athena was 0.10.0+168.g453140b, which lacks 78ffda25f. block-id-prompt is also behind (1.47.0, source 1.48.0), so the --deployed-vault gate fails its pre-check until both are synced.

[2026-12-23T07:59:03Z · bob-cli-13d.1.5] Memory: added decisions:gmail-tasks-walk-in-their-own-group; marked recurring-occurrences-walk-when-due and review-attention-follows-the-walk superseded in part (only their list of nine groups); corrected glossary task-freshness and morning-gtd-review-footer. Republished with sase memory init and bob-docs gen. Also fixed the interim statements in docs/freshness.md that note 1 on bob-cli-13d.1.1 asked for (namespace v15, rollout log, Alt+P chip), so that follow-up is done.
Deployed, seen 2026-12-23 about 08:00 UTC: bob with GMAIL (78ffda25f) on apollo and athena (0.10.0+174.gd2e9eba) and the Mac (0.10.0+180.g0fb85ee). Ledger tools with gmailTier on apollo and athena (1.198.0) and the Mac (1.196.0); navigation 2.126.0, 2.125.0 and 2.122.1. I synced nothing: the plugins were already there, and other agents hold newer builds on apollo.
Not deployed: the Mac app is still 562830e3, before 790c7073, so it paints a GMAIL-first s mark in the accent color, not red, until Bob Mac Capture is updated.

[2026-12-23T07:59:12Z · bob-cli-13d.1.5] Rust against the deployed ledger-tools 1.198.0 main.js, run in Node on copies of the notes with a stubbed Obsidian and Tasks cache: rows, order, groups, base groups, due dates, decide, mail facts and totals are all equal. Real vault: 63 rows today (1 GMAIL: job.md:38, a reply), 78 at 2026-12-29 and 80 at 2027-01-20 (2 GMAIL each). Scratch vault: 17 rows covering all ten groups and all five movable base groups. No daily note existed for 2026-12-23, so rows planned for today were not part of the real comparison. bob walks on the real vault: 63 due, 57 commitments, PRE first.
NOT DONE: no check in a live Obsidian. Steps for Bryan, after reloading Obsidian:
1. Label an email bob and let it sync. ]s lands on it in GMAIL, after PRE and before NEW.
2. Press Ctrl+Alt+F. The row leaves GMAIL, and the envelope count drops by one.
3. Let a reply arrive on a Next email task you confirmed on an earlier day. It walks in GMAIL, and Alt+N still releases it.
4. [S and ]S stop at GMAIL.

[2026-12-23T07:59:23Z · bob-cli-13d.1.5] Accepted memory edits made and republished; docs/freshness.md now describes the shipped v15 group. Rust and the deployed ledger-tools 1.198.0 evaluator agree on every row, order, group and total on the real vault (3 dates) and a scratch vault with all ten groups. just docs-check gates pass, run with the installed bob (0.10.0+174) instead of a fresh build; no Rust changed. bob and both plugins carry GMAIL on apollo, athena and the Mac. Not done: live Obsidian check (steps in the notes); the installed Mac app (562830e3) predates the red GMAIL mark.

## Dependencies

- **Depends on:** [bob-cli-13d.1.3](bob-cli-13d.1.3.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13d.1.4](bob-cli-13d.1.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13d.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.5/README.md) | [bob-cli-13d.1.5](bob-cli-13d.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`238b9d8`](https://github.com/bobs-org/bob-cli/commit/238b9d85db7c1dd3873f50b60d7d2432b76fc8f1) | docs(freshness): record why due email tasks walk in GMAIL | [bob-cli-13d.1.5](bob-cli-13d.1.5.md) | 2026-12-23 03:00:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.land--4][1] | Confirm follow-up beads before writing the bob-cli-129.1 close note | 2 |
| read-by | [agent:bob-cli-13d.1.5][2] | Confirm the close | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-129.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.5/README.md

<!-- sase:referenced-by:end -->

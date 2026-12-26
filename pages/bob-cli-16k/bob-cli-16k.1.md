# Bead: bob-cli-16k.1 — Raise the REVIEW limit, give it a walk group, and split the lane sections

[Bead Pages](../README.md) / [bob-cli-16k](README.md) / bob-cli-16k.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16k.md) · **Assignee:** `bob-cli-16k.1.land`
**Created:** 2026-12-25 08:28:28 EST · **Closed:** 2026-12-26 17:56:30 EST
**Plan:** [202612/better\_review\_lane.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/better_review_lane.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/better_review_lane.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/better_review_lane.md

<!-- sase:links:end -->

## Description

The REVIEW limit is 13. Tasks waiting on Bryan's review walk together in their own REVIEW group in `]s`. Area and project notes keep Review, In Progress, and Next tasks under three separate headings instead of one. No task line changes, no task becomes due or stops being due, and the new headings can be turned on and off without damaging a note.

## Notes

[2026-12-25T18:12:45Z · bob-cli-15m.1.land] DISCOVERED ISSUE: bob-cli's CI and Release runs fail in the package job since 080a0cad1 (bob-cli-16k.1.2), so no version can ship. Error: 'test-only file included; exclude it in Cargo.toml: src/native/freshness/vector_vault.rs'. That commit added the file as a test-only module, and Cargo.toml's exclude list does not name it. Seen in CI runs 51818103354 (787df3594) and 51820322410 (77eacbfde) and Release run 51821458761. The last green CI was a4f45e78c. Reproduce with: just package-check. Found by the bob-cli-15m.1 land agent.

[2026-12-26T22:55:52Z · bob-cli-16k.1.land] FOLLOW-UP TRIAGE and landing record (bob-cli-16k.1.land, 2026-12-26). Every phase note was read. No NO COMMIT entries, no epic symbols, and bob-cli has no symvision recipe.

NOTE 1 ABOVE, FIXED IN THIS LANDING: the package job failed because Cargo.toml still packed the test-only src/native/freshness/vector_vault.rs from 080a0cad1. It is now excluded. just package-check passes at a86803d0d and again at 0f6507867.

FILED: bob-cli-18b (.5 note 1, "confirmed N days ago" across a month end), bob-cli-18c (.8 note 1, O above a task in a later topic), bob-cli-18d (.6 note 1, PDF topic headings), bob-cli-18e (.7 note 3, 15 config reads per capture preview), bob-cli-18f (.9 note 3, Mac build retry never runs), bob-cli-18g (.9 note 5, bob tick "no changes"), and bob-cli-18h (from the plan: make the split the only layout and drop the switch), snoozed to 2027-01-09. All but 18h are older than the epic, and the first six were reproduced or confirmed in source first.

EVIDENCE ADDED INSTEAD OF FILING: bob-cli-sh (.5 note 2), bob-cli-13t (.7 note 4), bob-cli-w5 (.3 note 2, .5 notes 3 and 5, .8 note 3), bob-cli-12q (.3 note 2, .8 note 3).

DECLINED: .2 note 1 (gkeep unused import), already fixed by 405e77300 under bob-cli-17v.

OTHER BEADS: closed bob-cli-16d as delivered here. bob-cli-16e stays open, with a note that REVIEW rows carry base_tier pending.

[2026-12-26T22:56:30Z · bob-cli-16k.1.land] Verified every phase in source, tests and the live vault, then integrated with later work.

SCOPE: chezmoi has max_review 13 and split_lane_sections true, and bob plan reports 13. Both engines regroup due waiting tasks into REVIEW before PENDING (walk_place = before_pending) and leave base_tier pending. freshness_in_review and task_settle vectors are byte-identical in bob-cli and bob-plugins. Memory edits are the four decision records and two glossary terms that were authorized, and they match the code.

CHECKS: sase tool run check 9e936304a773ae73a672289de9217c14 passed at a86803d0d plus the Cargo.toml fix. just docs-check passed. 874 REVIEW, freshness, settle, open-line and walk tests pass in bob-plugins at cd6184a0, with build:check. I looked at the REVIEW footer renders in light, dark and narrow widths. The preview's 12 failures are all n-create (bob-cli-sh).

LIVE VAULT, read-only: the 118 converted notes have no old heading left. A dry run at 17:51 EST proposed one move, in sase.md, to Review, because the sase-255 agent had returned a minute earlier. That is the planned lag, not a repeat conversion.

INTEGRATION: read the bob-cli, bob-plugins, bob-mac-capture and chezmoi commits since 080a0cad1. The later task filing, due-keep, WIP badge, dash REVIEW and landing-hold changes already use base_tier or the shared grouping code, so nothing needed changing. Fixed here: the package job, broken by this epic's vector_vault.rs (note 1).

NOT GREEN, not from this epic: macOS unit fails on bob-cli-14e. The Mac app's run for a9de7354 failed three hosted panel tests that do not touch the s mark. No later Mac app master run has passed yet, two of them for lack of a runner.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16k.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.land/README.md) | [bob-cli-16k.1](bob-cli-16k.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9fbb8fc`](https://github.com/bobs-org/bob-cli/commit/9fbb8fc7bc948f4f5f4ff4c8785730e1e0a61c11) | fix(package): leave the REVIEW test vault out of the published crate | [bob-cli-16k.1](bob-cli-16k.1.md) | 2026-12-26 17:57:51 EST |
| bob-cli--plans | [`bob-cli--plans@7e3d21c`](https://github.com/bobs-org/bob-cli--plans/commit/7e3d21c4ecd556ce672cdbe43f63c812f326e61d) | docs(plans): mark the REVIEW lane epic done | [bob-cli-16k.1](bob-cli-16k.1.md) | 2026-12-26 17:58:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16k.1.2][1] | Need epic notes and sibling phase context | 1 |
| read-by | [agent:bob-cli-16k.1.5][2] | Notes from upstream phases for walk_ledger | 1 |
| read-by | [agent:bob-cli-16k.1.6][3] | Need sibling phase states and notes | 1 |
| read-by | [agent:bob-cli-16u.1.10][4] | Check whether a phase already copies the task_settle fixtures to bob-plugins | 2 |
| read-by | [agent:bob-cli-17p.1.land][5] | Check whether its notes already record the package failure | 1 |
| read-by | [agent:research.bob-cli-16m.final][6] | Check overlap between the in-progress REVIEW lane epic and the Ctrl+Enter review design | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16u.1.10/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.bob-cli-16m.final/README.md

<!-- sase:referenced-by:end -->

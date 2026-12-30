# Bead: bob-cli-1aq.1.4 — Say when the bead's task is closed

[Bead Pages](../README.md) / [bob-cli-1aq.1](bob-cli-1aq.1.md) / bob-cli-1aq.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1aq--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.md) · **Assignee:** `bob-cli-1aq.1.4` · **Size:** medium
**Created:** 2026-12-30 01:12:42 EST · **Closed:** 2026-12-30 16:20:06 EST
**Plan:** [202612/bead\_task\_search.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bead_task_search.md)

## Description

closed_count: count closed matches on an Open miss in the four pickers sharing the scope cache, offer Command-X, then write the decision record if approved.

## Notes

[2026-12-30T19:42:21Z · bob-cli-1aq.1.4--1] Precommit verification passed (monitor vfn57fhejxtk). Real-vault release counts agreed with the Closed picker rows in all 60 comparisons per picker. Warm p95 against the 16 ms budget was 5.16 ms for Link to Task, 6.88 ms for Go To Tasks and 9.00 ms for Links To (6,595 rows each), and 2.25 ms for Linked From (746 editable rows). First background counts including index construction took 99–429 ms. Mac scratch bundle and typecheck-tests passed. Portable suite ran 4,201 tests with 2 skipped and 0 failures. All 450 docs tests and docs-check passed. Precommit CI https://github.com/bobs-org/bob-mac-capture/actions/runs/52816404728 passed both test shards, formatting, bundle, launch, install and scripts. Verified the current Mac tree matches 3575f53393db75216c506a49c87078f5b8926ea4. Awaiting --landed before closing.

[2026-12-30T21:19:58Z · bob-cli-1aq.1.4--3] PROPOSED FOLLOW-UP: Investigate the intermittent clipboard status timeout in CaptureClipExpansionHostedTests.testACopyDuringTheReadKeepsTheStar. In https://github.com/bobs-org/bob-mac-capture/actions/runs/52826345506/job/163524588955 line 194 timed out after 6.137 s waiting for "The clipboard changed". The remaining assertions and CaptureClosedMatchTests passed. The test exercises clipboard expansion without opening a task picker. The macOS retry passed on the unchanged 84acdfee commit (job 163553265029). Check the timing of the status update relative to the next parse.

[2026-12-30T21:20:06Z · bob-cli-1aq.1.4--3] Verified the four pickers now offer Command-X with a closed match count when Open has no matches. The approved decision landed in bob-cli e3eda07ca567ad7c9733fa29201268100d68ddc2. Scripts/macos-ci-check --landed 84acdfee8a29fb8157c22a5a3a6e07bee54ce36a exited 0 (monitor zpj7mfv0yxvx) on the pushed Mac commit’s own master run https://github.com/bobs-org/bob-mac-capture/actions/runs/52826345506. No precommit result was reused. Attempt 1 failed only on the clipboard test timeout in shard 2. Rerunning failed jobs on the same SHA passed on attempt 2 (macos job 163553265029). Both test shards, scripts and every required step passed. Both checkouts are clean on origin/master. Note #1 records the 240 matching counts, warm p95s below 16 ms and other verification. No epic-symbol entries or outstanding required checks.

## Dependencies

- **Depends on:** [bob-cli-1aq.1.2](bob-cli-1aq.1.2.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [bob-cli-1aq.1.3](bob-cli-1aq.1.3.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1aq.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.1.4.md) | [bob-cli-1aq.1.4](bob-cli-1aq.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e3eda07`](https://github.com/bobs-org/bob-cli/commit/e3eda07ca567ad7c9733fa29201268100d68ddc2) | docs(decisions): record how task search ranks and displays agent IDs | [bob-cli-1aq.1.4](bob-cli-1aq.1.4.md) | 2026-12-30 14:43:53 EST |
| bob-mac-capture | [`bob-mac-capture@84acdfe`](https://github.com/bobs-org/bob-mac-capture/commit/84acdfee8a29fb8157c22a5a3a6e07bee54ce36a) | feat(pickers): count closed matches when no open task matches | [bob-cli-1aq.1.4](bob-cli-1aq.1.4.md) | 2026-12-30 14:44:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1aq.1.4--1][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.1.4.md

<!-- sase:referenced-by:end -->

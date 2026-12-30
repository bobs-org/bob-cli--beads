# Bead: bob-cli-1aq.1.3 — Bead search in every capture panel task picker

[Bead Pages](../README.md) / [bob-cli-1aq.1](bob-cli-1aq.1.md) / bob-cli-1aq.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1aq--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.md) · **Assignee:** `bob-cli-1aq.1.3` · **Size:** medium
**Created:** 2026-12-30 01:12:42 EST · **Closed:** 2026-12-30 12:32:24 EST
**Plan:** [202612/bead\_task\_search.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bead_task_search.md)

## Description

mac_search: decode agent_ids, match them in all task pickers and the Move and Pull-In cards, lift the task title limit, and pin the matched ID on the row.

## Notes

[2026-12-30T15:18:57Z · bob-cli-1aq.1.3] Speed on the Mac (release build, real replies, before → after, p95 per key for "sase-281" / "implementation"). 749-row ((: 16.6 / 13.7-15.3 → 9.4 / 7.5 ms (one loaded round 18.1 / 9.3). Complete: 12-14 → 8.5-9.1 ms. Task Link, Go To, Parent: 8-17 → 7-12 ms. Move card, 134 rows: 12-17 → 4.4 ms. Index build for 749 rows: about 65 → 45 ms. The gain comes from index entries that are no longer copied while sorting. The Mac was under load, so rounds vary. Not measured: first paint and settled preview in the running app with Scripts/capture-perf-report, because agents may not install the app there.

[2026-12-30T15:19:07Z · bob-cli-1aq.1.3] PROPOSED FOLLOW-UP: Filtering a full closed-history list is still over the 16 ms key budget — on the Mac, ((  Closed (6,566 rows) took p95 50-72 ms and a dependency reply with history (7,315 rows) 65-149 ms per key. Both were slower before this phase (68-222 and 122-200 ms), so it is not a regression. Most of the time goes to building a full row, with its spoken label, for every match; build rows only for what the list draws.

[2026-12-30T15:19:16Z · bob-cli-1aq.1.3] PROPOSED FOLLOW-UP: Measure capture panel first paint (100 ms) and settled preview (150 ms) with Scripts/capture-perf-report after Bryan installs the build with agent search — the phase could only measure decoding, index build and filtering in a scratch build.

[2026-12-30T17:32:24Z · bob-cli-1aq.1.3--2] Verified: bob-mac-capture commit 2a588094 (feat(pickers): find a task by its agent or bead in every task picker) is origin/master. Scripts/macos-ci-check --landed exited 0: its tree 1f56fb4c is identical to the one that passed every required macOS step in run 52779451799 (build, both test halves, format, bundle, launch smoke test). CI renders of the Link to Task picker and Move card were looked at and are right. No epic symbols left. Master's own run 52794426845 first ended red only because GitHub never gave the macos job a runner (no step ran); that job was rerun and was queued at close, so the landed bundle stamp is not yet checked. Not verified: nobody rendered the Pull-In card or its reason rows; first paint and settled preview were not measured (note 3).

## Dependencies

- **Depends on:** [bob-cli-1aq.1.1](bob-cli-1aq.1.1.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1aq.1.4](bob-cli-1aq.1.4.md) ◐ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1aq.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.1.3.md) | [bob-cli-1aq.1.3](bob-cli-1aq.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@2a58809`](https://github.com/bobs-org/bob-mac-capture/commit/2a5880940d4201aeaec605a07d59be72237478c1) | feat(pickers): find a task by its agent or bead in every task picker | [bob-cli-1aq.1.3](bob-cli-1aq.1.3.md) | 2026-12-30 11:42:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1aq.1.3--1][1] | Confirm status and notes before landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1aq.1.3.md

<!-- sase:referenced-by:end -->

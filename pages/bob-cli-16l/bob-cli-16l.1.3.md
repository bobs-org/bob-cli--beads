# Bead: bob-cli-16l.1.3 — Let bob file tasks with no ID and report exactly what it wrote

[Bead Pages](../README.md) / [bob-cli-16l.1](bob-cli-16l.1.md) / bob-cli-16l.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-16l.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-16l.plan.md) · **Assignee:** `bob-cli-16l.1.3` · **Size:** medium
**Created:** 2026-12-25 09:40:13 EST · **Closed:** 2026-12-25 13:08:26 EST
**Plan:** [202612/send\_task\_from\_obsidian\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/send_task_from_obsidian_1.md)

## Description

contract: bob-cli feat(task-merge) accepting `note@hex8` sources for note destinations, and adding planned paths, before and after hashes, final line numbers, and a one-line summary to the JSON.

## Notes

[2026-12-25T17:37:26Z · bob-cli-16l.1.3] PROPOSED FOLLOW-UP: capture reports merges[].target.line from before settling — `bob capture "@a+x > …"` into a section whose note also regroups its Tasks prints the pre-settle line (scratch vault: reported 14, heading really on 21). `bob task merge` now settles its lines through task_settle line_map (settle_lines in src/native/task_merge/command.rs); capture/transfer.rs could reuse it.

[2026-12-25T18:08:26Z · bob-cli-16l.1.3] Landed scope: `bob task merge` takes note@hex8[~N] sources for note destinations (temporary in-memory ID, stripped before settle/write; keep_without_id=yes, fallback not needed). JSON, additive to schema 1: planned_paths, write_images, summary, merges[].source.key, landing, retired, and target.line after settle. New refusals: merge_source_needs_id (task/drawer destination) and merge_source_twin_filed (an equal task without an ID is already merged into that place, since cancelling one twin can pass its key to the other).
Verified: `sase tool run check` succeeded (run c276f26046f7dda20caf93e811908413); unit suite rerun directly 11354 passed, 0 failed, 6 ignored; `just docs-gen` and `just docs-check` passed; scratch-vault run of the new binary matched reported lines to the file (heading 21, landing 24, retired 16; installed bob said 14 for the heading). Mac decoder (CaptureTransferMerge) and the plugin merge API read by code inspection only: both ignore unknown fields. Live vault untouched. Base 2b756907c; origin/master is 3 commits ahead with no overlapping files, patch applies cleanly, but tests were not rerun on top of them.

## Dependencies

- **Depends on:** [bob-cli-16l.1.1](bob-cli-16l.1.1.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16l.1.4](bob-cli-16l.1.4.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16l.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.3/README.md) | [bob-cli-16l.1.3](bob-cli-16l.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`daa7b90`](https://github.com/bobs-org/bob-cli/commit/daa7b907347168d78d7806fde9bb8e6a9fce7cc7) | feat(task-merge): file tasks without an ID and report every write | [bob-cli-16l.1.3](bob-cli-16l.1.3.md) | 2026-12-25 13:09:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16l.1.3][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-16l.1.4][2] | Previous phase's notes on the bob contract | 1 |
| read-by | [agent:bob-cli-16l.1.5][3] | Need prior phase results and notes for the picker phase | 1 |
| read-by | [agent:bob-cli-16l.1.6][4] | Need prior and later phase notes for the preview phase | 1 |
| read-by | [agent:bob-cli-16l.1.7][5] | Need earlier phase notes before the tasks phase | 1 |
| read-by | [agent:bob-cli-16l.1.8][6] | Need what earlier phases built so the docs match | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16l.1.8/README.md

<!-- sase:referenced-by:end -->

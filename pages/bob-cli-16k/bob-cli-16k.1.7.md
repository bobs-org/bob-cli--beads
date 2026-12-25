# Bead: bob-cli-16k.1.7 — Connect the section switch and agent facts to Bob's writers

[Bead Pages](../README.md) / [bob-cli-16k.1](bob-cli-16k.1.md) / bob-cli-16k.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16k.md) · **Assignee:** `bob-cli-16k.1.7` · **Size:** medium
**Created:** 2026-12-25 08:28:31 EST · **Closed:** 2026-12-25 15:23:15 EST
**Plan:** [202612/better\_review\_lane.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/better_review_lane.md)

## Description

sections_writers: wire plan.split_lane_sections and guarded agent lookups into settlement, reconcile, archive and reroll. Verify writer parity and preview speed, then document the switch and reconcile output.

## Notes

[2026-12-25T19:44:38Z · bob-cli-16k.1.7] LANE COST (capture --dry-run, decisions:capture-keystrokes-have-latency-budgets). `scripts/dev/bench_capture -o dry-run-note-edit` on apollo (Linux floor, not Mac acceptance), before = 77eacbfde, after = this phase, 6 alternating rounds x 20 runs, fixture note with 20 agent-linked [/] tasks, a 20 KB config and 27-line agent frontmatter (both sized like the live ones):
- switch unset: p50 39.0 -> 39.6 ms, p95 48.3 -> 53.2 ms (+10%)
- split_lane_sections true: p50 41.3 -> 44.7 ms, p95 49.2 -> 57.5 ms (+17%)
A 300-run randomized comparison agrees: p95 +6% unset, +11% split. The added cost is one config parse, plus about 70 us or more per linked agent note, only for [/] tasks in a split section. The host was shared, and identical copies of one binary differ by about 1 ms. An earlier build parsed the config twice and measured p95 +31% on a tiny fixture; one parse fixed that.

[2026-12-25T19:44:59Z · bob-cli-16k.1.7] API FOR LATER PHASES: src/native/lane_facts.rs `LaneFacts` is the one reader of plan.split_lane_sections and of linked agent notes; `SettleContext` wraps it. A writer must guard what it read: add `reads()` to its WritePlan inputs with `push_new_inputs`, or call `check_reads()` just before the swap. `settle_plan_notes` returns the reads apart from the notes so the compiler flags a writer that drops them. Vault sync (`vault_block_merge`) keeps layouts and treats agents as unknown on purpose. Reconcile JSON: `grouped_task_sections[]` gains `review`, `in_progress`, `next` (null while joined), and `moved_blocks[].destination` uses those names in the split layout. A bad switch value makes `bob plan` exit 2; every other command warns once and keeps the layout. `bob snooze drop` edits only the daily note, so it does not regroup the task's note.

[2026-12-25T19:45:21Z · bob-cli-16k.1.7] PROPOSED FOLLOW-UP: `bob capture --dry-run` parses the config 14 times per preview — strace on 77eacbfde shows 14 opens of the config for one `@work+ship TODO: verify` dry run. With a 20 KB config (the live one is 22 KB) the preview takes p50 48 ms, against 21 ms with a one-line config on the same vault, so more than half of a settled preview is repeated config parsing. Reading it once per run would speed up every capture lane. This phase added one parse and did not touch the other 14.

[2026-12-25T19:45:32Z · bob-cli-16k.1.7] PROPOSED FOLLOW-UP: `scripts/dev/bench_capture` copies the whole live Bob cache for every binary — `seed_private_cache` copied 1.3 GB on apollo, so 5 samples of a 20 ms lane took 112 s. Pointing XDG_CACHE_HOME at an empty folder cut that to 3 s with the same p50. It could seed only the namespaces of the vault under test, or skip seeding when BOB_DIR is not the live vault.

[2026-12-25T20:23:15Z · bob-cli-16k.1.7] plan.split_lane_sections and guarded agent lookups now reach settlement, reconcile, archive, reroll and every other bob-cli note writer; docs cover the switch and the reconcile JSON. Verified: `sase tool run check` 838ca09860bb213efc41b31e27ffa17d exit 0 on the final tree, rebased onto ba39a3ba3 (library 11399 passed, 0 failed, 6 ignored; CLI 5887 passed). settle_acceptance runs each writer in a joined and a split vault with an agent that starts waiting right before the write, and reconcile then has no grouping work left. A changed agent note or config between plan and write makes reconcile (including a no-op), archive, reroll, Keep pull and capture re-plan or refuse. Tick's tasks step reopens on either change, then is quiet. `just docs-check` passed. Capture preview p95 on a note with 20 linked agents: 48.3 -> 53.2 ms unset, 49.2 -> 57.5 ms split (Linux floor; under the 20% limit). No memory notes, live vault notes or live config changed. The switch is still off: turning it on belongs to bob-cli-16k.1.9.

## Dependencies

- **Depends on:** [bob-cli-16k.1.6](bob-cli-16k.1.6.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16k.1.9](bob-cli-16k.1.9.md) ◐ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16k.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.7/README.md) | [bob-cli-16k.1.7](bob-cli-16k.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`263377a`](https://github.com/bobs-org/bob-cli/commit/263377a620b48e54c366006cb8189176a545327c) | feat(tasks)!: let writers split the lane sections and file waiting agents | [bob-cli-16k.1.7](bob-cli-16k.1.7.md) | 2026-12-25 15:24:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16k.1.7][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-16k.1.8][2] | Check what neighbouring phases landed for the plugin phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.8/README.md

<!-- sase:referenced-by:end -->

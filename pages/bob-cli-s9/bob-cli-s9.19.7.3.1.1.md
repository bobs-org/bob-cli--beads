# Bead: bob-cli-s9.19.7.3.1.1 — Record cold-index milestones and test the truncated-tail reading at 120 s

[Bead Pages](../README.md) / [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) / bob-cli-s9.19.7.3.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md) · **Assignee:** `bob-cli-s9.19.7.3.1.1` · **Size:** medium
**Created:** 2026-12-05 12:22:19 EST · **Closed:** 2026-12-05 16:30:57 EST
**Plan:** [202612/burst\_index\_tail\_acceptance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_index_tail_acceptance.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:b97c305d84df03d807464f85 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

index-tail: in bob-plugins, add idle-relative index milestones, a pre/post-index Long Task split, and a matched --idle-ms option to the background profiler with tests and docs, then run 2+2 paired diagnostics at 120 s for current master and an activation-on variant against a coordinator-off control.

## Notes

[2026-12-05T21:30:57Z · bob-cli-s9.19.7.3.1.1--a] Verified the 300 s diagnostics report file:explicit:b97c305d84df03d807464f85. The summarize-existing validation exited 0 after all eight samples passed shared-snapshot, selected-source identity, plugin-count, trace, and privacy checks; the corrected current-master sample monitor also exited 0. The bob-plugins gates passed. Sync from the linked bob-plugins checkout succeeded: 5 filesets copied, 0 skipped, 29 unchanged. Epic-symbols reported no remaining symbols. Acceptance remains failed as reported: activation-on misses the Long Task count target; current master misses the max Long Task and idle CPU targets. The 300 s reading does not pass.

## Dependencies

- **Blocks:** [bob-cli-s9.19.7.3.1.2](bob-cli-s9.19.7.3.1.2.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.3.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.1.md) | [bob-cli-s9.19.7.3.1.1](bob-cli-s9.19.7.3.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@deebb8f`](https://github.com/bobs-org/bob-plugins/commit/deebb8f42c1f516471e5ad656e1092771230473d) | feat(bob-plugins): record cold-index profiler milestones | [bob-cli-s9.19.7.3.1.1](bob-cli-s9.19.7.3.1.1.md) | 2026-12-05 13:04:39 EST |
| bob-plugins | [`bob-plugins@b1937af`](https://github.com/bobs-org/bob-plugins/commit/b1937aff42d900f68a16805128239695fe8c1366) | fix(profiler): extend cold-index measurement window | [bob-cli-s9.19.7.3.1.1](bob-cli-s9.19.7.3.1.1.md) | 2026-12-05 14:53:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3.1.1--7][1] | Need phase scope and acceptance criteria for the cold-index tail report | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md

<!-- sase:referenced-by:end -->

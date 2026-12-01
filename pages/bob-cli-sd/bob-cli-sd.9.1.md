# Bead: bob-cli-sd.9.1 — Delegate Obsidian moving relation closes to bob

[Bead Pages](../README.md) / [bob-cli-sd.9](bob-cli-sd.9.md) / bob-cli-sd.9.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.9.md) · **Assignee:** `bob-cli-sd.9.1.land`
**Created:** 2026-12-01 16:41:14 EST
**Plan:** [202612/obsidian\_moving\_relations.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/obsidian_moving_relations.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/obsidian_moving_relations.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/obsidian_moving_relations.md

<!-- sase:links:end -->

## Description

Complete bob-cli-sd.9 with matching configuration, truthful consequences, guarded task-relate delegation, Undo, and review-walk behavior.

## Notes

[2026-12-01T23:24:16Z · bob-cli-sq.land] DISCOVERED ISSUE (from bob-cli-sq landing, 2026-12-01): just check is red on bob-cli origin/master 5b458653 at its first step, cargo fmt --all -- --check, in tests/cli/task_relate.rs (~lines 1080, 1114, 1138: a digest.chars().all(...) chain and two run_relate arg arrays rustfmt wants on one line). The file was last touched by 7a8834c7 'feat(tasks): emit planned_paths and write_images on task relate JSON' (SASE_BEAD bob-cli-sd.9.1.2). Fix: run cargo fmt on that file. Until then every agent's just check stops before clippy and tests.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.9.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.land/README.md) | [bob-cli-sd.9.1](bob-cli-sd.9.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.9.1.1][1] | Need parent epic scope for policy phase | 1 |
| read-by | [agent:bob-cli-sd.9.1.2][2] | Need DECISIONS field from parent epic | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.2/README.md

<!-- sase:referenced-by:end -->

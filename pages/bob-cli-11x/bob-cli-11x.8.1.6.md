# Bead: bob-cli-11x.8.1.6 — Complete project relationships and publish the contract

[Bead Pages](../README.md) / [bob-cli-11x.8.1](bob-cli-11x.8.1.md) / bob-cli-11x.8.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.md) · **Assignee:** `bob-cli-11x.8.1.6` · **Size:** medium
**Created:** 2026-12-21 18:48:30 EST · **Closed:** 2026-12-22 05:07:11 EST
**Plan:** [202612/project\_bullet\_relationships.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_bullet_relationships.md)

## Description

picker: Use the shared occurrences for cursor ownership, vault guards, draft rows and verified two-edit splices. Exercise all four contexts, enable the complete flow, document it and verify the CLI end to end.

## Notes

[2026-12-22T10:06:46Z · bob-cli-11x.8.1.6] PROPOSED FOLLOW-UP: an unrouted task that has a prerequisite loses its typed ID — `Go &home:milk ^go` saves `^go-2` (with `@home` typed before the modifier, `^go-home`) while the JSON says block_id "go", so another draft task that names `^go` is refused with "no task with block ID ^go in mac_inbox.md". Same on the clean base (53dada3ff); a routed `@home^go` and a plain `~` are fine. The pickers can produce this draft when they name such a task.

[2026-12-22T10:06:52Z · bob-cli-11x.8.1.6] PROPOSED FOLLOW-UP: on an ordinary unrouted task an ID typed before a modifier is not an ID — `Go ^go ~home:milk` keeps `^go` as text, so `~^go` elsewhere fails with local_ref_unknown, while a new project's task bullet accepts the ID on either side. Picking a link after typing the ID therefore breaks references to it. Same on the clean base.

[2026-12-22T10:06:57Z · bob-cli-11x.8.1.6] PROPOSED FOLLOW-UP: the human capture preview of a new project lists `⛓ would depend on …` and `🪢 would link to …` without saying which task bullet each line belongs to. JSON (`dependency_updates[]`, `relation_updates[]`) does name it; only the text preview is ambiguous.

[2026-12-22T10:07:03Z · bob-cli-11x.8.1.6] Performance, for the preview-budget follow-up already recorded on bob-cli-11x.8.1.5: the plan's example draft takes 144 ms p50 / 166 ms p95 on a 274-note, 3,500-task scratch vault, against 78 / 107 ms for the same bullets as an ordinary list. strace shows one read of each vault note and no child process, so the cost is rebuilding the dependency graph from the shared snapshot for each vault edge.

[2026-12-22T10:07:11Z · bob-cli-11x.8.1.6] All four pickers (&, *, ~, ~~) work on a new project's task bullets, and bob capture saves the result; the temporary refusal and its code are gone. Verified: cargo fmt; clippy with the justfile gates; every workspace test binary (10,778 lib, 5,381 cli, 989 in the other 50) and doctests, run as the separate parts of just check; bob-docs check. New CLI tests build the plan's kind of example from picks, check dry run against commit, both directions of each edge, label effects and preview lines. A random test applied about 20,000 offered rows and dry-ran each; the only refusals were kinds that ordinary drafts already have. For ordinary drafts the only rows newly disabled are real cycles. Bench p95: every lane within 20% of base; pickers 65-80 ms, parse under 8 ms. The plan example's dry run is 166 ms p95, over the 150 ms budget (see note). No Mac incompatibility found by reading the client.

## Dependencies

- **Depends on:** [bob-cli-11x.8.1.5](bob-cli-11x.8.1.5.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.8.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.6/README.md) | [bob-cli-11x.8.1.6](bob-cli-11x.8.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`70f7281`](https://github.com/bobs-org/bob-cli/commit/70f7281d697ea0ba910fc65c4ee3353d5a141842) | feat(capture): link the tasks of a new project from the pickers | [bob-cli-11x.8.1.6](bob-cli-11x.8.1.6.md) | 2026-12-22 05:08:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.8.1.5][1] | Sibling phase notes and boundaries for relations phase | 1 |
| read-by | [agent:bob-cli-11x.8.1.6][2] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.6/README.md

<!-- sase:referenced-by:end -->

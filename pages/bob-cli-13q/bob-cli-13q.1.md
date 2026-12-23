# Bead: bob-cli-13q.1 — Make sync conflicts rare, impossible to miss, and one key to fix from the card

[Bead Pages](../README.md) / [bob-cli-13q](README.md) / bob-cli-13q.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.land`
**Created:** 2026-12-22 18:33:39 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/conflict_recovery.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md

<!-- sase:links:end -->

## Description

Sync keeps Bryan's tasks and edits through harmless overlaps. Servers queue dispatch and reading-task changes for the Mac. Anything sync still sets aside stays red in Obsidian and Mac Capture, with ]c and one key to restore a missing task.

## Notes

[2026-12-23T09:20:21Z · bob-cli-13p.land] DISCOVERED ISSUE: master does not pass just lint since d9e410f80 (bob-cli-13q.1.5). src/native/vault_block_merge/mod.rs:56 re-exports Neighbors, which only find.rs uses, so -D unused-imports stops the build. CI lint failed on d9e410f80 (run 51290234951) and b3e11428b (run 51293811021), and it reproduces locally on b3e11428b. Fix: drop Neighbors from that use list. The bob-cli-13p closeout will make the fix if it is still there.

[2026-12-23T12:40:26Z · bob-cli-13b.land] DISCOVERED ISSUE, repaired in the bob-cli-13b landing edits. The joint result of 20db131b and 8e0b92f7 exceeded the Mac docs/keyboard.md and docs/protocol.md caps by one and two words. I kept both sets of additions, trimmed earlier prose and verified the combined docs-check passes. No separate fix requested.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.land/README.md) | [bob-cli-13q.1](bob-cli-13q.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13b.land][1] | Verify overlapping 20db131b docs changes for landing integration | 1 |
| read-by | [agent:bob-cli-13q.1.2][2] | Need epic notes and decisions | 1 |
| read-by | [agent:bob-cli-13q.1.3][3] | Need epic notes | 1 |
| read-by | [agent:bob-cli-13q.1.9][4] | Sibling phase status and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.9/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-t4 — A no-checkbox bullet carrying the global #task filter is classified as a nested task, so requirement canonicalization leaves it outside \*\*Notes\*\*

[Bead Pages](../README.md) / bob-cli-t4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-sr.land` · **Size:** medium
**Created:** 2026-12-02 15:34:58 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-rt][1] | Inverse classification bug in the same task-children/tidy loose-note filing path (a managed log treated as a loose note) |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rt/README.md

<!-- sase:links:end -->

## Description

Discovered by the bob-cli-sr.5.1 land agent (recorded as note #7 on epic bob-cli-sr),
triaged by the bob-cli-sr land agent as pre-existing and not caused by that epic.

\## Bug

A list-item child that carries the vault's global task filter token (e.g. `hello #task`)
but has **no checkbox** is classified as a nested task, so requirement canonicalization
leaves it outside `- **Notes**` instead of filing it as a loose note. This affects
clipboard rows filed by `%c` and typed notes alike.

Repro (from the 5.1 lander): clipboard `plain one\nhello #task`, draft
`@work Fix thing %c\n- [ ] req` (grammar-40 parent site) or `@work Fix thing\n- [ ] req\n- %c`
(slot): `plain one` moves into Notes, `hello #task` stays a direct child of the task.

\## Root cause

`task_children.rs` `carries_task_filter`: any list-item body token equal to the global
filter makes the child `TaskChildKind::NestedTask`, regardless of a checkbox.
`task_block_layout/tidy.rs` `scoop_loose_notes` only files `is_loose_note` children,
so the bullet is skipped.

\## Options

1. Require a checkbox before treating a bullet as a nested task (Obsidian Tasks itself
   only treats checkbox items as tasks).
2. Escape/defuse the global-filter token in clipboard rows at new anchors (narrower, only
   covers imported content).

Option 1 needs a check against the TS twins in bob-plugins (task block layout parity).

---

\## Bug

- **Location:** `src/native/task_children.rs carries_task_filter; src/native/task_block_layout/tidy.rs scoop_loose_notes`

clipboard 'plain one\nhello #task', draft '@work Fix thing %c\n- [ ] req': 'plain one' files into **Notes**, 'hello #task' stays a direct child

Copied or typed notes that mention #task without a checkbox escape the Notes drawer and leave tidy debt

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t4: A no-checkbox bullet carrying the global #task filter is classified as a nested task, so requirement canonicalization leaves it outside **Notes** [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.cdx][1] | Check whether narrower data-structure defects should outrank remaining candidates | 1 |
| read-by | [agent:research.6i.grk][2] | Verify highest-impact product-bug task beads against current code | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->

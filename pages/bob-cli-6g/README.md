# Bead: bob-cli-6g — Ordinary task @route capture honors project\_name\_aliases instead of creating a stray note

[Bead Pages](../README.md) / bob-cli-6g

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5y.land.md) · **Size:** large
**Created:** 2026-10-09 22:40:32 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-28][1] | Active epic that also extends solo @route capture grammar; coordinate route resolution changes |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-28/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Teach ordinary task `@route` capture to honor `project_name_aliases`, the same way bob-cli-5y's `URL @route` refs, `bob ref create -P`, `bob ref list -P`, and route completion already do through `src/native/parent_notes.rs::resolve_parent`. Repro on bob at 091eda9: `bob capture -d 'fix the thing @bob-cli'` prints `would capture bob-cli.md` (a new note), while `bob capture -d 'https://example.com/essay @bob-cli'` files under `bob.md` via the alias. Route completion offers `bob · aka bob-cli`, so accepting an alias-matched completion for a task then silently creates a stray note. Proposed in plan:202610/ref_tasks_live_with_parent.md closeout step 5 ("alias-aware ordinary @route capture").


bob-cli-5y listed it as a non-goal ("ordinary task @route capture does not learn aliases in this epic"): ordinary `@route` may create new notes, so alias matching there needs its own rules for when an alias wins over creating a note, plus Bob Mac Capture preview parity.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6g: Ordinary task @route capture honors project_name_aliases instead of creating a stray note [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-my.land][2] | Check whether alias-created stray notes outrank the remaining next-epic candidates | 1 |
| read-by | [agent:bob-cli-r7.land][3] | status line | 2 |
| read-by | [agent:research.3b.cdx][4] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |
| read-by | [agent:research.3b.cld][5] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r7.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->

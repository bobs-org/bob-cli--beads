# Bead: bob-cli-yh — Lifecycle settle after a capture or relate cancel of a ^prj leaves cascaded residents ungrouped

[Bead Pages](../README.md) / bob-cli-yh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.10.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md) · **Size:** large
**Created:** 2026-12-15 08:42:55 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-y6.10.1][1] | Its phase 3 reproduced this pre-existing bug and pinned the cancel-label cascade bytes |
| related | [bead:bob-cli-ys][2] | Same post-commit lifecycle settle after a capture/relate cancel of a ^prj; a fix threading the draft clock into that settle will touch the code yh fixes |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y6/bob-cli-y6.10.1.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ys/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y6.10.1.3 (note #1), triaged by the bob-cli-y6.10.1 land agent. Pre-existing: reproduced with the base binary at 4d965c3f, before that phase's changes.

When a capture cancel label or `bob task relate` cancels a project's `^prj`, the post-commit lifecycle settle cancels the project's open residents but leaves them where they were. Repro: a project note with `## Tasks`, `- [ ] #task Project ^prj`, `- [ ] #task Resident ^resident`, then `bob task relate --offline -l "duplicate of" -t target:tgt source:prj` (see tests/cli/task_relate.rs `cancel_label_on_project_settles_lifecycle_after_relation_commit`). The resident becomes `[-]` but stays above `### Done & Canceled`, and the Tasks stats strip still reads `⚪ 1 open` / `🟢 1 done/canceled`. Only the `^prj` moves under Done & Canceled.

Expected: the settle re-runs the Tasks-section grouping and stats strip for every row it closes, as `bob projects cancel` does. The exact code path in the projects lifecycle settle has not been pinned yet.

---

\## Bug

- **Location:** `projects lifecycle settle after capture/bob task relate cancel commit (tests/cli/task_relate.rs cancel_label_on_project_settles_lifecycle_after_relation_commit)`

Project note with ## Tasks, '- [ ] #task Project ^prj', '- [ ] #task Resident ^resident'; run bob task relate --offline -l 'duplicate of' -t target:tgt source:prj; the resident is [-] but stays above ### Done & Canceled and the stats strip still counts it open

Project notes cancelled through a label keep closed rows in the open group with a wrong Tasks stats strip until something else regroups them.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yh: Lifecycle settle after a capture or relate cancel of a ^prj leaves cascaded residents ungrouped [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.10.1.land][1] | Check whether the related link landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md

<!-- sase:referenced-by:end -->

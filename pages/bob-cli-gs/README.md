# Bead: bob-cli-gs — bob periods brief ignores done/ archive paths: archived tasks lose linked minutes and print dead source-note links

[Bead Pages](../README.md) / bob-cli-gs

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-gr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md) · **Size:** medium
**Created:** 2026-11-03 22:26:17 EST · **Closed:** 2026-11-04 17:04:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gp][1] | Monday Review automation drafts from bob periods brief and inherits this defect |
| related | [bead:bob-cli-gt][2] | Both change linked_minutes in brief.rs; coordinate to avoid collisions |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gp/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gt/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/periods/brief.rs linked_minutes, linked_for, task_link`

`bob periods brief 2026-W43 -f md` (also W27–W39): the bob root (5h 20m, 21%) lists no tasks, though the week's daily notes link archived rows such as `done/bob_done#^root-parent`. Finished drops archived completions (W35 `done/sase_done#^fix-startup-time`, W34 `done/sase_done#^final`), and prints dead source-note targets such as `[[sase#^add-muse-to-pools]]` (W39) and `[[sase_install#^prj]]` (W27), whose blocks now live only in `done/sase_done.md` / `done/sase_install_done.md`. Dropped prints the same dead targets (W30 `sase#^opus-5`).

Root cause: archived tasks are indexed with `source_path` = the original note and `archive_path` = the `done/` file (`src/native/stats/index.rs`). `linked_minutes` only matches a Pomodoro link target against `normalize_target(&task.source_path)`. Session links point at `done/<note>_done`, so archived tasks get 0 minutes. `done_in_span` ranks by those minutes, so `finish_cap` (7) cuts them. `task_link` always renders `stem_of(&task.source_path)`. Fix: match a link against `archive_path` too, and render `archive_path` when it is set. Do this in `linked_minutes`, `linked_for`/`task_key`, and `task_link`.


Every weekly Review drafted from the brief inherits wrong time attribution and links that don't resolve. The bob-cli-gr phase agents had to hand-correct targets to their `done/` homes, and they left out per-task minutes. The planned Monday automation (bob-cli-gp) would hit the same problem.

## Notes

[2026-11-04T22:04:17Z · bob-cli-h8.3] brief now resolves done/ archives to one identity and renders done/ links: new periods::brief_attributes_archived_and_splits_multi_link passes; live W43 bob root lists done/bob_done tasks (50m/35m/25m) and finished includes done/bob_done#^root-parent

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gs: bob periods brief ignores done/ archive paths: archived tasks lose linked minutes and print dead source-note links [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-gr.land][1] | Check links and status after creation | 1 |
| read-by | [agent:bob-cli-h8.3][2] | Need gs gt scope for brief-attribution phase | 1 |
| read-by | [agent:bob-cli-h8.land][3] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:research.3b.cdx][4] | Recheck final selected task statuses before writing ranked report | 2 |
| read-by | [agent:research.3b.cld][5] | Description empty in list JSON; need full fields to rank periods-brief bugs | 2 |
| read-by | [agent:research.3b.grk][6] | Audited read of the ten ranked ready task beads before writing the impact report | 1 |
| read-by | [agent:research.3b.mus][7] | research top beads needs bead detail for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->

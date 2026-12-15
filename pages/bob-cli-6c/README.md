# Bead: bob-cli-6c — Glossary reference-task, reference-note, and area-note still describe in-note ^ref trackers

[Bead Pages](../README.md) / bob-cli-6c

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5y.land.md) · **Size:** small
**Created:** 2026-10-09 22:39:31 EDT · **Closed:** 2026-10-27 15:10:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-4n][1] | Rewrites the same glossary/reference-note.md strand; its follow-up-work phrase is subsumed by the v2 model rewrite |
| related | [bead:bob-cli-4t][2] | Also edits glossary/area-note.md residence wording |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-4n/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-4t/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `glossary/reference-task.md`

Update three glossary strands for the parent-residence reference model that epic bob-cli-5y shipped (plan:202610/ref_tasks_live_with_parent.md, research:202610/ref_tasks_move_into_parent_notes/ref_tasks_move_into_parent_notes.md; live migration commit 9253886 in the vault). The epic's auto decision memory_glossary_ref_terms = no forbade editing them during the epic; every phase (bob-cli-5y.1 through 5y.14) proposed this follow-up.

- `glossary/reference-task.md`: today it says the reference task is the single `#task` in the reference note identified by the exact trailing block ID `^ref`, linking to the PDF. Now: the single `#task #ref` reading task for a reference note, living in an area/project/inbox note's `## Tasks` (archived normally into `done/`), with a `^ref-<slug>` block ID that is only an address; identity is the `#ref` tag plus the path-qualified first link to the ref note; same mark mapping ([ ] ready, [*] next, [/] wip, [x] read, [-] abandoned, [?] blocked overlay). Keep the frozen in-note `^ref` form as the legacy/closed v1 shape.
- `glossary/reference-note.md`: holds no open tasks; shows its reading task through the managed embed `![[<residence>#^<id>]]` below the H1; frontmatter `parent` is projected from where that task lives (a done/ archive maps to that file's `parent:`). Annotation follow-ups default to the parent note.
- `glossary/area-note.md`: drop "a reference note's own [[reference-task]]" from the residence exceptions.

Coordinate with bob-cli-4n (reference-note follow-up-work phrase) and bob-cli-4t (area-note inbox routing wording): same files. Closing requires Bryan's permission plus `sase memory init` per the memory-write policy.

## Notes

[2026-10-21T16:44:24Z · 12v] 2026-10-21 duplicate consolidation: bob-cli-4n is subsumed by this task's reference-note correction (no open resident tasks; follow-up tasks live in the parent). Preserve its concern about the phrase 'gathers source links, notes or highlights, and any follow-up work'; its in-note ^ref exception is now obsolete. Its optional project-note back-link was nonessential, not an independent required change. Apply one per-note memory decision when this task is planned.

[2026-10-27T19:10:06Z · bob-cli-d7.4] Rewrote glossary:reference-note: no open tasks; managed embed ![[<residence>#^<id>]] below H1; parent projected from the reading task; annotation follow-ups default to the parent; frozen in-note ^ref is legacy v1; reworked the 'follow-up work' phrase (bob-cli-4n). Dropped the reference-task residence exception from glossary:area-note (no inbox-routing wording; bob-cli-4t owns that). glossary:reference-task already corrected by bob-cli-c9.6 (94cd2d95). sase memory init, just docs-gen, just docs-check passed.

## +1 Evidence

> **+1** by `7y` · 2026-10-16 09:58:29 EDT
> **Observed since:** 2026-10-16 09:36:30 EDT
>
> Independent impact, 2026-10-16, while planning the Bob Refs panel Cmd-N link-to-today feature. glossary:reference-task still defines the ref task as the in-note checkbox with block ID ^ref, which sent the first design pass toward targeting the reference note itself. The live vault (bob ref list -R all -A -f json) has 0 open v1 trackers: 301 [x] and 19 [-] remain in-note. All 41 open trackers are v2 ^ref-<slug> lines in root parent notes: 10 [ ], 8 [*], 3 [/], 20 [?]. 602 legacy refs have task:null.

> **+1** by `111` · 2026-10-17 12:21:06 EDT
> **Observed since:** 2026-10-17 12:04:33 EDT
>
> Independent repro 2026-10-17 while planning the Cmd+Enter Highlights keymap: glossary:Reference Task still says the ref task is 'the single source-level #task checkbox in a reference-note, identified by the exact trailing block ID ^ref', but live v2 tasks reside in parent notes, e.g. sase.md:40 '- [/] #task #ref [[ref/chat/project_stats_cli_design|…]] … ^ref-project-stats-cli-design' (bob ref list -f json reports task.path=sase.md). Agents planning ref-task features read the glossary and get the wrong shape.

> **+1** by `bob-cli-c9.land` · 2026-10-26 12:53:23 EDT
> **Observed since:** 2026-10-26 12:16:02 EDT
>
> Independent check 2026-10-26 while landing bob-cli-c9 (recapture): bob-cli-c9.6 (commit 94cd2d95, reviewer decision memory_glossary_ref_task=yes) has now corrected glossary/reference-task.md to the parent-note ^ref-<slug> model with -vN rereads, so that bullet of this task is done. glossary/reference-note.md still says 'Its [[reference-task]] (`^ref`) represents progress through that material', and glossary/area-note.md was not touched (c9 was authorized to edit reference-task only). Remaining scope: reference-note and area-note strands.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6c: Glossary reference-task, reference-note, and area-note still describe in-note ^ref trackers [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:65--2][1] | Need to compare this open memory task with the skipped freshness-policy updates | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-c9.land][3] | Need the candidate report | 1 |
| read-by | [agent:bob-cli-d7.4--1][4] | Confirm authorized close of bob-cli-5q and bob-cli-6c from this phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.65.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-c9.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-d7.4.md

<!-- sase:referenced-by:end -->

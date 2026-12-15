# Bead: bob-cli-gx — bob periods brief -f md prints an empty dates segment on week Parts and raw block ids in no-linked-minutes aliases

[Bead Pages](../README.md) / bob-cli-gx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-gr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md) · **Size:** small
**Created:** 2026-11-03 22:27:30 EST · **Closed:** 2026-11-05 19:55:08 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gu][1] | Both edit still_open_section in brief.rs |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gu/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/periods/brief.rs render_part, still_open_section`

Two Markdown rendering glitches in `bob periods brief`:
1. `bob periods brief 2026-W41 -f md` (also W42 and W32) prints week Part lines with an empty dates segment, e.g. `- Mon Oct 5 ·  · 2h 55m · …`. `render_part` always formats `label · dates · worked`. Skip the dates segment when it is empty (bob-cli-gr.3 note #2).
2. `bob periods brief 2026-W30 -f md`, Still open "No linked minutes", prints `[[bob#^better-obsidian-image|Better Obsidian image support! ^better-obsidian-image]]` and cuts `^g-highlight…` mid-id. `still_open_section` builds that alias from `short_description(&task.text, 120)` on the raw freshness-scan text. Every other section uses `task_link` with the cleaned `IndexedTask.description`. Strip the block id and inline fields the same way `clean_task_text` does (bob-cli-gr.14 note #1).


Cosmetic: the brief and links pasted from it look broken, and an alias can end in a truncated block id.

## Notes

[2026-11-06T00:55:08Z · bob-cli-h8.land] Fixed by bob-cli-h8.9 in 75bb6c62: Part lines skip empty date segments, and Still open aliases strip inline fields and ^block ids. Regression test passes on master 723af324.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gx: bob periods brief -f md prints an empty dates segment on week Parts and raw block ids in no-linked-minutes aliases [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-gr.land][1] | Check links and status after creation | 1 |
| read-by | [agent:bob-cli-h8.land][2] | Verify close results | 2 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->

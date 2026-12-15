# Bead: bob-cli-sp — Notebook %c: child bullet leaks literal %c into the note; bodyless @nb/@nb+id %c writes an empty wrapper bullet

[Bead Pages](../README.md) / bob-cli-sp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.72.final` · **Size:** medium
**Created:** 2026-12-01 11:12:06 EST · **Closed:** 2026-12-01 12:46:24 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-so][1] | Both are pre-existing %c rendering defects confirmed during research.72; the line-owned %c design fixes all of them |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-so/README.md

<!-- sase:links:end -->

## Description

Two related notebook `%c` rendering defects, both reproduced 2026-12-01 on installed
bob 0.6.0 (master `c0f1db2a` workspace), fixture: area `dev.md` + notebook
`dev_tools.md` with a `## Git` section and note `^existing`:

1. **Child-bullet literal `%c` leak.** `@dev_tools Note title` + `- child note %c`
   writes the literal text `%c` into the child note body AND files the clip as a
   sibling: vault gets `\t- child note %c` followed by `\t- COPIED EVIDENCE`.
   `notebook_sub_bullets` (`src/native/capture_language/notebook.rs` ~1245 at
   `125ba7fc`) copies `authored.body` verbatim without stripping the directive that the
   item-level resolver already consumed.

2. **Bodyless clip writes an empty wrapper bullet.** `@dev_tools+existing %c` writes an
   empty `\t- ` line with the clip nested beneath it (`\t- ` / `\t\t- COPIED EVIDENCE`)
   instead of filing the clip lines directly, unlike the task-route clipboard-notes
   form `@route+id %c` which has no wrapper. Same shape for bodyless `@nb %c`
   (`src/native/capture/notebook_note.rs` ~646 and ~828 render the empty prefix).

Found during research swarm `research.72` (reported by gem, both confirmed by the
lead). The line-owned `%c` design
(`research:202612/capture_clip_line_owned/capture_clip_line_owned__final.md`) subsumes
both fixes, but they are user-visible garbage output today independent of that feature.

---

\## Bug

- **Location:** `src/native/capture_language/notebook.rs notebook_sub_bullets (~1245); src/native/capture/notebook_note.rs (~646, ~828)`

Notebook fixture (dev.md area, dev_tools.md notebook with ^existing note); BOB_CLIPBOARD_CMD printing a line; run: printf "@dev_tools Note title\n- child note %c\n" | bob capture -b vault (literal %c lands in the child body) and bob capture -b vault "@dev_tools+existing %c" (empty "- " wrapper line above the clip).

Vault pollution on every notebook clip: literal %c text in note bodies and empty bullets that violate the no-empty-wrapper rule of clipboard notes; low severity but user-visible in the rendered notebook.

## Notes

[2026-12-01T17:46:24Z · bob-cli-sr.2] Fixed in clip-bug-fixes: notebook_sub_bullets strips consumed %c (no literal leak) and bodyless @nb/@nb#Section/@nb+id file clip directly with no empty wrapper (verified by notebook_child_bullet_strips_consumed_clip_marker and bodyless_notebook_clips_file_directly_without_wrapper: vault bytes, task_line empty, clip lines match vault).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sp: Notebook %c: child bullet leaks literal %c into the note; bodyless @nb/@nb+id %c writes an empty wrapper bullet [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.2][1] | Need bug details for notebook clip fix | 1 |
| read-by | [agent:research.72.final][2] | Verify link/status after timeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sr.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.72.final/README.md

<!-- sase:referenced-by:end -->

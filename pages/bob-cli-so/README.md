# Bead: bob-cli-so — Same-line requirement capture \`@route+id \[ \] text %c\` silently drops the clipboard

[Bead Pages](../README.md) / bob-cli-so

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.72.final` · **Size:** medium
**Created:** 2026-12-01 11:11:45 EST · **Closed:** 2026-12-01 12:46:16 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gk][1] | Same %c surface-disagreement family: capture-parse stays silent on refusals while the planner refuses or (here) silently drops; the line-owned %c work fixes both |
| related | [bead:bob-cli-sp][2] | Both are pre-existing %c rendering defects confirmed during research.72; the line-owned %c design fixes all of them |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gk/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sp/README.md

<!-- sase:links:end -->

## Description

`@route+id [ ] <text> %c` (same-line requirement on an existing task) parses cleanly,
reads the clipboard, and reports the clip in JSON (`clip.status: "read"` with lines) and
in the human success output (which prints the clip line nested under the new
requirement), but the vault write contains no clipboard content: the requirement is
added and the clip is silently dropped. With a file-path clipboard the attachment
planner would also stage files into `img/`/`file/` for content that never gets linked.

Root cause: `plan.rs` computes `clip_plan` for the item (~line 4056 at `c0f1db2a`), but
the `ReqHost::SameLineReq` branch (~line 4890-4925) calls
`render_same_line_req_block(&parsed.body, &parsed.sub_bullets, &indent)` which never
sees the clip lines; `clip_plan` is still stored on the planned item, so output surfaces
report it. No test covers `[ ] <text> %c`.

Reproduced 2026-12-01 on installed bob 0.6.0 (master `c0f1db2a` workspace):

\```
vault/cash.md:  - [ ] #task Parent ^goog-exit\n\t- existing note
BOB_CLIPBOARD_CMD=<script printing COPIED EVIDENCE> \
  bob capture -b vault '@cash+goog-exit [ ] Fix issue %c'
\# human output shows "- [ ] Fix issue" + "\t- COPIED EVIDENCE"
\# cash.md afterward has the requirement but no COPIED EVIDENCE line
\```

Found during research swarm `research.72` (reported by gem, confirmed by the lead); the
line-owned `%c` design in `research:202612/capture_clip_line_owned/capture_clip_line_owned__final.md`
fixes this as part of Phase 0/1, but the bug is live data loss today and should not wait
on the feature if that work stalls. The natural fix direction nests the clip lines under
the requirement (matching the line-owned design).

---

\## Bug

- **Location:** `src/native/capture/plan.rs ReqHost::SameLineReq branch (~4890-4925 at c0f1db2a); render_same_line_req_block ignores clip_plan`

Fixture vault with "- [ ] #task Parent ^goog-exit"; BOB_CLIPBOARD_CMD printing a line; run: bob capture -b vault "@cash+goog-exit [ ] Fix issue %c"; human output prints the clip nested under the requirement, but cash.md contains no clip line.

Silent data loss: any user clipping evidence onto a same-line requirement loses the clipboard content while every surface (JSON, human output, Mac ClipCardView) claims success; attachment clipboards also stage orphaned files.

## Notes

[2026-12-01T17:46:16Z · bob-cli-sr.2] Fixed in clip-bug-fixes: SameLineReq block now includes clip lines so vault nests clip under new requirement (verified by same_line_requirement_nests_clip_under_new_requirement: vault bytes, task_blocks preview row, authored-child order, and attachment linked at file/doc.txt with no orphan).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-so: Same-line requirement capture `@route+id [ ] text %c` silently drops the clipboard [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.2][1] | Need bug details for clip fix dependency | 1 |
| read-by | [agent:research.72.final][2] | Verify link/status after timeout | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sr.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.72.final/README.md

<!-- sase:referenced-by:end -->

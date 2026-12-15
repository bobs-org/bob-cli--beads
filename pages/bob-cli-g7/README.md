# Bead: bob-cli-g7 — Move the task-statuses.css vault snippet into bob-ledger-tools so custom checkbox statuses render without the snippet

[Bead Pages](../README.md) / bob-cli-g7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ft.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ft.land.md) · **Size:** large
**Created:** 2026-11-02 14:02:48 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ft][1] | Proposing epic: Blocked-reason marks; its CSS must keep winning over the moved status CSS by specificity |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ft/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Move the vault CSS snippet `.obsidian/snippets/task-statuses.css` (186 lines; paints the custom task checkbox statuses `?` Blocked, `/` Pending, `*` Next, `-` cancelled in Live Preview, reading view and Tasks results) into bob-ledger-tools' `styles.css`, so every custom status box (including today's plain `?` that blocked-reason marks fall back to) renders without depending on a separately enabled vault snippet. Keep the selectors' specificity contract with the blocked-reason mark CSS (`body.bob-block-marks ...` must still win by specificity, never `!important`), then disable/remove the snippet from the vault's `appearance.json` `enabledCssSnippets` and update bob-plugins docs plus bob-cli docs/blocked-marks.md ("Plain `?` stays the snippet's job") and any vault-format docs that describe the snippet.


Epic bob-cli-ft deliberately left `task-statuses.css` in the vault ("moving task-statuses.css into the plugin" is listed as out of scope in plan 202611/blocked_reason_marks.md) and asked its visual_review phase (bob-cli-ft.8 note #3) to record the move as a follow-up. Marked rows already draw their whole box without the snippet, so the epic is complete without it; the move is a separate packaging change touching the vault, the plugin CSS, and docs.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-g7: Move the task-statuses.css vault snippet into bob-ledger-tools so custom checkbox statuses render without the snippet [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3b.cld][1] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->

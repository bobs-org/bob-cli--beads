# Bead: bob-cli-ly.3 — CaptureCore Notes source, index, row presentation, open URL

[Bead Pages](../README.md) / [bob-cli-ly](README.md) / bob-cli-ly.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1cr](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cr.md) · **Assignee:** `bob-cli-ly.3` · **Size:** medium
**Created:** 2026-11-15 16:47:01 EST · **Closed:** 2026-11-15 19:18:40 EST
**Plan:** [202611/note\_goto\_double\_slash.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/note_goto_double_slash.md)

## Description

mac-note-core: decode the note_goto contract, add the `.noteGoto` source, a note index with grouped map and filtered ranking, note row anatomy, captions, and the line-less bob-open-notes URL, all unit-tested in CaptureCoreTests.

## Notes

[2026-11-15T21:55:37Z · bob-cli-ly.3] INTERFACE CHANGE: The reviewer-selected bases=yes branch overrides the epic plan text that excluded .base files. CaptureCore will decode and present kind=view rows with row ID note_path, glyph square.grid.2x2, and line-less Obsidian open URLs; the bob-cli catalog must emit those rows.

[2026-11-16T00:18:40Z · bob-cli-ly.3--4] Completed the Unicode normalization fix. Verification: just portable-check passed; exact-snapshot macOS CI passed at snapshot SHA 18578f3284088163973ebf203a3bce34f80eee67, https://github.com/bobs-org/bob-mac-capture/actions/runs/43776989310.

## Dependencies

- **Blocks:** [bob-cli-ly.4](bob-cli-ly.4.md) ✓ · ⧖ 2026-11-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ly.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ly.3.md) | [bob-cli-ly.3](bob-cli-ly.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@19e4c40`](https://github.com/bobs-org/bob-mac-capture/commit/19e4c4048a0e7bfbdc69eeb356ddb497481dca99) | fix(capture): normalize relation equals aliases | [bob-cli-ly.3](bob-cli-ly.3.md) | 2026-11-15 19:27:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ly.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ly.land/README.md

<!-- sase:referenced-by:end -->

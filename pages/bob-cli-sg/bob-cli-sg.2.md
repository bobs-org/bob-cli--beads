# Bead: bob-cli-sg.2 — Mac Capture applies newline edits on Ctrl+J

[Bead Pages](../README.md) / [bob-cli-sg](README.md) / bob-cli-sg.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.gp.f0.f0` · **Assignee:** `bob-cli-sg.2` · **Size:** medium
**Created:** 2026-11-30 17:12:46 EST · **Closed:** 2026-11-30 21:06:26 EST
**Plan:** [202611/ctrl\_j\_close\_log\_bullet.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/ctrl_j_close_log_bullet.md)

## Description

mac_ctrl_j: decode `newline_edits` tolerantly, resolve the edit for a collapsed caret against a fresh parse, and apply it as one native Ctrl+J text edit. Otherwise Ctrl+J keeps its current behavior. Includes Swift tests, keyboard docs, and macOS CI.

## Notes

[2026-11-30T23:29:57Z · bob-cli-sg.2] PROPOSED FOLLOW-UP: Trim the mounted Mac Capture capture-panel and protocol reference pages below the 6,000-word cap — docs-check still reports 6010 and 6025 words respectively, and neither page changed in this phase.

[2026-12-01T02:06:26Z · bob-cli-sg.2--5] Verified Mac scratch bundle and test typecheck passed; Athena portable-check passed (2,964 tests, 1 skipped, 0 failures); exact-SHA macOS CI passed for snapshot 311a4cee7aa9f93b2d27153fd650d49c4b440884 (run 46554655013). No unfinished descendants; docs follow-up remains recorded.

## Dependencies

- **Depends on:** [bob-cli-sg.1](bob-cli-sg.1.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sg.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sg.2.md) | [bob-cli-sg.2](bob-cli-sg.2.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@6a2155f`](https://github.com/bobs-org/bob-mac-capture/commit/6a2155f0dcab8db2a33c07e1a67b4adb93b20803) | feat(capture): apply Bob newline edits on Ctrl+J | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 18:38:06 EST |
| bob-mac-capture | [`bob-mac-capture@3fd10bc`](https://github.com/bobs-org/bob-mac-capture/commit/3fd10bc1a7caa18c997ef2a8922c84c376eece9b) | fix(capture): correct Ctrl+J verification tests | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 19:24:16 EST |
| bob-mac-capture | [`bob-mac-capture@efb6f84`](https://github.com/bobs-org/bob-mac-capture/commit/efb6f84571e8831a058cc59daa26ff5d43e456e3) | fix(capture): correct CRLF test cursor adjustment | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 19:46:17 EST |
| bob-mac-capture | [`bob-mac-capture@bab6592`](https://github.com/bobs-org/bob-mac-capture/commit/bab65923995723fef84e9f259819a0e56226fb79) | fix(walks): preserve dirty state across in-flight refreshes | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 20:25:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sg.2--2][1] | Need phase scope and verification criteria before fixing CI failures or closing this phase | 1 |
| read-by | [agent:bob-cli-sg.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sg.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sg.land/README.md

<!-- sase:referenced-by:end -->

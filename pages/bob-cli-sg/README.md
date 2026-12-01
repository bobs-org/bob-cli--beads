# Bead: bob-cli-sg — Ctrl+J moves a close line's inline Work Log entry onto its own bullet

[Bead Pages](../README.md) / bob-cli-sg

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.gp.f0.f0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.gp.f0.f0.md) · **Assignee:** `bob-cli-sg.land`
**Created:** 2026-11-30 17:12:46 EST
**Plan:** [202611/ctrl\_j\_close\_log\_bullet.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/ctrl_j_close_log_bullet.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/ctrl_j_close_log_bullet.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/ctrl_j_close_log_bullet.md

<!-- sase:links:end -->

## Description

In Bob Mac Capture, Ctrl+J at the end of an `x` / `x=` close line that holds one inline Work Log entry moves that entry onto its own `- ` bullet and opens a fresh `- ` row, so `x=build3 2 athena agent` becomes `x=build3` / `- 2 athena agent` / `- ` and the draft stays valid. bob computes the edit; the app only applies it.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sg.1](bob-cli-sg.1.md) | bob capture-parse reports close-line newline edits | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-sg.2](bob-cli-sg.2.md) | Mac Capture applies newline edits on Ctrl+J | ◐ in_progress | medium | 2026-11-30 | 1 | 4 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sg: Ctrl+J moves a close line's inline Work Log entry onto its own bullet [in_progress]"]
    n1["bob-cli-sg.1: bob capture-parse reports close-line newline edits [closed]"]
    n2["bob-cli-sg.2: Mac Capture applies newline edits on Ctrl+J [in_progress]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sg.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sg.1/README.md) | [bob-cli-sg.1](bob-cli-sg.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-sg.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sg.2.md) | [bob-cli-sg.2](bob-cli-sg.2.md) | 4 |
| [bbugyi200.apollo.bob-cli-sg.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sg.land/README.md) | [bob-cli-sg](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9ce353b`](https://github.com/bobs-org/bob-cli/commit/9ce353b8073b3b7fb91bedf9d48dcb8274613b77) | feat(capture): report newline edits that move an inline Work Log entry onto its own bullet | [bob-cli-sg.1](bob-cli-sg.1.md) | 2026-11-30 18:07:56 EST |
| bob-mac-capture | [`bob-mac-capture@6a2155f`](https://github.com/bobs-org/bob-mac-capture/commit/6a2155f0dcab8db2a33c07e1a67b4adb93b20803) | feat(capture): apply Bob newline edits on Ctrl+J | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 18:38:06 EST |
| bob-mac-capture | [`bob-mac-capture@3fd10bc`](https://github.com/bobs-org/bob-mac-capture/commit/3fd10bc1a7caa18c997ef2a8922c84c376eece9b) | fix(capture): correct Ctrl+J verification tests | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 19:24:16 EST |
| bob-mac-capture | [`bob-mac-capture@efb6f84`](https://github.com/bobs-org/bob-mac-capture/commit/efb6f84571e8831a058cc59daa26ff5d43e456e3) | fix(capture): correct CRLF test cursor adjustment | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 19:46:17 EST |
| bob-mac-capture | [`bob-mac-capture@bab6592`](https://github.com/bobs-org/bob-mac-capture/commit/bab65923995723fef84e9f259819a0e56226fb79) | fix(walks): preserve dirty state across in-flight refreshes | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 20:25:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sg.1][1] | Need parent epic DECISIONS, notes, and whether earlier work landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sg.1/README.md

<!-- sase:referenced-by:end -->

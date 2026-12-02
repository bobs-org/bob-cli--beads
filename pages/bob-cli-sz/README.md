# Bead: bob-cli-sz — Move capture Go To to backslash and the item-start hash alias to slash

[Bead Pages](../README.md) / bob-cli-sz

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.h2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.h2.md) · **Assignee:** `bob-cli-sz.land`
**Created:** 2026-12-02 07:34:11 EST
**Plan:** [202612/backslash\_goto\_slash\_item\_start.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/backslash_goto_slash_item_start.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/backslash_goto_slash_item_start.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/backslash_goto_slash_item_start.md

<!-- sase:links:end -->

## Description

A whole-draft `\` opens Go To (`\\` opens Go To Notes), a `/` at an empty item start types `#` like every other `/` alias position, and Bob Mac Capture follows bob's reported sigils so mixed bob/Mac versions degrade safely.

## Notes

[2026-12-02T13:14:20Z · 1iw--1] DISCOVERED ISSUE: ToolRun 8e12681b27a4f0f2242e8c9eafba7f2e on HEAD 3acab485 fails native::capture_language::tests::rewrite::rewrite_draft_leaves_backslash_directive_alias_literal: for input "x foo \", the parser returns Some(ExpandSigilAlias) where the test expects None. This is directly on the active backslash sigil surface; reconcile literal handling with whole-draft backslash Go To before landing. No duplicate task filed.

[2026-12-02T15:13:11Z · bob-cli-t1.4] DISCOVERED ISSUE: An independent cargo test run during bob-cli-t1.4 fails compilation with E0425 for note_goto_query_token and task_goto_query_token at src/native/capture_language/draft.rs:1097,1100,1685,1688. This epic phase owns those query-token claims; the files are unchanged from HEAD and the workspace was clean at launch. No duplicate task bead was found.

[2026-12-02T15:16:19Z · h7] DISCOVERED ISSUE (found by the %c user-guide research agent while building master): master HEAD c4ae66b4 (bob-cli-sz.1, 'adopt backslash Go To syntax') does not compile. cargo build --bin bob fails with E0425 at src/native/capture_language/draft.rs:1685 (note_goto_query_token) and :1688 (task_goto_query_token): both are pub(super) in capture_language/tokens.rs:471/503 but draft.rs never imports them (rustc suggests use crate::native::capture_language::tokens::{note_goto_query_token, task_goto_query_token}). Parent 54a01d9b builds cleanly. Impact: nobody can cargo install current master; the daily release train cannot cut from it. Context: research:202612/capture_clip_user_guide/capture_clip_user_guide.md (Rough edges #1).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sz.1](bob-cli-sz.1.md) | bob-cli: Go To on \`\\\` and \`\\\\\`, item-start \`/\` types \`#\` | ◐ in_progress | medium | 2026-12-02 | 1 | 3 |
| [bob-cli-sz.2](bob-cli-sz.2.md) | Mac Capture: follow Bob's Go To sigils and the item-start \`/\` alias | ◐ in_progress | medium | 2026-12-02 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sz: Move capture Go To to backslash and the item-start hash alias to slash [in_progress]"]
    n1["bob-cli-sz.1: bob-cli: Go To on `\\` and `\\\\`, item-start `/` types `#` [in_progress]"]
    n2["bob-cli-sz.2: Mac Capture: follow Bob's Go To sigils and the item-start `/` alias [in_progress]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sz.1.md) | [bob-cli-sz.1](bob-cli-sz.1.md) | 3 |
| [bbugyi200.apollo.bob-cli-sz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sz.2/README.md) | [bob-cli-sz.2](bob-cli-sz.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-sz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sz.land/README.md) | [bob-cli-sz](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a5d1823`](https://github.com/bobs-org/bob-cli/commit/a5d1823bba564352f33ca4586ebe328fd2011e07) | feat(capture)!: move Go To to backslash sigils | [bob-cli-sz.1](bob-cli-sz.1.md) | 2026-12-02 08:29:53 EST |
| bob-cli | [`c4ae66b`](https://github.com/bobs-org/bob-cli/commit/c4ae66b4ccc72e1de3ddcb6767e18731aa652e51) | feat(capture): adopt backslash Go To syntax | [bob-cli-sz.1](bob-cli-sz.1.md) | 2026-12-02 09:30:46 EST |
| bob-cli | [`3136a4c`](https://github.com/bobs-org/bob-cli/commit/3136a4c46a76da97f8c04f5e43e124763b3befd7) | feat(capture)!: move Go To and hash aliases | [bob-cli-sz.1](bob-cli-sz.1.md) | 2026-12-02 11:02:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sz.1--1][1] | Review parent epic notes for already tracked follow-ups before noting baseline failures | 1 |
| read-by | [agent:bob-cli-t1.4][2] | Check whether the clean-base compile error belongs to this active capture Go To epic | 1 |
| read-by | [agent:h5][3] | Read new epic notes that mention the failing rewrite test | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sz.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-t1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.h5/README.md

<!-- sase:referenced-by:end -->

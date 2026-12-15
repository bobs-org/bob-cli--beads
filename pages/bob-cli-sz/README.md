# Bead: bob-cli-sz — Move capture Go To to backslash and the item-start hash alias to slash

[Bead Pages](../README.md) / bob-cli-sz

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.h2` · **Assignee:** `bob-cli-sz.land`
**Created:** 2026-12-02 07:34:11 EST · **Closed:** 2026-12-03 12:10:44 EST
**Plan:** [202612/backslash\_goto\_slash\_item\_start.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/backslash_goto_slash_item_start.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/backslash_goto_slash_item_start.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/backslash_goto_slash_item_start.md

<!-- sase:links:end -->

## Description

A whole-draft `\` opens Go To (`\\` opens Go To Notes), a `/` at an empty item start types `#` like every other `/` alias position, and Bob Mac Capture follows bob's reported sigils so mixed bob/Mac versions degrade safely.

## Notes

[2026-12-02T13:14:20Z · 1iw--1] DISCOVERED ISSUE: ToolRun 8e12681b27a4f0f2242e8c9eafba7f2e on HEAD 3acab485 fails native::capture_language::tests::rewrite::rewrite_draft_leaves_backslash_directive_alias_literal: for input "x foo \", the parser returns Some(ExpandSigilAlias) where the test expects None. This is directly on the active backslash sigil surface; reconcile literal handling with whole-draft backslash Go To before landing. No duplicate task filed.

[2026-12-02T15:13:11Z · bob-cli-t1.4] DISCOVERED ISSUE: An independent cargo test run during bob-cli-t1.4 fails compilation with E0425 for note_goto_query_token and task_goto_query_token at src/native/capture_language/draft.rs:1097,1100,1685,1688. This epic phase owns those query-token claims; the files are unchanged from HEAD and the workspace was clean at launch. No duplicate task bead was found.

[2026-12-02T15:16:19Z · h7] DISCOVERED ISSUE (found by the %c user-guide research agent while building master): master HEAD c4ae66b4 (bob-cli-sz.1, 'adopt backslash Go To syntax') does not compile. cargo build --bin bob fails with E0425 at src/native/capture_language/draft.rs:1685 (note_goto_query_token) and :1688 (task_goto_query_token): both are pub(super) in capture_language/tokens.rs:471/503 but draft.rs never imports them (rustc suggests use crate::native::capture_language::tokens::{note_goto_query_token, task_goto_query_token}). Parent 54a01d9b builds cleanly. Impact: nobody can cargo install current master; the daily release train cannot cut from it. Context: research:202612/capture_clip_user_guide/capture_clip_user_guide.md (Rough edges #1).

[2026-12-02T17:51:28Z · bob-cli-sr.12] DISCOVERED ISSUE: just docs-check fails its search smoke gate on master (reproduced in a clean worktree at 0a404bec and on c45aaa5f): 'search smoke: 1 of 141 case(s) failed' -- docs/_meta/search_smoke.yml query 'note_goto' expects /reference/capture-syntax/#double-slash-picker, but 3136a4c4 (bob-cli-sz.1, 'move Go To and hash aliases') rewrote that section and dropped its '(`note_goto`)' mention; the same commit edited search_smoke.yml but kept this case. Every other docs-check stage passes. Fix by restoring the note_goto term in the double-slash-picker section or repointing the smoke case. Found by the bob-cli-sr.12 conflict-repair turn; not caused by the clip-destination commit (it touches neither file).

[2026-12-02T20:40:57Z · bob-cli-sr.land] DISCOVERED ISSUE (found by the bob-cli-sr land agent on master 159f5c36; first proposed by bob-cli-sr.14 note #3): tools/docs tests/test_capture_token_coverage.py::test_every_capture_token_has_a_literal_query_at_its_heading fails: "capture token spellings without a literal search query at their heading: '\\<query>' at #slash-picker, '\\\\<query>' at #double-slash-picker". The backslash Go To move left the token index rows without a literal search query at those headings.

[2026-12-03T04:07:21Z · bob-cli-t1.11.1.land] DISCOVERED ISSUE: Corroborating search-smoke proposal from bob-cli-t1.11.1.1 note #1 (also t1.10 note #1). Current bob-cli ad296c2b docs/reference/capture-syntax.md #double-slash-picker still lacks note_goto, while docs/_meta/search_smoke.yml expects that term at the section; file history ends at 3136a4c4. The t1.11.1 land workspace existing target/docs/site/search.json passes this one case only because it is stale: its indexed section still documents // and includes note_goto; current source documents backslashes and omits the term. Thus sz.1 note #2 claiming the source fix landed is not borne out by this checkout. Rebuild and repair the current source/smoke pairing in this epic; no duplicate task.

[2026-12-03T09:42:36Z · bob-cli-t2.land] DISCOVERED ISSUE (found by the bob-cli-t2 land agent on bob-cli master b246aedf; not caused by bob-cli-t2): tools/docs/tests/test_capture_token_coverage.py::test_every_capture_token_has_a_literal_query_at_its_heading fails deterministically: "capture token spellings without a literal search query at their heading: '\\<query>' at #slash-picker, '\\\\<query>' at #double-slash-picker". Cause: 3136a4c4 (bob-cli-sz.1, feat(capture)!: move Go To and hash aliases) replaced the literal '/<query>' and '//<query>' cases in docs/_meta/search_smoke.yml with 'task_goto'/'note_goto' instead of the new literal backslash spellings shown in the docs/reference/capture-syntax.md token index. Fix: add search_smoke.yml cases whose query is the literal backslash token for #slash-picker and #double-slash-picker (keep or drop the context-name cases), then rerun uv run --project tools/docs pytest tools/docs/tests/test_capture_token_coverage.py. b246aedf's docs refresh also recorded this as a pre-existing 'literal picker queries' failure. Unlike closed bob-cli-fo, which covered different rows from 42dd9453, this is a new regression, so I filed no task.

[2026-12-03T10:58:27Z · he--code] Approved plan 202612/unstick_ha_w0_sz_landing: see bob-cli-sz.2's USER DECISION note for the updated landing rule.

[2026-12-03T17:10:44Z · bob-cli-tk.land] Superseded by epic bob-cli-tk (plan:202612/slash_goto_dot_hash_alias.md), which reversed this epic's sigil move: bob-cli 2cd09bff (grammar 43) and bob-mac-capture 58b5cfd5. sz.1 (c4ae66b4/3136a4c4 et al., grammar 42) landed and was reverted by 2cd09bff; sz.2 never landed and is closed superseded. Follow-up triage: #1 (rewrite 'x foo \' directive alias test) was fixed by 0a404bec/1557aac1, and that test passes at d467a4c4. #2 and #3 (E0425 note_goto_query_token/task_goto_query_token imports in draft.rs) were fixed during sz.1 and are moot now that 2cd09bff restored grammar 41's claims; master builds. #4 and #6 (search smoke 'note_goto' at #double-slash-picker) were fixed, and just docs-check passes at d467a4c4 (449 doc tests, search smoke green). #5 and #7 (test_capture_token_coverage: no literal query at #slash-picker/#double-slash-picker) were fixed by 2cd09bff restoring the /<query> and //<query> search-smoke cases; the test passes at d467a4c4. #8 points to the sz.2 landing-rule decision, now moot. sz.1 note #1 (rustfmt diff in complete_task_types.rs) was fixed by 15eadfba. bob-cli-t0 got its status note (tk.1, #2): neither half reproduces. No task beads needed. epic-symbols bob-cli-sz: none.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sz.1](bob-cli-sz.1.md) | bob-cli: Go To on \`\\\` and \`\\\\\`, item-start \`/\` types \`#\` | ✓ closed | medium | 2026-12-02 | 1 | 3 |
| [bob-cli-sz.2](bob-cli-sz.2.md) | Mac Capture: follow Bob's Go To sigils and the item-start \`/\` alias | ✓ closed | medium | 2026-12-02 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sz: Move capture Go To to backslash and the item-start hash alias to slash [closed]"]
    n1["bob-cli-sz.1: bob-cli: Go To on `\\` and `\\\\`, item-start `/` types `#` [closed]"]
    n2["bob-cli-sz.2: Mac Capture: follow Bob's Go To sigils and the item-start `/` alias [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sz.1.md) | [bob-cli-sz.1](bob-cli-sz.1.md) | 3 |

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
| read-by | [agent:bob-cli-sr.12][1] | Check whether the Go To epic already tracks the base compile break and stale alias tests | 2 |
| read-by | [agent:bob-cli-sz.1--1][2] | Review parent epic notes for already tracked follow-ups before noting baseline failures | 1 |
| read-by | [agent:bob-cli-t1.4][3] | Check whether the clean-base compile error belongs to this active capture Go To epic | 1 |
| read-by | [agent:bob-cli-t2.land][4] | Check whether the Go To alias epic is still active and owns the smoke query regression | 1 |
| read-by | [agent:bob-cli-tk.land][5] | Land agent for bob-cli-tk must triage and close superseded epic bob-cli-sz | 1 |
| read-by | [agent:h5][6] | Read new epic notes that mention the failing rewrite test | 2 |
| read-by | [agent:research.68.cld][7] | Research: history and status of capture item-start alias epics | 1 |
| read-by | [agent:research.68.gem][8] | Understand the earlier Go To / alias exploration | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sr.12/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sz.1.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tk.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.h5.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.cld/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.gem/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-sg — Ctrl+J moves a close line's inline Work Log entry onto its own bullet

[Bead Pages](../README.md) / bob-cli-sg

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.gp.f0.f0` · **Assignee:** `bob-cli-sg.land`
**Created:** 2026-11-30 17:12:46 EST · **Closed:** 2026-11-30 21:27:28 EST
**Plan:** [202611/ctrl\_j\_close\_log\_bullet.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/ctrl_j_close_log_bullet.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/ctrl_j_close_log_bullet.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/ctrl_j_close_log_bullet.md

<!-- sase:links:end -->

## Description

In Bob Mac Capture, Ctrl+J at the end of an `x` / `x=` close line that holds one inline Work Log entry moves that entry onto its own `- ` bullet and opens a fresh `- ` row, so `x=build3 2 athena agent` becomes `x=build3` / `- 2 athena agent` / `- ` and the draft stays valid. bob computes the edit; the app only applies it.

## Notes

[2026-12-01T02:27:28Z · bob-cli-sg.land] LAND VERIFIED: Reviewed the epic scope and approved plan plan:202611/ctrl_j_close_log_bullet.md, every note on both closed phases bob-cli-sg.1 and bob-cli-sg.2, and their implementation commits. bob-cli 9ce353b8 implements additive, omitted-when-empty newline_edits, shared inline-entry lexing, semantic re-parse verification, bulk/chain offsets, CRLF, complete entries and the explicitly approved dangling_entry=yes branch. Read the actual builder, parser wiring, Rust unit/CLI tests, help and docs. Grammar remains 40, schema remains 1, and no version or changelog edits were made, honoring decisions:mac-capture-is-a-thin-client and decisions:bob-cli-releases-ride-a-daily-train.

Read Mac commits 6a2155f0, 3fd10bc1, efb6f845, and bab65923 plus current decoder, resolver, model freshness gate, controller precedence/native undo branch, tests, fixture provenance, and keyboard docs. Verified tolerant decoding, older-bob fallback, UTF-8/UTF-16 conversion, malformed offsets, stale parses, template/drawer precedence, and native undo coverage. Phase sg.2's final scratch-build/typecheck and portable-check evidence is recorded in its note. Independently verified macOS CI run 46554655013 succeeded for snapshot 311a4cee7aa9f93b2d27153fd650d49c4b440884, including lint/build/test/bundle/signature/launch/install. Fetched that snapshot: its complete tree equals current Mac bab65923 (tree 658f9f2eca319bf369aec3698ed3921f93b1f920).

INTEGRATION: Reviewed non-epic commits from epic creation through bob-cli 8f6d648e and Mac bab65923, including Gap Time stats/periods/ribbon, reconcile/tick cache gates, shared dependent moves, cabinet glossary changes, and documentation repairs. The only subsequent change to an sg-touched bob-cli path is unrelated periods rows in json-outputs.md; newline_edits documentation remains present. The concurrent Mac agenda model change adds only agendaHasDayRibbonTick. No grammar/editor consumer conflicts or required adoption remain. Fetched bob-cli origin/master and confirmed no newer base commits. No integration source edits were necessary.

FOLLOW-UP TRIAGE (sase_new_task): sg.1 note #1 (unused BTreeSet in moved_tests.rs) declined as already fixed by 883e4d53. sg.1 note #2 and sg.2 note #1 are the same pair of Mac documentation budget failures; declined as already repaired by Mac 03fd884b. Independently counted capture-panel=5995, protocol=5992, keyboard=5907 against cap 6000; appended resolution evidence to existing bob-cli-jz and bob-cli-h9 without reopening or adding redundant tasks. Same-type/all-type search, recent task sweep, and active-epic scope review completed. Fresh docs-check ToolRun 2ef3bfea618d3aa6006ed750ce114dd7 passes budgets, generated drift, strict build, URLs, offline links and edit links, then fails search smoke for ~note:block-id||label at #tilde-link. That expectation was added by active s8.6 commit 8f6d648e; recorded DISCOVERED ISSUE on bob-cli-s8 with evidence file:explicit:5aece78308a17bf65ba37151, not new sg work. The historical bob-cli-fo report covers different missing queries. Also independently reproduced the stale installed sase_artifact skill (-n vs -l and move vs copy) and corroborated existing bob-cli-36 with its skill snapshot; no duplicate task.

VERIFICATION: Fresh just check passed on bob-cli 8f6d648e (ToolRun 2d8262ec8209319ebd448881ab6819f3, exit 0, 962.8 seconds), including formatting, clippy, all 8522 library tests and all 4420 CLI tests plus the remaining workspace integration binaries and doctests. No just check-full was run. docs-check has only the separately routed s8 search-smoke failure described above. No remaining sg work or unclosed descendants. sase bead epic-symbols bob-cli-sg reports no entries; this checkout has no just symvision recipe.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-sg.1](bob-cli-sg.1.md) | bob capture-parse reports close-line newline edits | ✓ closed | medium | 2026-11-30 | 1 | 1 |
| [bob-cli-sg.2](bob-cli-sg.2.md) | Mac Capture applies newline edits on Ctrl+J | ✓ closed | medium | 2026-11-30 | 1 | 4 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sg: Ctrl+J moves a close line's inline Work Log entry onto its own bullet [closed]"]
    n1["bob-cli-sg.1: bob capture-parse reports close-line newline edits [closed]"]
    n2["bob-cli-sg.2: Mac Capture applies newline edits on Ctrl+J [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sg.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sg.1/README.md) | [bob-cli-sg.1](bob-cli-sg.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-sg.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sg.2.md) | [bob-cli-sg.2](bob-cli-sg.2.md) | 4 |
| [bbugyi200.apollo.bob-cli-sg.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sg.land/README.md) | [bob-cli-sg](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9ce353b`](https://github.com/bobs-org/bob-cli/commit/9ce353b8073b3b7fb91bedf9d48dcb8274613b77) | feat(capture): report newline edits that move an inline Work Log entry onto its own bullet | [bob-cli-sg.1](bob-cli-sg.1.md) | 2026-11-30 18:07:56 EST |
| bob-mac-capture | [`bob-mac-capture@6a2155f`](https://github.com/bobs-org/bob-mac-capture/commit/6a2155f0dcab8db2a33c07e1a67b4adb93b20803) | feat(capture): apply Bob newline edits on Ctrl+J | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 18:38:06 EST |
| bob-mac-capture | [`bob-mac-capture@3fd10bc`](https://github.com/bobs-org/bob-mac-capture/commit/3fd10bc1a7caa18c997ef2a8922c84c376eece9b) | fix(capture): correct Ctrl+J verification tests | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 19:24:16 EST |
| bob-mac-capture | [`bob-mac-capture@efb6f84`](https://github.com/bobs-org/bob-mac-capture/commit/efb6f84571e8831a058cc59daa26ff5d43e456e3) | fix(capture): correct CRLF test cursor adjustment | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 19:46:17 EST |
| bob-mac-capture | [`bob-mac-capture@bab6592`](https://github.com/bobs-org/bob-mac-capture/commit/bab65923995723fef84e9f259819a0e56226fb79) | fix(walks): preserve dirty state across in-flight refreshes | [bob-cli-sg.2](bob-cli-sg.2.md) | 2026-11-30 20:25:44 EST |
| bob-cli--plans | [`bob-cli--plans@f74fc98`](https://github.com/bobs-org/bob-cli--plans/commit/f74fc98f6f5a86e118392a54cde71a76f2b92616) | docs(plans): mark bob-cli-sg Ctrl+J epic complete | [bob-cli-sg](README.md) | 2026-11-30 21:29:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sg.1][1] | Need parent epic DECISIONS, notes, and whether earlier work landed | 1 |
| read-by | [agent:bob-cli-sg.land][2] | Need the epic scope, children, and linked plan file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sg.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sg.land/README.md

<!-- sase:referenced-by:end -->

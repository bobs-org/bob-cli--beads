# Bead: bob-cli-y7 — Merge Beats into the Outline cabinet, with Align and album links

[Bead Pages](../README.md) / bob-cli-y7

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6q.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6q.plan.md) · **Assignee:** `bob-cli-y7.land`
**Created:** 2026-12-14 20:28:12 EST · **Closed:** 2026-12-15 00:46:54 EST
**Plan:** [202612/merge\_beats\_outline.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/merge_beats_outline.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/merge_beats_outline.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-ya][2] | Follow-up triaged from epic bob-cli-y7's phase notes |
| related | [bead:bob-cli-yb][3] | Follow-up triaged from epic bob-cli-y7's phase notes |
| related | [bead:bob-cli-yc][4] | Follow-up triaged from epic bob-cli-y7's phase notes |
| related | [bead:bob-cli-yd][5] | Follow-up triaged from epic bob-cli-y7's phase notes |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/merge_beats_outline.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ya/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yb/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yc/README.md
[5]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yd/README.md

<!-- sase:links:end -->

## Description

On a bound prose note, one Outline cabinet shows the authored heading tree with album section coverage and beats folded in. It links to its album, and the album links back. `gB` / `bob prose align` lines the album's section choices up with the post's headings in a previewed, undoable write that touches only the album, never the post.

## Notes

[2026-12-15T05:46:54Z · bob-cli-y7.land] Landed by bob-cli-y7.land.

VERIFIED. All 6 phases are closed, and their commits are on master.
- bob-cli: 6cb7d2fb (y7.1 align-model), d68a131d (y7.2 align-cli), 72aec4ea (y7.5 glossary), 222c6df2 (y7.6 glossary).
- bob-plugins: 875e7bcc (y7.4 album links), da008a70 (y7.3 parity), 2aa7b16c (y7.5 merged Outline), 84b96e1e (y7.6 Align sheet).

Read the source and confirmed:
- prose_align.rs has the planner with no leftover dead_code allowances. align.rs is preview by default, with -a/-d/-e/-s/-w through run_standalone.
- prose_align_v1 is advertised in albums/report.rs. The Command Mode prose-align row is in catalog/table.rs.
- Plugins: 241tlb links. 249pa/249pb merged Outline gated on prose_align_v1. cabinetBeatsApplies returns null when merged. 242si-242sl Align sheet plus palette/Command Mode/chip/strip entry points.
- gB is in ~/bob/obsidian_vimrc.md, and the deployed main.js carries align-outline and the merged model.

Decisions honored:
- heading_stubs=never: no note writes.
- retire_beats=yes.
- caret_beats=no: compact TOC.
- reorder=yes: opt-in s:structure item behind a confirm line.
- glossary_update=yes: only the prose-card, cabinet, and prose-album strands were edited, and docs/reference/glossary.md was regenerated.

Child notes addressed:
- y7.1 HANDOFF wired in y7.2.
- y7.3 #1 fixed in y7.5 (proseNoteCardHeadingMatches compares heading words, verified in 249p).
- y7.4 HANDOFF consumed by y7.5/y7.6.
- y7.5 #3 done by y7.6 (222c6df2).
- y7.5 HANDOFF consumed by y7.6.

Re-ran on master 222c6df2: cargo test prose_align (13 planner + 10 CLI pass), albums_prose (11 pass), heading_words incl. the shared fixture (3 pass). just docs-check passed. A debug bob from master previews ~/bob/sase_blog_contents.md as aligned, 0 items, album sase_blog_zettel. epic-symbols: none.

INTEGRATION. The other commits since 6cb7d2fb don't touch prose or albums:
- bob-cli: e805ab23, 32b6a892, 1e287d8f, 8b37b714, 129c4232, d25c60bf, ff09d64d, 644e50ec, e42e4c3e, ac58066d, 39ed6113.
- bob-plugins: 2c8f0883, ce97dbf9, 35af5858, 15221d09.
644e50ec and 39ed6113 edited catalog/completion/json-outputs next to the epic's rows, and the tests and docs-check still pass. Nothing needed rewiring or deduplication.

Note: the installed bob on athena (0.9.0+32.gd25c60b) predates d68a131d. The merged Outline and Align sheet stay dormant there until the daily train or an install brings prose_align_v1, as the plan intends.

FOLLOW-UP TRIAGE:
- y7.1 #2 split_icon non-ASCII labels -> new bob-cli-y9 (bug, small; pre-existing).
- y7.1 #3 heading_words drops wikilink underscores -> new bob-cli-ya (bug, small; pre-existing).
- y7.2 #1 json-outputs.md at its cap -> +1 on bob-cli-s2 (re-measured 6000/6000 on 222c6df2).
- y7.3 #1 -> declined, already fixed by y7.5.
- y7.3 #2 fixture edge cases -> new bob-cli-yb (feature, small; linked to bob-cli-ya).
- y7.4 #1 perf flake -> +1 on bob-cli-vi.
- y7.5 #1 title H1 offered as an add -> new bob-cli-yc (bug, medium). Not treated as an epic defect: it follows the approved contract (post-only at or above album depth -> add), and Bob Prose numbering also counts H1 as depth 1. Excluding title headings is a new cross-repo design choice for Bryan, since the plugin's live join would otherwise go stale. No live prose note has a body H1.
- y7.5 #2 and y7.6 #3 e2e gaps -> merged into new bob-cli-yd (feature, medium).
- y7.5 #3 -> declined, done in 222c6df2.
- y7.6 #1 inline-map Undo -> +1 on bob-cli-y0.
- y7.6 #2 escaped emoji -> +1 on bob-cli-y1.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-y7.1](bob-cli-y7.1.md) | Align planner and report contract (bob-cli) | ✓ closed | medium | 2026-12-14 | 1 | 1 |
| [bob-cli-y7.2](bob-cli-y7.2.md) | bob prose align command and prose\_align\_v1 (bob-cli) | ✓ closed | medium | 2026-12-14 | 1 | 1 |
| [bob-cli-y7.3](bob-cli-y7.3.md) | Plugin heading-words parity (bob-plugins) | ✓ closed | small | 2026-12-14 | 1 | 1 |
| [bob-cli-y7.4](bob-cli-y7.4.md) | Album link on Outline and the album's way back (bob-plugins) | ✓ closed | small | 2026-12-14 | 1 | 1 |
| [bob-cli-y7.5](bob-cli-y7.5.md) | Merged Outline cabinet (bob-plugins) | ✓ closed | medium | 2026-12-14 | 1 | 2 |
| [bob-cli-y7.6](bob-cli-y7.6.md) | Align sheet, gB, and Align entry points (bob-plugins + vault vimrc) | ✓ closed | medium | 2026-12-14 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y7: Merge Beats into the Outline cabinet, with Align and album links [closed]"]
    n1["bob-cli-y7.1: Align planner and report contract (bob-cli) [closed]"]
    n2["bob-cli-y7.2: bob prose align command and prose_align_v1 (bob-cli) [closed]"]
    n3["bob-cli-y7.3: Plugin heading-words parity (bob-plugins) [closed]"]
    n4["bob-cli-y7.4: Album link on Outline and the album's way back (bob-plugins) [closed]"]
    n5["bob-cli-y7.5: Merged Outline cabinet (bob-plugins) [closed]"]
    n6["bob-cli-y7.6: Align sheet, gB, and Align entry points (bob-plugins + vault vimrc) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n5
    n3 -.-> n5
    n4 -.-> n5
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y7.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.1/README.md) | [bob-cli-y7.1](bob-cli-y7.1.md) | 1 |
| [bbugyi200.athena.bob-cli-y7.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.2/README.md) | [bob-cli-y7.2](bob-cli-y7.2.md) | 1 |
| [bbugyi200.athena.bob-cli-y7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.3/README.md) | [bob-cli-y7.3](bob-cli-y7.3.md) | 1 |
| [bbugyi200.athena.bob-cli-y7.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.4/README.md) | [bob-cli-y7.4](bob-cli-y7.4.md) | 1 |
| [bbugyi200.athena.bob-cli-y7.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.5/README.md) | [bob-cli-y7.5](bob-cli-y7.5.md) | 2 |
| [bbugyi200.athena.bob-cli-y7.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.6/README.md) | [bob-cli-y7.6](bob-cli-y7.6.md) | 2 |
| [bbugyi200.athena.bob-cli-y7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md) | [bob-cli-y7](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@875e7bc`](https://github.com/bobs-org/bob-plugins/commit/875e7bcc57d9e793c80cff576c50685463ac59a0) | feat(prose): link a bound post and its album from both ends | [bob-cli-y7.4](bob-cli-y7.4.md) | 2026-12-14 20:58:28 EST |
| bob-cli | [`6cb7d2f`](https://github.com/bobs-org/bob-cli/commit/6cb7d2fbaefaa934adc18a23e4d6b03e14dd8caf) | feat(prose): plan album alignment against the post's headings | [bob-cli-y7.1](bob-cli-y7.1.md) | 2026-12-14 21:31:09 EST |
| bob-plugins | [`bob-plugins@da008a7`](https://github.com/bobs-org/bob-plugins/commit/da008a70a5caf3b3b77184e28e745425fcd7243f) | fix(beats): read heading words exactly as bob does | [bob-cli-y7.3](bob-cli-y7.3.md) | 2026-12-14 21:49:45 EST |
| bob-cli | [`d68a131`](https://github.com/bobs-org/bob-cli/commit/d68a131d785de0475917a75cd49b0ca0e6f8fcc6) | feat(prose): align an album's sections with its note's headings | [bob-cli-y7.2](bob-cli-y7.2.md) | 2026-12-14 22:49:52 EST |
| bob-cli | [`72aec4e`](https://github.com/bobs-org/bob-cli/commit/72aec4ea313646c425d97520987e47c844d96d54) | docs(memory): describe the merged Outline in the prose glossary | [bob-cli-y7.5](bob-cli-y7.5.md) | 2026-12-14 23:24:13 EST |
| bob-plugins | [`bob-plugins@2aa7b16`](https://github.com/bobs-org/bob-plugins/commit/2aa7b16c670319555e3b811ce6ab15745be7f594) | feat(ledger-tools): merge the album's beats into the Prose Card Outline | [bob-cli-y7.5](bob-cli-y7.5.md) | 2026-12-14 23:24:46 EST |
| bob-cli | [`222c6df`](https://github.com/bobs-org/bob-cli/commit/222c6df2784c9d92e6dfbd526752be43f1c13783) | docs(memory): add gB and the Align sheet to the prose glossary | [bob-cli-y7.6](bob-cli-y7.6.md) | 2026-12-15 00:13:19 EST |
| bob-plugins | [`bob-plugins@84b96e1`](https://github.com/bobs-org/bob-plugins/commit/84b96e1e12870baf565f49b07a354435538b8304) | feat(ledger-tools): add the Align sheet that previews and applies bob prose align | [bob-cli-y7.6](bob-cli-y7.6.md) | 2026-12-15 00:14:50 EST |
| bob-cli--plans | [`bob-cli--plans@6ddee3c`](https://github.com/bobs-org/bob-cli--plans/commit/6ddee3c40722928953a4b28276238cd0cf48f597) | chore(plans): mark merge\_beats\_outline done after landing bob-cli-y7 | [bob-cli-y7](README.md) | 2026-12-15 00:47:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.1][1] | Need epic context and notes | 1 |
| read-by | [agent:bob-cli-y7.4][2] | Need epic context and phase list | 1 |
| read-by | [agent:bob-cli-y7.5][3] | Check phase statuses for what gB/Align exists before glossary edit | 1 |
| read-by | [agent:bob-cli-y7.6][4] | Need epic context and sibling phase status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.6/README.md

<!-- sase:referenced-by:end -->

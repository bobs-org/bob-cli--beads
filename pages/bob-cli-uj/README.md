# Bead: bob-cli-uj — Album subtracks: a choice outline whose tracks read as chapters

[Bead Pages](../README.md) / bob-cli-uj

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.7r.final.w0` · **Assignee:** `bob-cli-uj.land`
**Created:** 2026-12-05 07:53:57 EST · **Closed:** 2026-12-05 16:51:40 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/album_subtracks.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-v2][2] | The subtracks epic (outline_updates phase) introduced the tracks consequence whose rewrites over-report |

_Plus 16 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-v2/README.md

<!-- sase:links:end -->

## Description

Any choice of a single-value Choices field can name another choice of the same field as its `parent` (`key: {label, parent}`), recursively. Records keep their flat key. `bob albums sync` writes each subtrack at `<album>/tracks/<field>/<ancestors…>/<key>.md` and renders every parent track as a chapter: its own records, then each subtrack as a section one heading level deeper. `[n`/`]n` walk sibling subtracks and `↑` climbs one level. An invalid outline holds only that field's tracks. The outline then reaches the record walk, the `[!records]` index, PDF editions, capture completion, and every Obsidian card. The pilot nests `sase_blog_zettel`'s abstraction sections under 🧱 What is SASE?.

## Notes

[2026-12-05T16:47:58Z · research.7y.cld] DISCOVERED ISSUE: uj.7's capture breadcrumb is not visible in the live Mac app. In a real record draft (e.g. 'Post @sase_blog_zettel/' + '- section:: '), record_value candidates route to CaptureRecordCompletionSurface .cardValue and render in RecordCardView.valueScroller (bob-mac-capture Sources/BobMacCapture/RecordCardView.swift ~691-739): a horizontal capsule strip that reads only display/label/value/replacement and never reads candidate.detail. Commit 52cc0e31 mapped detail only into CompletionRowContent (the generic CompletionList), which appears only as a fallback when no Record Card is up. Impact: uj.12 pilot acceptance of 'capture breadcrumbs' will fail on the Mac unless the Record Card renders detail (a vertical choice list with depth indentation is proposed in research:202612/album_choice_meaning_beside_every_name__cld.md §4.4/§6). Ref: file:explicit:f539e8ce8db291f53fde3ea0

[2026-12-05T17:44:34Z · bob-cli-uk.1] Hand-off from bob-cli-uk (described album choices), for any rebase onto uk.1's contract:

1. RecordChoice gains `description: Option<String>`. Add `description: None` to any new struct literal when you rebase.
2. `description` is a sibling of `label` and `parent` in the choice mapping. The capture `detail` field keeps its exact uj.7 breadcrumb meaning.
3. Clearing a parent keeps every other key. An entry compacts to `key: label` only when `label` is its sole remaining key. This lands in uk.2 (update_ops).
4. `bob albums check` reports `album_choice_description_missing` warnings on every album until the backfill. They are not regressions for "no new findings" or zero-change proofs, and they never reach stored bytes.
5. No `description:` reaches the vault until uj.4 and uj.6 have finished their live-vault zero-change proofs, because backfill waits on stored_pages (uk.5), which waits on them. The blog's description write takes a separate guarded envelope from uj.12's outline write.
6. Capture breadcrumbs become visible in the Mac Record Card when uk.6 (mac_choice_list) lands. uj.12's acceptance should not block on that.

[2026-12-05T20:12:39Z · bob-cli-uj.land] LAND TRIAGE of PROPOSED FOLLOW-UPs and notes: (1) pandoc 3.1.3 commonmark_x+alerts failures (uj.1, uj.2, uj.4, uj.5) -> NEW task bob-cli-ul; not caused by uj, introduced by 617149f8 (bob-cli-tt.2, closed); linked related to bob-cli-sy. (2) bob-plugins test-editor-update-cpu-performance budget (uj.10, uj.11) -> NEW flake task bob-cli-um; fails on clean master. (3) Schema-writer e2e 'repaired source must report no issues' (uj.11 #3) -> NEW bug task bob-cli-un; the root cause is the assertion counting warnings (album_tracks_stale since 410ab898, plus uk.1's description warning); not caused by uj; linked related to bob-cli-uk. (4) uj.11 block-id-prompt-task-links-api-performance 51.6>50 ms: DECLINED, a single observation on a dirty tree that passed at 37 ms on HEAD, below the bar for a flake report. (5) Docs-check drift (uj.4 #2 json-outputs budget; uj.9/10/11 generated glossary/decisions): DECLINED, already resolved by c6e024ad and 0343abcc; just docs-check passes on 0343abcc. (6) uj.7 macOS CI for 52cc0e31: DECLINED, resolved; the bob-mac-capture CI run 47537702828 is green on that exact SHA. (7) uj.12 #2 unused group_records import (clippy -D unused, caused by uj.6): FIXED by the land agent (moved to the album.rs test module); just lint passes. (8) uj.12 #3 athena/mac host train lag: DECLINED, the daily release train ships album_subtracks_v1 with no agent action needed, and old bob already fails closed (schema_invalid) per uj.12. (9) Epic note #1, Mac Record Card not showing breadcrumb detail: owned by active epic bob-cli-uk phase uk.6 (mac_choice_list), per the uk.1 hand-off note #6; no new task. (10) uj.9 #3 / uj.12 #4 real-Obsidian nested acceptance: RUN by the land agent on athena (snap Obsidian + xvfb, HEAD bob first on PATH) and it FAILS in light and dark at acceptance-root-live. The header on parent chapter pages is not absorbed because bob-plugins 249zf0-track-card-header-region.js trackHeaderParseClause rejects uj.4's ' or nested under it' membership clause ('the membership sentence is edited' on root/branch/peer), and trackHeaderParseTally rejects the 'all in subtracks' tally fragment. This is epic-caused remaining work -> lander tale. (11) uk.2's failing unit test choice_and_field_descriptions_normalize_set_clear_and_keep_parents -> DISCOVERED ISSUE note on bob-cli-uk.

[2026-12-05T21:51:40Z · bob-cli-uj.land] Implemented the approved plan: parent track ownership now recognizes the writer's split chapter tally and exact nested-under marker; Records cabinet Reading navigation resolves the active preview and target heading. Plugin build and build:check passed; focused plugin tests passed 72/72. Real Obsidian acceptance on athena passed 72/72 in light and dark themes. Synced bob-ledger-tools to ~/bob after inclusion proof b0b891f; read-only live-vault parsing confirmed the parent track and macros subtrack headers with damage=null. cargo clippy --all-targets --all-features and just docs-check passed. Full plugin test:unit had 11,363 pass, 7 skipped, 1 unrelated CLI perf-option test failure recorded as bob-cli-uo. Athena all-suite acceptance also exposed 4 ownership/floor failures reproduced against the pre-uk bundle and recorded on bob-cli-uk; outside this plan's scope. Apollo's post-sync startup smoke command could not run because /snap/bin/obsidian is absent; the real Obsidian acceptance suite did run on athena.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-uj.1](bob-cli-uj.1.md) | Choice outline: parse \`{label, parent}\`, derive one canonical tree, hold bad outlines | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.10](bob-cli-uj.10.md) | Album Card outline: nested \`\[!records\]\` groups fold and link at every level | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.11](bob-cli-uj.11.md) | Choice pickers: Record Card breadcrumb and tree picker, Schema Card parent picker | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.12](bob-cli-uj.12.md) | Pilot: nest the SASE blog's abstraction sections, accept, and record memory | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.2](bob-cli-uj.2.md) | Outline-safe \`bob albums update\`: preserve, refuse, and reparent | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.3](bob-cli-uj.3.md) | Subtrack pages: nested paths, sibling rings, inclusive membership, JSON | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.4](bob-cli-uj.4.md) | Chapter pages: a parent track reads its whole subtree | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.5](bob-cli-uj.5.md) | Outline order: record walk and \`\[!records\]\` index follow the tree | ✓ closed | medium | 2026-12-05 | 1 | 4 |
| [bob-cli-uj.6](bob-cli-uj.6.md) | Edition chapters: album PDFs nest outline groups | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.7](bob-cli-uj.7.md) | Capture breadcrumbs: record-value completions show where a choice lives | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.8](bob-cli-uj.8.md) | Plugin paths: every track parser, ring, and heading reader learns nesting | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.9](bob-cli-uj.9.md) | Track Card outline: crumbs, chapter contents, choice tree, real-Obsidian e2e | ✓ closed | medium | 2026-12-05 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uj: Album subtracks: a choice outline whose tracks read as chapters [closed]"]
    n1["bob-cli-uj.1: Choice outline: parse `{label, parent}`, derive one canonical tree, hold bad outlines [closed]"]
    n2["bob-cli-uj.10: Album Card outline: nested `[!records]` groups fold and link at every level [closed]"]
    n3["bob-cli-uj.11: Choice pickers: Record Card breadcrumb and tree picker, Schema Card parent picker [closed]"]
    n4["bob-cli-uj.12: Pilot: nest the SASE blog's abstraction sections, accept, and record memory [closed]"]
    n5["bob-cli-uj.2: Outline-safe `bob albums update`: preserve, refuse, and reparent [closed]"]
    n6["bob-cli-uj.3: Subtrack pages: nested paths, sibling rings, inclusive membership, JSON [closed]"]
    n7["bob-cli-uj.4: Chapter pages: a parent track reads its whole subtree [closed]"]
    n8["bob-cli-uj.5: Outline order: record walk and `[!records]` index follow the tree [closed]"]
    n9["bob-cli-uj.6: Edition chapters: album PDFs nest outline groups [closed]"]
    n10["bob-cli-uj.7: Capture breadcrumbs: record-value completions show where a choice lives [closed]"]
    n11["bob-cli-uj.8: Plugin paths: every track parser, ring, and heading reader learns nesting [closed]"]
    n12["bob-cli-uj.9: Track Card outline: crumbs, chapter contents, choice tree, real-Obsidian e2e [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n1 -.-> n5
    n1 -.-> n6
    n1 -.-> n8
    n1 -.-> n10
    n2 -.-> n3
    n3 -.-> n4
    n5 -.-> n3
    n5 -.-> n4
    n6 -.-> n7
    n6 -.-> n11
    n7 -.-> n4
    n7 -.-> n12
    n8 -.-> n2
    n8 -.-> n9
    n9 -.-> n4
    n10 -.-> n4
    n11 -.-> n12
    n12 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.1/README.md) | [bob-cli-uj.1](bob-cli-uj.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.10/README.md) | [bob-cli-uj.10](bob-cli-uj.10.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.11/README.md) | [bob-cli-uj.11](bob-cli-uj.11.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.12/README.md) | [bob-cli-uj.12](bob-cli-uj.12.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.2/README.md) | [bob-cli-uj.2](bob-cli-uj.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.3/README.md) | [bob-cli-uj.3](bob-cli-uj.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.4/README.md) | [bob-cli-uj.4](bob-cli-uj.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.5.md) | [bob-cli-uj.5](bob-cli-uj.5.md) | 4 |
| [bbugyi200.apollo.bob-cli-uj.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.6/README.md) | [bob-cli-uj.6](bob-cli-uj.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.7/README.md) | [bob-cli-uj.7](bob-cli-uj.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.8/README.md) | [bob-cli-uj.8](bob-cli-uj.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.9/README.md) | [bob-cli-uj.9](bob-cli-uj.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.land/README.md) | [bob-cli-uj](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`475d3ca`](https://github.com/bobs-org/bob-cli/commit/475d3ca262f1e07f8b34cdaef7528cf3e9c6bec4) | feat(records): add choice outline hierarchy with parent validation | [bob-cli-uj.1](bob-cli-uj.1.md) | 2026-12-05 09:35:53 EST |
| bob-cli | [`3bc5da9`](https://github.com/bobs-org/bob-cli/commit/3bc5da90dfa76903b0dc73541b7cb65a861bef2d) | feat(albums): order walk and index by choice outline | [bob-cli-uj.5](bob-cli-uj.5.md) | 2026-12-05 10:15:13 EST |
| bob-cli | [`d1741d2`](https://github.com/bobs-org/bob-cli/commit/d1741d25c8abe5b36f2e648f90ea8e53ef993fcd) | feat(albums): keep mapping-form choices through albums update | [bob-cli-uj.2](bob-cli-uj.2.md) | 2026-12-05 10:29:41 EST |
| bob-cli | [`a36d67a`](https://github.com/bobs-org/bob-cli/commit/a36d67a66e9dfde27880233fd1a28375a1f8adfe) | feat(capture-complete): order record choices in outline pre-order with breadcrumb detail | [bob-cli-uj.7](bob-cli-uj.7.md) | 2026-12-05 10:40:59 EST |
| bob-cli | [`00cf41b`](https://github.com/bobs-org/bob-cli/commit/00cf41b14372afd2df6943064f3e7c7b6c1d4aa3) | feat(albums): write subtracks at nested paths with sibling rings and inclusive JSON | [bob-cli-uj.3](bob-cli-uj.3.md) | 2026-12-05 10:55:04 EST |
| bob-cli | [`7bd5bee`](https://github.com/bobs-org/bob-cli/commit/7bd5bee9d29e7314be4dd78bcc316eb90d084ac9) | test(albums): fix outline-order membership assertion | [bob-cli-uj.5](bob-cli-uj.5.md) | 2026-12-05 10:55:17 EST |
| bob-cli | [`c0a0c24`](https://github.com/bobs-org/bob-cli/commit/c0a0c24dbfd7ccd112b9f9cd26b7f7abc5b4b436) | fix(albums): pass declaration to track projection test | [bob-cli-uj.5](bob-cli-uj.5.md) | 2026-12-05 11:11:10 EST |
| bob-plugins | [`bob-plugins@13b93e7`](https://github.com/bobs-org/bob-plugins/commit/13b93e73975852be1b9bc1bcd2f20e068db4f3ef) | feat(track-cards): support nested card\_paths with ancestors | [bob-cli-uj.8](bob-cli-uj.8.md) | 2026-12-05 11:19:41 EST |
| bob-cli | [`8e2e3e3`](https://github.com/bobs-org/bob-cli/commit/8e2e3e3c1004d9f31866d831eccfbc4ffabf325b) | test(albums): update report capability expectations | [bob-cli-uj.5](bob-cli-uj.5.md) | 2026-12-05 11:33:44 EST |
| bob-cli | [`25180b1`](https://github.com/bobs-org/bob-cli/commit/25180b1db139b953241f9e0a6ac6d4ed9af4cab4) | feat(albums): render parent tracks as nested chapter pages | [bob-cli-uj.4](bob-cli-uj.4.md) | 2026-12-05 12:16:35 EST |
| bob-cli | [`0cf840d`](https://github.com/bobs-org/bob-cli/commit/0cf840d291f674bc14dacaf32651f01eeb3c782d) | feat(highlights): nest album PDF edition chapters | [bob-cli-uj.6](bob-cli-uj.6.md) | 2026-12-05 12:38:08 EST |
| bob-plugins | [`bob-plugins@a1cc6bc`](https://github.com/bobs-org/bob-plugins/commit/a1cc6bcf077868d1e6bb24d6058e7966324beef9) | feat(track-cards): render nested album track outlines | [bob-cli-uj.9](bob-cli-uj.9.md) | 2026-12-05 12:52:59 EST |
| bob-plugins | [`bob-plugins@cd2872d`](https://github.com/bobs-org/bob-plugins/commit/cd2872d7696a922768f3cf21dead34944449178c) | feat(album-cards): fold nested \[!records\] outline groups at every level | [bob-cli-uj.10](bob-cli-uj.10.md) | 2026-12-05 13:13:44 EST |
| bob-plugins | [`bob-plugins@30e550e`](https://github.com/bobs-org/bob-plugins/commit/30e550e59dbbaeca54c2323c36b37a8a025bb1ef) | feat(album-cards): nest choice pickers with breadcrumbs and Schema Parent | [bob-cli-uj.11](bob-cli-uj.11.md) | 2026-12-05 13:54:04 EST |
| bob-cli | [`0343abc`](https://github.com/bobs-org/bob-cli/commit/0343abcc0d2f32d622e08c2f189deb496bd69042) | docs(memory): pilot album-subtrack glossary term, strand corrections, and decision record | [bob-cli-uj.12](bob-cli-uj.12.md) | 2026-12-05 14:23:09 EST |
| bob-cli | [`0ed2923`](https://github.com/bobs-org/bob-cli/commit/0ed2923239bd61bcfb04591a7d91ba84ad96e753) | fix(highlights): move test-only group\_records import into album edition tests | [bob-cli-uj](README.md) | 2026-12-05 15:15:18 EST |
| bob-plugins | [`bob-plugins@e687ed8`](https://github.com/bobs-org/bob-plugins/commit/e687ed8d547e841a496bdc4bf58f8b18269fd764) | fix(track-card): recognize nested parent chapter headers | [bob-cli-uj](README.md) | 2026-12-05 16:53:01 EST |
| bob-cli--plans | [`bob-cli--plans@cc9bcd8`](https://github.com/bobs-org/bob-cli--plans/commit/cc9bcd8f87ee214405bb3f19a5678dd47b647d32) | docs(plan): mark album subtracks plan complete | [bob-cli-uj](README.md) | 2026-12-05 16:53:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3.1.2][1] | Check whether the failing track-card test is tracked | 1 |
| read-by | [agent:bob-cli-uj.1][2] | need epic scope | 1 |
| read-by | [agent:bob-cli-uj.3][3] | Need epic scope for subtrack_pages phase | 1 |
| read-by | [agent:bob-cli-uj.4][4] | Need parent epic DECISIONS, phases, and overall design | 1 |
| read-by | [agent:bob-cli-uj.7][5] | Need parent epic context | 1 |
| read-by | [agent:bob-cli-uj.8][6] | check epic status | 1 |
| read-by | [agent:bob-cli-uj.land][7] | Need the parent link | 2 |
| read-by | [agent:bob-cli-uk.1][8] | Need uj phase IDs for coordination edges and notes | 1 |
| read-by | [agent:research.7y.cdx][9] | Determine whether choice-description work can proceed concurrently | 2 |
| read-by | [agent:research.7y.cld][10] | Understand in-progress epic to plan parallel album choice description work | 1 |
| read-by | [agent:research.7y.grk][11] | Need epic scope and status to judge coordination with choice descriptions | 1 |
| read-by | [agent:research.7y.mus][12] | research album choice descriptions coordination with subtracks epic | 1 |
| read-by | [agent:research.8w.cdx][13] | Research completed capture foundation and parallel annotation-routing epic | 1 |
| read-by | [agent:research.8w.cld][14] | Understand the parallel epic to plan concurrency with new capture type filters | 1 |
| read-by | [agent:research.8w.grk][15] | Need uj epic status to judge parallel-work constraint | 1 |
| read-by | [agent:research.8w.mus][16] | Research capture type filters parallel work with uj | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.8/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uk.1/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7y.cdx/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7y.cld/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7y.grk/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7y.mus/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8w.cdx/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8w.cld/README.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8w.grk/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.8w.mus/README.md

<!-- sase:referenced-by:end -->

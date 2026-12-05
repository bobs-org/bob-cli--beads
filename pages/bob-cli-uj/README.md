# Bead: bob-cli-uj — Album subtracks: a choice outline whose tracks read as chapters

[Bead Pages](../README.md) / bob-cli-uj

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7r.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7r.final.w0.md) · **Assignee:** `bob-cli-uj.land`
**Created:** 2026-12-05 07:53:57 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/album_subtracks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md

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

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-uj.1](bob-cli-uj.1.md) | Choice outline: parse \`{label, parent}\`, derive one canonical tree, hold bad outlines | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.10](bob-cli-uj.10.md) | Album Card outline: nested \`\[!records\]\` groups fold and link at every level | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.11](bob-cli-uj.11.md) | Choice pickers: Record Card breadcrumb and tree picker, Schema Card parent picker | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-uj.12](bob-cli-uj.12.md) | Pilot: nest the SASE blog's abstraction sections, accept, and record memory | ◐ in_progress | small | 2026-12-05 | 1 | 0 |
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
    n0["bob-cli-uj: Album subtracks: a choice outline whose tracks read as chapters [in_progress]"]
    n1["bob-cli-uj.1: Choice outline: parse `{label, parent}`, derive one canonical tree, hold bad outlines [closed]"]
    n2["bob-cli-uj.10: Album Card outline: nested `[!records]` groups fold and link at every level [closed]"]
    n3["bob-cli-uj.11: Choice pickers: Record Card breadcrumb and tree picker, Schema Card parent picker [closed]"]
    n4["bob-cli-uj.12: Pilot: nest the SASE blog's abstraction sections, accept, and record memory [in_progress]"]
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
| [bbugyi200.apollo.bob-cli-uj.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.12/README.md) | [bob-cli-uj.12](bob-cli-uj.12.md) | 0 |
| [bbugyi200.apollo.bob-cli-uj.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.2/README.md) | [bob-cli-uj.2](bob-cli-uj.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.3/README.md) | [bob-cli-uj.3](bob-cli-uj.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.4/README.md) | [bob-cli-uj.4](bob-cli-uj.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.5.md) | [bob-cli-uj.5](bob-cli-uj.5.md) | 4 |
| [bbugyi200.apollo.bob-cli-uj.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.6/README.md) | [bob-cli-uj.6](bob-cli-uj.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.7/README.md) | [bob-cli-uj.7](bob-cli-uj.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.8/README.md) | [bob-cli-uj.8](bob-cli-uj.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.9/README.md) | [bob-cli-uj.9](bob-cli-uj.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-uj.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.land/README.md) | [bob-cli-uj](README.md) | 0 |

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

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.1][1] | need epic scope | 1 |
| read-by | [agent:bob-cli-uj.3][2] | Need epic scope for subtrack_pages phase | 1 |
| read-by | [agent:bob-cli-uj.4][3] | Need parent epic DECISIONS, phases, and overall design | 1 |
| read-by | [agent:bob-cli-uj.7][4] | Need parent epic context | 1 |
| read-by | [agent:bob-cli-uj.8][5] | check epic status | 1 |
| read-by | [agent:research.7y.cdx][6] | Determine whether choice-description work can proceed concurrently | 2 |
| read-by | [agent:research.7y.cld][7] | Understand in-progress epic to plan parallel album choice description work | 1 |
| read-by | [agent:research.7y.grk][8] | Need epic scope and status to judge coordination with choice descriptions | 1 |
| read-by | [agent:research.7y.mus][9] | research album choice descriptions coordination with subtracks epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.8/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.7y.cdx/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.7y.cld/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.7y.grk/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.7y.mus/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-up — Printed outlines: album, track, and record PDFs that read like the album

[Bead Pages](../README.md) / bob-cli-up

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.hu](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.hu.md) · **Assignee:** `bob-cli-up.land`
**Created:** 2026-12-05 18:29:40 EST · **Closed:** 2026-12-06 04:51:08 EST
**Plan:** [202612/printed\_outlines.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/printed_outlines.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/printed_outlines.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/printed_outlines.md

<!-- sase:links:end -->

## Description

`bob ref create` prints an album's choice outline as the book's structure and its descriptions as the book's voice. Album editions nest sections with depth-aware typography, an indented Contents with one-line abstracts, and a Key that defines every described chip. `-S` selects whole subtrees. Track pages print as track editions: the chapter typeset from source records, with the choice description as its dek. Record editions print again, and their kicker names the record's place in the outline. Undescribed flat editions keep today's projected bytes.

## Notes

[2026-12-06T08:27:37Z · bob-cli-up.land] LAND TRIAGE of child PROPOSED FOLLOW-UPs: (1) bob-cli-up.2 #1 (just docs-check generated drift in glossary.md/decisions.md) DECLINED as already resolved: 0a873cca regenerated both pages and just docs-check passes on 11b31ee1 (449 passed, 1 skipped). (2) bob-cli-up.4 #1 (standardize the Pandoc used by just check; 3.1.3 rejects commonmark_x alerts) is a semantic duplicate of bob-cli-ul: corroborated with +1 (with pandoc 3.1.11.1 on PATH every pandoc-gated test passes). (3) bob-cli-up.5 #1 + bob-cli-up.3 #2 (tall_callouts profile test needs pdftotext) filed as new task bob-cli-uq (ci, small; related bob-cli-9i); not caused by this epic (test from bob-cli-ts.1 f8f88e6e). (4) bob-cli-up.5 #2 (debug cache tests ENOSPC when the disk is full) DECLINED: failing loudly on a full disk is correct, the error already names StorageFull, and all pass once space exists; the actionable issue is apollo's disk usage (97% full), which is host maintenance, not bob-cli code. (5) Land-review finding: the -S refusals (unknown name, record edition, leaf track) exit 1 although help/docs/plan say exit 2. Pre-existing (bob-cli-u6), so corroborated bob-cli-u6 with +1 rather than treating it as epic work.

[2026-12-06T08:29:42Z · bob-cli-up.land] LAND REVIEW (11b31ee1): verified all five phases against plan:202612/printed_outlines.md. just check with pandoc 3.1.11.1 is green except the pdftotext-missing tall_callouts test (bob-cli-uq); just docs-check is green. Only docs commits 0a873cca/192e38be landed between the epic's commits; both are still accurate. Remaining epic-caused gaps, planned as a landing tale: (a) -M on an unavailable track refuses, because plan_snapshot runs before the plain branch, even though the refusal says to pass -M; (b) note.lua re-parses the Key label/rule and the group kicker attributes (now carrying ancestor choice labels) as commonmark_x, so *, $, and <b> are not inert; (c) a Key entry is admitted for any field with a rule even when no printed card shows that field; (d) the dry-run track: section count ignores -S; (e) the spec'd test that track-edition order equals the stored page's order is missing; (f) docs need the matching corrections. Epic-symbols: none.

[2026-12-06T09:51:08Z · bob-cli-up.land] Land review read the epic, all five phase beads and their notes, and commits bb733114, 79ab7539, 911d146b, 3d3a4183, and 11b31ee1 against plan:202612/printed_outlines.md. It confirmed: record anchors (\hypertarget); class-based depth openers and records, the Contents indent, and bookmarksdepth=5; sibling-position kickers with inclusive counts; -S subtree selection with ancestor context; ledes, the Contents rule and abstracts, and the Key; Track editions: classification, refusals, the shared album_walk_order, track_tally_head reuse, name, title, provenance, dry run, help, and docs.

Integration: only the docs commits 0a873cca and 192e38be landed meanwhile; both are still accurate.

Land fixes (plan:202612/printed_outlines_landing.md): typed AlbumProjectionError so -M on an unavailable track falls through to the ordinary vault-note plan with a warning (valid tracks keep the album-qualified name); note.lua literal_inlines for Key label/rule, group kicker, and card field label; Key entries require used_choices.contains_key; dry-run track: section count uses the projected EditionGroup tree; track-edition record order matches render_track_with_cache stored pages (parent+leaf; no production order bug); docs/highlights-create.md and bob ref create --help restated. Cargo.toml versions, CHANGELOG.md, memory notes, and -S exit codes were not touched.

Gates: cargo fmt --all -- --check passed. just check with pandoc 3.1.11.1 first on PATH: 9065 lib tests passed, 6 ignored, 1 failed — tall_callouts_and_embeds_break_across_pages_with_all_text_present (pdftotext missing, bob-cli-uq). Remaining workspace targets passed. just docs-check passed (449 tests, 1 skipped). Live `bob ref create sase_blog_zettel/tracks/section/what -d` succeeded (track · 48 records · writes: none). sase bead epic-symbols bob-cli-up listed none. justfile has no symvision recipe.

Follow-ups: see the LAND TRIAGE note (bob-cli-ul +1, bob-cli-uq filed, bob-cli-u6 +1, two declined).

[2026-12-06T11:01:22Z · bob-cli-up.land] This turn implemented plan:202612/printed_outlines_landing.md on disk (previous close at 09:51Z was stale: the landing-tale code was not in HEAD 4a9bdfd9). Land review still stands for commits bb733114, 79ab7539, 911d146b, 3d3a4183, and 11b31ee1 against plan:202612/printed_outlines.md.

Land fixes now in the workspace: typed AlbumProjectionError so -M on an unavailable track falls through to the ordinary vault-note plan with a warning (valid tracks keep the album-qualified name); note.lua literal_inlines for Key label/rule, group kicker, and card field label; Key entries require used_choices.contains_key; dry-run track: section count uses the projected EditionGroup tree; track-edition record order matches render_track_with_cache stored pages (parent+leaf); docs/highlights-create.md and bob ref create --help restated. Cargo.toml versions, CHANGELOG.md, memory notes, and -S exit codes were not touched.

Gates: cargo fmt --all -- --check passed. just check with pandoc 3.1.11.1 first on PATH: 9069 lib tests passed, 6 ignored, 1 failed — tall_callouts_and_embeds_break_across_pages_with_all_text_present (pdftotext missing, bob-cli-uq). CLI: 4673 passed; 5 failed on HEAD 4a9bdfd9 field-description warning counts/capabilities (albums_human_list, albums_list_and_check_json_shape, albums_root_filter, albums_schema_suggestion, records::update_envelope_capability_in_album_reports) — recorded on bob-cli-ur, not this epic. New landing tests passed (track_plain_unavailable_falls_back_to_ordinary_name, track_plain_valid_keeps_album_qualified_name, key_and_kicker_attribute_text_stays_literal). just docs-check passed (449 tests, 1 skipped). Live `bob ref create sase_blog_zettel/tracks/section/what -d` succeeded (track · 48 records · writes: none). sase bead epic-symbols bob-cli-up listed none. justfile has no symvision recipe. plan:202612/printed_outlines.md and printed_outlines_landing.md status set to done.

Follow-ups: see the LAND TRIAGE note (bob-cli-ul +1, bob-cli-uq filed, bob-cli-u6 +1, two declined).

[2026-12-06T11:01:43Z · bob-cli-up.land] Printed outlines landed: land-review gaps fixed, gates verified, epic plan marked done.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-up.1](bob-cli-up.1.md) | Record editions print again: emit the record's own destination | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-up.2](bob-cli-up.2.md) | Nested print: depth-aware openers, records, Contents, bookmarks, kickers, and subtree \`-S\` | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-up.3](bob-cli-up.3.md) | Described print: styled ledes, Contents abstracts and rule, and the Key | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-up.4](bob-cli-up.4.md) | Track editions: \`bob ref create \<track\>\` prints the chapter from source records | ✓ closed | medium | 2026-12-05 | 1 | 2 |
| [bob-cli-up.5](bob-cli-up.5.md) | Acceptance: real renders on a scratch vault, visual review, and hand-off | ✓ closed | small | 2026-12-05 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-up: Printed outlines: album, track, and record PDFs that read like the album [closed]"]
    n1["bob-cli-up.1: Record editions print again: emit the record's own destination [closed]"]
    n2["bob-cli-up.2: Nested print: depth-aware openers, records, Contents, bookmarks, kickers, and subtree `-S` [closed]"]
    n3["bob-cli-up.3: Described print: styled ledes, Contents abstracts and rule, and the Key [closed]"]
    n4["bob-cli-up.4: Track editions: `bob ref create &lt;track&gt;` prints the chapter from source records [closed]"]
    n5["bob-cli-up.5: Acceptance: real renders on a scratch vault, visual review, and hand-off [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-up.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.1/README.md) | [bob-cli-up.1](bob-cli-up.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-up.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.2/README.md) | [bob-cli-up.2](bob-cli-up.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-up.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.3/README.md) | [bob-cli-up.3](bob-cli-up.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-up.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-up.4.md) | [bob-cli-up.4](bob-cli-up.4.md) | 2 |
| [bbugyi200.apollo.bob-cli-up.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.5/README.md) | [bob-cli-up.5](bob-cli-up.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-up.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-up.land.md) | [bob-cli-up](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`bb73311`](https://github.com/bobs-org/bob-cli/commit/bb73311435744b653628355b48f88dbc71aebf6a) | fix(ref): emit record edition destination anchors | [bob-cli-up.1](bob-cli-up.1.md) | 2026-12-05 18:46:54 EST |
| bob-cli | [`79ab753`](https://github.com/bobs-org/bob-cli/commit/79ab75399086c2c0ca7394017b17942d5eca4ac7) | feat(ref): print nested album editions with depth-aware outlines | [bob-cli-up.2](bob-cli-up.2.md) | 2026-12-05 20:43:27 EST |
| bob-cli | [`911d146`](https://github.com/bobs-org/bob-cli/commit/911d146bd87523fd0eced8e0a1b4ca2fb35afa95) | feat(highlights): described print editions for album and record notes | [bob-cli-up.3](bob-cli-up.3.md) | 2026-12-05 23:13:38 EST |
| bob-cli | [`3d3a418`](https://github.com/bobs-org/bob-cli/commit/3d3a4183c95899b68f62e42826b60e37420e4e53) | feat(refs)!: add source-based track editions | [bob-cli-up.4](bob-cli-up.4.md) | 2026-12-06 00:33:20 EST |
| bob-cli | [`11b31ee`](https://github.com/bobs-org/bob-cli/commit/11b31ee1c815187837e9ddca7220998a9e9e699c) | test(refs): align track dry-run place count | [bob-cli-up.4](bob-cli-up.4.md) | 2026-12-06 01:39:42 EST |
| bob-cli | [`53da7f2`](https://github.com/bobs-org/bob-cli/commit/53da7f259d89811d293c28615fb06af979ff9cd4) | fix(ref): land printed-outline gaps for -M, Key, and track order | [bob-cli-up](README.md) | 2026-12-06 06:03:02 EST |
| bob-cli--plans | [`bob-cli--plans@6932500`](https://github.com/bobs-org/bob-cli--plans/commit/69325003d02fbd62451b24d5e8181e7e21bec0bb) | docs(plans): mark printed outlines epic and landing tale done | [bob-cli-up](README.md) | 2026-12-06 06:03:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-up.3][1] | epic status and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.3/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-ts — Album editions: \`bob ref create\` compiles every record into one beautiful reading PDF

[Bead Pages](../README.md) / bob-cli-ts

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ji](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ji.md) · **Assignee:** `bob-cli-ts.land`
**Created:** 2026-12-03 10:56:53 EST · **Closed:** 2026-12-03 20:30:33 EST
**Plan:** [202612/album\_reading\_editions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_reading_editions.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/album_reading_editions.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-u0][2] | Active epic owning the adjacent serializer-contract, pandoc_maps, and album index_by golden failures in the same note_snapshot module |
| related | [bead:bob-cli-u5][3] | Album editions epic extended this gate to render albums; its acceptance needs the gate to pass |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_reading_editions.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u0/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u5/README.md

<!-- sase:links:end -->

## Description

`bob ref create <album>` files one dated reference edition whose PDF prints every record of the album (masthead, contents, grouped record cards with all fields and authored bodies) in the album's own index order. The create fails closed instead of shipping a short or clipped PDF. Along the way, every note snapshot stops silently clipping tall callouts and embeds.

## Notes

[2026-12-03T18:43:02Z · bob-cli-tt.land] DISCOVERED ISSUE: bob-cli-tt.2 PROPOSED FOLLOW-UP note #1 reports serializer_matches_the_hand_authored_complete_contract failing on clean HEAD. Land audit at 617149f8 traces the two mismatching metadata fields to bob-cli-ts.1 commit f8f88e6e: contract_view now uses Snapshot-Contract and Snapshot-Contract · Dec 3, 2026, while the golden writes those unescaped. serialize.rs render_inlines/escape_text escapes every ASCII punctuation character, so the expected display-title needs Snapshot\-Contract and footer also needs escaped hyphen and comma. The callout shape hunk in 617149f8 is separate and correct. This is remaining album-epic work, not a new task or bob-cli-tt blocker; please refresh only the stale metadata expectations and verify the contract test.

[2026-12-03T22:21:40Z · bob-cli-tv.land] DISCOVERED ISSUE: (bob-cli-tv land) Two more note_snapshot lib failures trace to this epic. (1) album::tests::index_by_subgroups_appear_above_twelve_members panics at note_snapshot/album.rs:1934 'missing subgroup value prints as No <field>'; first red on master CI run 47185043397 @3eb3e17e4 (bob-cli-ts.4), green before; still red at 6d5b2c49d (run 47211404207) and locally. (2) profile::tests::pandoc_maps_every_contract_construct_to_tex (pandoc-gated, so local-only) fails with the same root cause as note #1: actual bob-display-title 'Snapshot\-Contract' and footer 'Snapshot\-Contract · Dec 3\, 2026' vs unescaped expectations from f8f88e6e (bob-cli-ts.1). Refresh both expectations with the serializer contract golden.

[2026-12-03T22:40:42Z · bob-cli-tu.land] DISCOVERED ISSUE: Landing triage forwards bob-cli-tu.1 PROPOSED FOLLOW-UP #2 (serializer_matches_the_hand_authored_complete_contract and pandoc_maps_every_contract_construct_to_tex). Independent source/history review at 6d5b2c49 confirms the f8f88e6e title/footer punctuation change and stale serializer/Pandoc expectations already described in notes #1-2. These failures belong to album editions, not stamped record notes; no new task. bob-cli-u0 is adjacent but has different callout goldens and is not the duplicate for this proposal.

[2026-12-03T22:56:30Z · bob-cli-tu.land] Fresh runtime corroboration from bob-cli-tu land: on unchanged 5249f187, just check ToolRun 17462ffa785d5e8538e358345d2eae29 passed formatting and Clippy but reproduced the three failures already owned here: album::index_by_subgroups_appear_above_twelve_members, profile::pandoc_maps_every_contract_construct_to_tex, tests::serializer_matches_the_hand_authored_complete_contract. Full run totals 14454 pass / 6 fail / 6 ignored; the other three failures are the two bob-cli-u0 goldens plus a callout flake filed separately as bob-cli-u1. Stamp tests and current-vault checks pass.

[2026-12-04T00:06:01Z · bob-cli-ts.land] LAND TRIAGE (bob-cli-ts land, 2026-12-03 ~19:05 EST, HEAD bdfd8566f). Verification: all six phases closed but bob-cli-ts.6 acceptance FAILED, so the epic is not complete; remaining epic work goes to a lander-authored tale that ends with this epic's closeout.

Fixed in this landing commit (epic-caused, notes #1-#4): tests/fixtures/note_snapshot/contract.projected.md now expects the serializer's escaped `Snapshot\-Contract` / `Snapshot\-Contract · Dec 3\, 2026` (fixes serializer_matches_the_hand_authored_complete_contract and pandoc_maps_every_contract_construct_to_tex); album.rs index_by test now expects `No Visited` (ts.4 deliberately switched to the field label per plan). just check at bdfd8566f+fix: fmt and clippy clean; only the two bob-cli-u0 goldens fail.

PROPOSED FOLLOW-UP outcomes:
- ts.1#1, ts.2#1, ts.3#1, ts.4#1, ts.5#1 clippy collapsible_if: declined as new work; tracked by bob-cli-tf and already fixed on master by 48400385c (clippy passes now; noted on bob-cli-tf).
- ts.5#2 five lib goldens: 3 epic-caused fixed here; syntax_coverage_golden and projects_catalog_snapshot... are owned by task bob-cli-u0 (no new task).
- ts.5#3 install_ui live PTY frame test: duplicate of bob-cli-rf (+1 recorded).
- ts.4#3 U+FE0F uncovered-glyph warning noise: not epic-caused (create.rs prints an intentionally-uncovered selector) -> new task bob-cli-u2.
- ts.4#4 and ts.6 "compact rows paginate too sparsely": epic work -> tale.
- ts.6 scratch-render identity collision, record source arrows become self-links, raw wikilinks in field values (eat 68), heading/subgroup orphans, legacy album chrome (Records heading, Schema line, teaching/.base sentences): epic work -> tale. Land audit also found the masthead kicker printing `ALBUM · SASE\_BLOG` (parent stem) instead of `ALBUM · SASE BLOG` -> tale.
- ts.6 bob.md missing U+21C4: not epic-caused -> new task bob-cli-u3.
- ts.6 body.md overfull 554pt: root-caused to tab-indented paragraph keeping its tab (pandoc indented code), not epic-caused -> new task bob-cli-u4.
- ts.6 bob.md raw block-ID residue: gate false positive on authored `@foo\^bar` -> new task bob-cli-u5.
- ts.6 concurrent live-vault writers: declined as a task (operational, no code defect; the 18:24 EST sase_blog_zettel_261203 overwrite already produced a pre-fix album edition). The tale reruns acceptance with an album-only gate pass and coordinates via re-reading ref state before regenerating.
- Plan "Out of scope" pre-existing glitches: `-S` help says exit 2 but code exits 1 -> new task bob-cli-u6; vault-note -f overwrite stores pre-asset projected Markdown -> new task bob-cli-u7. Other out-of-scope ideas (print: key, records.json, ref show summary/source_note JSON, cross-day 0-highlight overwrite, inlining albums into project snapshots) declined: speculative features with no demand surfaced during acceptance.
Integration: bob-cli-tz.2 (bdfd8566f) already moved the record-field projection/chrome pass into albums::projection and note_snapshot/album.rs consumes it; no duplicate or conflict to undo. The tale's field-link fix lands in that shared module, so coordinate with active epic bob-cli-tz.

[2026-12-04T01:30:33Z · bob-cli-ts.land] Album editions finish: fixed acceptance defects, live gate passes, eat regrouped, zettel regenerated. Fixes: (1) source arrow kept out of same-album rewrite, appended after (unit: no meta links to own anchor; PDF: >=1 Obsidian URI per record, titles earn no return pill); (2) MetaText projected via edition-body pipeline with record identity (labels, URIs with fragments, same-album->internal, no raw [[ or ^ outside code; synthetic district covers aliased block-fragment + same-album); (3) legacy intro chrome removed conservatively (empty Records heading, Schema line for noun, teaching/.base sentences; keeps Categories and Related; near-miss stays; counted in walk lines, surfaced in omitted when non-zero; docs sentence added); (4) kicker uses parent display title (frontmatter/H1/humanized; sase_blog with no title -> SASE BLOG); (5) group opener needspace 12 + nopagebreak, subgroup needspace 4 + nopagebreak, row path adds no break (profile orphan test with many rows, per-page pdftotext asserts no trailing kicker/heading/subgroup); (6) rows reserve 2 lines (not 7), hairline 4->2pt, meta leading 11.5->10.5 and end 1->0pt (TV 4->2p, podcasts 4->3p, eat 21->15p, movies 3->2p, subs 10->8p); (7) gate scratch_render=gate (BOB_NOW next-day retry, logged and counted, never -f) plus --albums-only (root albums only, skips area/project and dry runs, keeps vault-status/Type3; gate_test covers both). Verification: cargo fmt clean, clippy clean, docs-check 450 passed, check-scripts gate-test ok (only known install_ui bob-cli-rf failure), album lib 24 passed, profile synthetic + orphan passed, u0 goldens fail as allowed (syntax_coverage, projects_catalog). Album gate --albums-only exit 0: 7 albums (adventures 10p, eat 15p, movies 2p, podcasts 3p, zettel 16p, subs 8p, tv 2p), 0 render/dry failures, 0 missing-glyph/overfull/Type3/raw-residue/false warnings, 1 render date fallback (same-day zettel), vault clean. Inspected all 53+ pages via pdftotext (kicker SASE BLOG, dek, no chrome, contents complete, claims/Notes print, arrows Obsidian, no self-pills/orphans, dense). eat_order=category applied via props update + albums sync (check clean, index groups by category, scratch eat groups by category). Zettel stem sase_blog_zettel_261203 via -f overwrite on 2026-12-03 with 0 annotations (dry-run -d -f overwrite previewed, real overwrite committed d097acd, show reports ready, 16p installed PDF spot-checked). ^ref-sase-blog-zettel-261203 now stale and his to cancel; old reading task kept per plan. Mac checklist pending with Bryan: open edition in Highlights and select wrapped claim; annotate across page break; follow Contents, same-album jump + return pill, and arrow into Obsidian; let scan sync back. Land triage: epic note #5. No memory edited, no Cargo.toml/CHANGELOG, no !.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-ts.1](bob-cli-ts.1.md) | Snapshot engine: breakable boxes, escapes, clip tripwire, clean footer | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-ts.2](bob-cli-ts.2.md) | Album edition model: membership, grouping, typed fields, chrome removal | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-ts.3](bob-cli-ts.3.md) | Print profile: album edition typography in note.lua and note.tex | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-ts.4](bob-cli-ts.4.md) | Album edition projection: classify, build the view, serialize the contract | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-ts.5](bob-cli-ts.5.md) | Create integration: coverage check, dry run, -S groups, summary, docs, gate | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-ts.6](bob-cli-ts.6.md) | Acceptance: render every live album and regenerate the SASE Blog Zettel edition | ✓ closed | small | 2026-12-03 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ts: Album editions: `bob ref create` compiles every record into one beautiful reading PDF [closed]"]
    n1["bob-cli-ts.1: Snapshot engine: breakable boxes, escapes, clip tripwire, clean footer [closed]"]
    n2["bob-cli-ts.2: Album edition model: membership, grouping, typed fields, chrome removal [closed]"]
    n3["bob-cli-ts.3: Print profile: album edition typography in note.lua and note.tex [closed]"]
    n4["bob-cli-ts.4: Album edition projection: classify, build the view, serialize the contract [closed]"]
    n5["bob-cli-ts.5: Create integration: coverage check, dry run, -S groups, summary, docs, gate [closed]"]
    n6["bob-cli-ts.6: Acceptance: render every live album and regenerate the SASE Blog Zettel edition [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ts.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.1.md) | [bob-cli-ts.1](bob-cli-ts.1.md) | 1 |
| [bbugyi200.athena.bob-cli-ts.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.2/README.md) | [bob-cli-ts.2](bob-cli-ts.2.md) | 1 |
| [bbugyi200.athena.bob-cli-ts.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.3/README.md) | [bob-cli-ts.3](bob-cli-ts.3.md) | 1 |
| [bbugyi200.athena.bob-cli-ts.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.4/README.md) | [bob-cli-ts.4](bob-cli-ts.4.md) | 1 |
| [bbugyi200.athena.bob-cli-ts.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.5/README.md) | [bob-cli-ts.5](bob-cli-ts.5.md) | 1 |
| [bbugyi200.athena.bob-cli-ts.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.6.md) | [bob-cli-ts.6](bob-cli-ts.6.md) | 0 |
| [bbugyi200.athena.bob-cli-ts.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md) | [bob-cli-ts](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d467a4c`](https://github.com/bobs-org/bob-cli/commit/d467a4c4777f86a8e526f8aaa5db96ef40bef305) | feat(albums): add engine-neutral album edition model | [bob-cli-ts.2](bob-cli-ts.2.md) | 2026-12-03 11:37:58 EST |
| bob-cli | [`f8f88e6`](https://github.com/bobs-org/bob-cli/commit/f8f88e6e1c135fcabb64bf65cede20e1246b5a66) | fix(note-snapshot): harden print rendering | [bob-cli-ts.1](bob-cli-ts.1.md) | 2026-12-03 11:54:42 EST |
| bob-cli | [`8ac1c66`](https://github.com/bobs-org/bob-cli/commit/8ac1c66323f3d4c93f0ff57a5d102b027a7392c6) | feat(note-snapshot): album edition typography in print profile | [bob-cli-ts.3](bob-cli-ts.3.md) | 2026-12-03 12:51:27 EST |
| bob-cli | [`3eb3e17`](https://github.com/bobs-org/bob-cli/commit/3eb3e17e455799cd2a684317bf84d7887b80494c) | feat(note-snapshot): project album and record editions | [bob-cli-ts.4](bob-cli-ts.4.md) | 2026-12-03 14:26:34 EST |
| bob-cli | [`4a36fbf`](https://github.com/bobs-org/bob-cli/commit/4a36fbfe9fa3e042268f0377d7046128a91d50a5) | feat(highlights): wire album create integration through create and overwrite | [bob-cli-ts.5](bob-cli-ts.5.md) | 2026-12-03 15:32:29 EST |
| bob-cli | [`b21a899`](https://github.com/bobs-org/bob-cli/commit/b21a899505063cfcca39f1a6feb616b4802ccb95) | test(note-snapshot): refresh stale album-edition expectations | [bob-cli-ts](README.md) | 2026-12-03 19:09:04 EST |
| bob-cli | [`5c3d17e`](https://github.com/bobs-org/bob-cli/commit/5c3d17ebf85ceff34f660fa4b2d3050103ea5ad0) | feat(albums): finish album editions acceptance defects and land bob-cli-ts | [bob-cli-ts](README.md) | 2026-12-03 20:32:13 EST |
| bob-cli--plans | [`bob-cli--plans@7f6937e`](https://github.com/bobs-org/bob-cli--plans/commit/7f6937ed8ee6e2f494cfc0ba646875e7436645f4) | docs(plans): mark album reading editions done | [bob-cli-ts](README.md) | 2026-12-03 20:32:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.3][1] | need epic scope and plan | 1 |
| read-by | [agent:bob-cli-ts.5][2] | parent epic context | 1 |
| read-by | [agent:bob-cli-ts.land][3] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:bob-cli-tu.land][4] | Need causal ownership and latest resolution of proposed Pandoc snapshot failures | 1 |
| read-by | [agent:bob-cli-tv.land][5] | Check whether the album editions epic is causally linked to note_snapshot golden test failures | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.land/README.md

<!-- sase:referenced-by:end -->

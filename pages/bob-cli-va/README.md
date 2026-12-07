# Bead: bob-cli-va — Numbered sections on generated track and subtrack pages

[Bead Pages](../README.md) / bob-cli-va

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.86.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.86.plan.md) · **Assignee:** `bob-cli-va.land`
**Created:** 2026-12-06 16:18:37 EST · **Closed:** 2026-12-07 00:40:14 EST
**Plan:** [202612/track\_section\_numbering.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_section_numbering.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/track_section_numbering.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_section_numbering.md

<!-- sase:links:end -->

## Description

Track pages of an opted-in Choices field carry prose-style section numbers (1., 3.4) on their generated outline headings, written by bob albums sync and styled like prose's muted hanging numbers, while every other page stays byte-identical.

## Notes

[2026-12-07T03:40:38Z · bob-cli-va.land] LAND TRIAGE (bob-cli-va.land, 2026-12-07). Follow-up outcomes:
- va.1 #1 + va.2 #1, pandoc 3.1.3 commonmark_x+alerts (25 lib + 6 CLI): corroborated duplicate bob-cli-ul with a +1. Apollo's just check is green only because ~/.local/bin/pandoc 3.1.11.1 shadows /usr/bin/pandoc.
- va.1 #1, code_catalog_preserves_source_and_maps_rendered_pages block-4 page: already tracked as bob-cli-vc. va.5 commit 9645fe88 relaxed the assertion to the catalog [page, page_end] range, and the test now passes on apollo. Left a note on bob-cli-vc for triage to confirm and close.
- va.3 #1, va.4 #1 item 4, and va.4 #4, editor-update CPU budgets: corroborated duplicate bob-cli-um with a +1.
- va.3 #1, nav-groups tree-index 8,000-file 30 ms CPU budget: no task tracked it. It passed 3/3 on unchanged master ee433e98 at load 8.6 and failed under heavy load, so I filed new task bob-cli-vi (flake, small, ready), related to bob-cli-um.
- va.4 #1 item 1, choice-pickers 'Parent' vs 'Parent…  p': declined. It was caused by active epic bob-cli-v5, already recorded there (note #1), and is owned by its landing tale plan:202612/subtrack_schema_card_landing.md.
- va.4 #1 item 2, property-editor write-safety dead Done button: corroborated duplicate bob-cli-vh with a +1 (bisected to 5b22721e).
- va.4 #1 item 3, prose-field-roles 241yh text-control role lint: declined. The bob-cli-v5 lander classified it as v5-caused (v5.7 #3), and its landing tale owns it.
- va.4 #1 item 5, docs:check bob-ledger-tools.md 6002/6000 words: declined. The bob-cli-v5 landing tale owns the budget, which is mostly v5 growth.
- va.4 #2, look screenshot e2e unrunnable on apollo: not a task; it is epic work. The va lander ran it on athena (Obsidian snap + xvfb, bob built from master 9645fe88). Wide Reading, the hanging gutter, the Live Preview style, and the Records cabinet number column pass. The narrow-pane step fails because the left sidebar fills the 360 px window (pane 64 px), so narrow, zoom, print, unload, and the dark theme never ran. The remaining-work tale fixes this.
- Integration: the bob-cli-v5 landing tale (step 3) already owns the gap where track_page_signature in src/native/albums/update/ops.rs omits the numbered flag, so a field.set {numbered} dry run under-reports tracks.rewrites. Not duplicated here.
Epic-caused work found by the lander, sent to a landing tale:
(a) bob-plugins trackCardDenumber does not undo bob's escape for multi-part token titles ('3. 1\.5 million users' gives '1\.5 million users').
(b) The look e2e narrow step needs collapsed sidebars.
(c) The look fixtures hand-number pages, so the Track Card shows EDITED BY HAND/Restore; use real numbered: true sync instead.
(d) The acceptance numbered Edit Guard check expects 'Open A One', but the first numbered record is 'A bracket title'. The plugin label was correctly de-numbered; the test expectation is stale.
(e) The look phase e36818b2 was never deployed (vault bob-ledger-tools is at drift, stamped 5b22721e).

[2026-12-07T05:40:14Z · bob-cli-va.land--1] Verification: bob-cli e49923cd/230c837f/9645fe88 + glossary 62d4efb5/fba71ef9 verified, just check green on 9645fe88; plugins 9dfe01d1/e36818b2 plus this tale's de-number fix (exact inverse of bob's one-backslash escape, incl. multi-part tokens), real-Obsidian look 32/32 light + 32/32 dark on real numbered sync with sidebars collapsed (narrow/inline, zoom 1.2.1 unclipped, print inline via DOM, unload clean; print pixels blank under print emulation, both themes), acceptance numbered checks pass (guard Open A One, open eat/a-one#A One); vault runs the validated bundle (bob-ledger-tools main.js fc400151, synced vs tale checkout; canonical repo still at ee433e98 until this lands). Reports: file:explicit:2565b45f371811eddf0d88cb (look-light), file:explicit:38bf8bbb893fdadfb6b98968 (look-dark), file:explicit:10d3d2b2f0332acb9139e90f (acc); verdicts file:explicit:bdc8c0ff52cf1c0966994da2; 29 screenshots retained. bob plugins sync deployed (byte-identical). Only reds: pre-existing uw scroll (targets=[]), v5 choice-pickers/prose-field-roles/docs-budget, um editor-update CPU, plus vh/vi budgets — all owned elsewhere. Follow-up triage recorded in the epic's land-triage note.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-va.1](bob-cli-va.1.md) | Parse, validate, fingerprint, report, and update the numbered field key | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-va.2](bob-cli-va.2.md) | Render page-local prose-grammar numbers on numbered-field track pages | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-va.3](bob-cli-va.3.md) | Teach the Track Card model to classify and de-number numbered headings | ✓ closed | medium | 2026-12-06 | 1 | 3 |
| [bob-cli-va.4](bob-cli-va.4.md) | Give track section numbers prose's muted hanging look | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-va.5](bob-cli-va.5.md) | Number structured track PDF editions with the same tokens | ✓ closed | large | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-va: Numbered sections on generated track and subtrack pages [closed]"]
    n1["bob-cli-va.1: Parse, validate, fingerprint, report, and update the numbered field key [closed]"]
    n2["bob-cli-va.2: Render page-local prose-grammar numbers on numbered-field track pages [closed]"]
    n3["bob-cli-va.3: Teach the Track Card model to classify and de-number numbered headings [closed]"]
    n4["bob-cli-va.4: Give track section numbers prose's muted hanging look [closed]"]
    n5["bob-cli-va.5: Number structured track PDF editions with the same tokens [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n5
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-va.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-va.1/README.md) | [bob-cli-va.1](bob-cli-va.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-va.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-va.2/README.md) | [bob-cli-va.2](bob-cli-va.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-va.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-va.3.md) | [bob-cli-va.3](bob-cli-va.3.md) | 3 |
| [bbugyi200.apollo.bob-cli-va.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-va.4.md) | [bob-cli-va.4](bob-cli-va.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-va.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-va.5.md) | [bob-cli-va.5](bob-cli-va.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-va.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-va.land.md) | [bob-cli-va](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`62d4efb`](https://github.com/bobs-org/bob-cli/commit/62d4efb59b39b8dacafbe029a89500d1eaba2e50) | docs(memory): define numbered album heading semantics | [bob-cli-va.3](bob-cli-va.3.md) | 2026-12-06 16:58:24 EST |
| bob-plugins | [`bob-plugins@9dfe01d`](https://github.com/bobs-org/bob-plugins/commit/9dfe01d1e11725987392bd503905fd6231980ff8) | feat(track-card): support gated numbered headings | [bob-cli-va.3](bob-cli-va.3.md) | 2026-12-06 16:59:10 EST |
| bob-cli | [`fba71ef`](https://github.com/bobs-org/bob-cli/commit/fba71ef9bf6e4844e54b7b081a022dd779d7e062) | docs(reference): regenerate numbered track glossary | [bob-cli-va.3](bob-cli-va.3.md) | 2026-12-06 17:18:00 EST |
| bob-cli | [`e49923c`](https://github.com/bobs-org/bob-cli/commit/e49923cd35b9201a7fcceb6ee4e1c3c969a942c9) | feat(albums): accept a numbered choices-field key | [bob-cli-va.1](bob-cli-va.1.md) | 2026-12-06 17:34:42 EST |
| bob-cli | [`230c837`](https://github.com/bobs-org/bob-cli/commit/230c837f1ae65fcd0ff661672ed9117f144e227c) | feat(albums): number sections on opted-in track pages | [bob-cli-va.2](bob-cli-va.2.md) | 2026-12-06 18:27:45 EST |
| bob-cli | [`9645fe8`](https://github.com/bobs-org/bob-cli/commit/9645fe880e695861a5aac265b227ce8a03b91b74) | feat(albums): number track PDF editions | [bob-cli-va.5](bob-cli-va.5.md) | 2026-12-06 20:53:27 EST |
| bob-plugins | [`bob-plugins@e36818b`](https://github.com/bobs-org/bob-plugins/commit/e36818b27774c452000f5764032ce25f3a2c9f89) | feat(track-card): style numbered track headings | [bob-cli-va.4](bob-cli-va.4.md) | 2026-12-06 21:36:39 EST |
| bob-plugins | [`bob-plugins@72a7027`](https://github.com/bobs-org/bob-plugins/commit/72a70271d484e1e6dde3818b33721b30c1c4f57e) | feat(track-card): exact escape recovery plus real-Obsidian look/acceptance proof | [bob-cli-va](README.md) | 2026-12-07 00:42:48 EST |
| bob-cli--plans | [`bob-cli--plans@b62f130`](https://github.com/bobs-org/bob-cli--plans/commit/b62f1305b30296c1d4ff74cd89e686c64a05f4f1) | chore(plans): mark track numbering tale and epic plans done | [bob-cli-va](README.md) | 2026-12-07 00:43:26 EST |

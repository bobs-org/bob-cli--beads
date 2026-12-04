# Bead: bob-cli-ts.6 — Acceptance: render every live album and regenerate the SASE Blog Zettel edition

[Bead Pages](../README.md) / [bob-cli-ts](README.md) / bob-cli-ts.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ji](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ji.md) · **Assignee:** `bob-cli-ts.6` · **Size:** small
**Created:** 2026-12-03 10:56:54 EST · **Closed:** 2026-12-03 18:34:10 EST
**Plan:** [202612/album\_reading\_editions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_reading_editions.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:19978c059c2eab41098448cf | attached via sase artifact create --bead |
| related | file:explicit:b05d15cc3220927de2274567 | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

zettel_edition: make sure this host runs the shipped bob. Gate and eyeball every live album in scratch, apply eat_order, then regenerate the sase_blog_zettel edition through the normal lifecycle and report the Mac checklist.

## Notes

[2026-12-03T23:33:37Z · bob-cli-ts.6--1] Acceptance failed on clean 4a36fbfe. Detailed evidence is attached to this bead; the raw bundle is file:explicit:19978c059c2eab41098448cf. All 53 pages of the six rendered albums were visually inspected. No source or memory edits, eat category mutation, or Zettel overwrite were performed by this phase. The plan requires stopping before regeneration on defects.

PROPOSED FOLLOW-UP: Scratch album rendering collides with an existing capture — gate render-0129.log refuses sase_blog_zettel as already captured despite an outside-library --output; -N conflicts with -o and -f -o refuses with drop -o. Fix the scratch-render identity/gate handling so an existing library edition never prevents scratch QA. Zettel visual/claim/Notes acceptance remains unverified.

PROPOSED FOLLOW-UP: Record source arrows jump within the PDF instead of opening Obsidian — all six rendered albums have zero Obsidian URI actions to their own record folders; movies.pdf p3 objects 66/71 are GoTo subsection*.15/17. album_projection.rs rewrites all record.meta after constructing the source URI, converting the source arrow into a self-link and adding self-return pills. Preserve source arrows while rewriting authored same-album links.

PROPOSED FOLLOW-UP: Album metadata prints raw wikilinks and block IDs — eat has 68 raw [[...]] field values/residues, e.g. Location [[nj_towns#^z-241117-0b|cranford]] on p3. Project linked schema values into readable labels and links. Whole-corpus gate separately reports one raw block-ID residue in bob.md to triage.

PROPOSED FOLLOW-UP: Album headings orphan across page boundaries — Movies Watched at end of p2 has its first card on p3; Subscriptions Cancelled at end of p8 has its first card on p9. Subgroup labels orphan too: Adventures GARWOOD p2 and WESTFIELD p4; Eat ELIZABETH p10, MT LAUREL p13, PRINCETON p14, SUMMIT p15. Keep headings with first content.

PROPOSED FOLLOW-UP: Album compact rows paginate too sparsely — TV is 4 pages with only WandaLa on p4; Podcasts p4 holds only The Stack Overflow Podcast; Eat is 21 pages before category regrouping. Reassess row spacing after source-arrow self-return pills are fixed; plan page estimates are approximate, not hard limits.

PROPOSED FOLLOW-UP: Live legacy album chrome survives projection — all six PDFs retain the empty Records heading, and several retain capture/schema instructions plus .base links (Movies/Eat p1). Current exact-string intro stripping matches Track wording only; handle legacy generated chrome conservatively without deleting plausible authored prose.

PROPOSED FOLLOW-UP: Whole-corpus missing glyph on clean acceptance base — bob.md render reports missing U+21C4 in SourceSerif4SmText. This unrelated note failure still blocks the mandatory corpus gate; acceptance changed no source.

PROPOSED FOLLOW-UP: Whole-corpus overfull box on clean acceptance base — body.md reports an hbox 554.25334 pt too wide at generated TeX line 462. This unrelated note failure still blocks the mandatory corpus gate; acceptance changed no source.

PROPOSED FOLLOW-UP: Stabilize the live-vault acceptance run against concurrent overwrites — 106 dry runs saw pending beyond_the_agent_harness overwrite, 35 saw pending sase_blog_zettel_261203 overwrite, and vault-status changed. Read-only ref show later reports the Zettel captured at 18:24 EST, ready/queued with zero annotations. Writer attribution is unknown; this phase invoked no overwrite. Use a stable snapshot or coordinate writers, then rerun acceptance, apply eat category grouping through Bob, and regenerate through the approved lifecycle. Do not auto-recover or roll back someone else's operation. No new stem or Mac acceptance is claimed.

[2026-12-03T23:34:10Z · bob-cli-ts.6--1] Acceptance attempt completed with FAILED result on clean 4a36fbfe; no implementation changes. Installed bob recognized the album (47 Zettels at probe time). Corpus gate exited 1; six album PDFs passed coverage for 214 records and all 53 pages were rasterized/visually reviewed. Nine PROPOSED FOLLOW-UP entries record capture collision, broken source links, raw wiki metadata, pagination/chrome defects, clean-base corpus failures, and concurrent-writer contamination. Per the approved stop condition, no eat category mutation or Zettel regeneration was performed; no new stem or Mac acceptance is claimed. Durable report file:explicit:b05d15cc3220927de2274567; raw evidence file:explicit:19978c059c2eab41098448cf. Epic symbols checked: none. Only this phase is closed; the land agent must triage and complete successful acceptance after fixes.

## Dependencies

- **Depends on:** [bob-cli-ts.5](bob-cli-ts.5.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ts.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.6.md) | [bob-cli-ts.6](bob-cli-ts.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.land.md

<!-- sase:referenced-by:end -->

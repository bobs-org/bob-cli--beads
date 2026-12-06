# Bead: bob-cli-up.2 — Nested print: depth-aware openers, records, Contents, bookmarks, kickers, and subtree \`-S\`

[Bead Pages](../README.md) / [bob-cli-up](README.md) / bob-cli-up.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.hu](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.hu.md) · **Assignee:** `bob-cli-up.2` · **Size:** medium
**Created:** 2026-12-05 18:29:40 EST · **Closed:** 2026-12-05 20:08:44 EST
**Plan:** [202612/printed\_outlines.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/printed_outlines.md)

## Description

nested_print: make album editions print the outline correctly at every depth. Classify headings by class, never by level; give each group depth its own opener; keep records identical at every depth (hairlines and row/full switching included); indent Contents by depth; raise the bookmark depth; rewrite kickers as sibling position plus inclusive count; make `-S` keep whole subtrees with ancestor context. Add breadcrumbs to nested-choice chips, empty-group lines, and the record edition kicker.

## Notes

[2026-12-06T01:08:26Z · bob-cli-up.2] PROPOSED FOLLOW-UP: just docs-check fails on clean HEAD bb733114 with generated drift in docs/reference/glossary.md and docs/develop/decisions.md — nested_print did not touch those files; highlights-create.md is current.

[2026-12-06T01:08:44Z · bob-cli-up.2] nested_print verified: album editions classify headings by class; group openers are depth-aware; records keep hairlines and row/full at every depth; Contents indent by depth; bookmarksdepth=5; kickers are printed-sibling position plus inclusive subtree count; -S keeps whole subtrees with ancestor context; chips, empty groups, and record kickers carry breadcrumbs. Scratch sase_blog_zettel PDF is 23 pages; -S what is 16 pages with masthead Showing 48 of 69 zettels. mutool outline nests chapter › section › record. Live bob ref create sase_blog_zettel -d and -S what -d succeed (14 of 14 Sections; showing 48 of 69 zettels). just check is green with pandoc 3.1.11.1. No --epic-symbol leftovers. Did not edit decisions:editions-print-from-sources.

## Dependencies

- **Depends on:** [bob-cli-up.1](bob-cli-up.1.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-up.3](bob-cli-up.3.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-up.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.2/README.md) | [bob-cli-up.2](bob-cli-up.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`79ab753`](https://github.com/bobs-org/bob-cli/commit/79ab75399086c2c0ca7394017b17942d5eca4ac7) | feat(ref): print nested album editions with depth-aware outlines | [bob-cli-up.2](bob-cli-up.2.md) | 2026-12-05 20:43:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-up.2][1] | Need notes field for earlier remainder | 7 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.2/README.md

<!-- sase:referenced-by:end -->

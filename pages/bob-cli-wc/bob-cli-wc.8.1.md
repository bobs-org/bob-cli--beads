# Bead: bob-cli-wc.8.1 — Record Link index correctness (bob-plugins)

[Bead Pages](../README.md) / [bob-cli-wc.8](bob-cli-wc.8.md) / bob-cli-wc.8.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.land.md) · **Assignee:** `bob-cli-wc.8.1` · **Size:** medium
**Created:** 2026-12-09 19:32:12 EST · **Closed:** 2026-12-09 23:11:37 EST
**Plan:** [202612/record\_links\_landing\_fixes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_landing_fixes.md)

## Description

links-index-fixes: fix the bob-ledger-tools Record Link index so #hide subtrees use Obsidian list parent line numbers with a cycle guard, frontmatter links count, metadata resolved events stay incremental and notify only changed records, snippets drop hidden text and italic stamps, and row dates come from mention stamps.

## Notes

[2026-12-10T00:48:30Z · bob-cli-wc.8.1] PROPOSED FOLLOW-UP: bob-plugins npm run docs:check search-smoke fails on mounted bob-cli origin/master because query URL %l @route is findable at many capture headings, not only /reference/capture-syntax/#url-listen — distinct from bob-cli-fo (token-coverage literals). Reproduced on this phase after inventory/lint/lychee passed; not caused by docs/record-card.md or docs/records.md.

[2026-12-10T00:48:44Z · bob-cli-wc.8.1] PROPOSED FOLLOW-UP: index newestDate is the newest mention stamp from first-level listItems.original when present; production ListItemCache has no original, so live dates stay null unless 8.2 fills them via exported recordLinkIndexMentionStamp on the cachedRead it already does for snippets.

[2026-12-10T01:00:39Z · bob-cli-wc.8.1--1] RECOVERY: just check failed on stale HEAD c255a752 books/maintenance.rs (E0425 parse_dependency_line, E0061 render_book_chapters_region arity). Origin 4a8c0cad already repaired those call sites; workspace fast-forwarded to origin/master. 8.1 plugin/docs work unchanged; cargo check -p bob-obsidian now compiles.

[2026-12-10T01:35:44Z · bob-cli-wc.8.1--2] RECOVERY: just check failed on 06c63b94 because sibling 8.3 left GRAMMAR_REVISION=48 with tests/docs still pinning 47, and origin later added books scan-stability plus a template URL-home that work.md could not satisfy. Fast-forwarded to 054ed7cc; pinned grammar 48 assertions/CLI reference; made the template oracle URL cases use an area home. Previously failing lib/CLI tests now pass locally.

[2026-12-10T02:42:45Z · bob-cli-wc.8.1--4] RECOVERY: just check failed on -p bob-obsidian --lib planning_each_template_matches_planning_its_expansion. Origin e425353f already preserved renamed book pointers and tried to home template listen rows, but put @work on each quoted body line (a list header). Fast-forwarded both repos onto origin; discarded our overlapping store/sync patch. Homed listen rows on the %t definition route like the bare-URL case. Template oracle, focused ledger-tools suites, npm test, just docs-check, and bob plugins sync passed. Live Obsidian pass unverified.

[2026-12-10T04:11:37Z · bob-cli-wc.8.1--6] Closed by explicit `sase stitch create -B close` after create_commit landed 3a43f48a ("fix(highlights): reuse annotated freeze and heal book catalogs"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-wc.8.1` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-wc.8.2](bob-cli-wc.8.2.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.8.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.1.md) | [bob-cli-wc.8.1](bob-cli-wc.8.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3a43f48`](https://github.com/bobs-org/bob-cli/commit/3a43f48ae5eeb8c5a4a26af71fa774470758fd06) | fix(highlights): reuse annotated freeze and heal book catalogs | [bob-cli-wc.8.1](bob-cli-wc.8.1.md) | 2026-12-09 23:10:58 EST |
| bob-plugins | [`bob-plugins@92431b3`](https://github.com/bobs-org/bob-plugins/commit/92431b3a1f9264c2ff2e96f97060b685dc2b600b) | fix(record-links): stamp dates, hide snippets, and pin index snapshots | [bob-cli-wc.8.1](bob-cli-wc.8.1.md) | 2026-12-09 23:13:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.2][1] | check dependency landed | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--2][2] | Reread descendant notes for full nested closeout review | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][2] | Re-read parent and sibling bead notes before deciding nested epic readiness | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->

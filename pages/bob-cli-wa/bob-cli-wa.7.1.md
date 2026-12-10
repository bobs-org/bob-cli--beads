# Bead: bob-cli-wa.7.1 — Book chapter cabinets, navigation, and queue progress

[Bead Pages](../README.md) / [bob-cli-wa.7](bob-cli-wa.7.md) / bob-cli-wa.7.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wa.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.md) · **Assignee:** `bob-cli-wa.7.1.land`
**Created:** 2026-12-09 23:58:49 EST · **Closed:** 2026-12-10 07:02:40 EST
**Plan:** [202612/book\_chapter\_surfaces.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_chapter_surfaces.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/book_chapter_surfaces.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:1e05eb93bfd40465e117a56f | attached via sase artifact create --bead |
| related | file:explicit:c5165fdb451b305c162058f8 | attached via sase artifact create --bead |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/book_chapter_surfaces.md

<!-- sase:links:end -->

## Description

Complete bob-cli-wa.7 with a truthful Chapters cabinet, chapter source opening, and one-row-per-book progress in Reading Board and Bob Refs.

## Notes

[2026-12-10T07:13:39Z · bob-cli-wa.7.1.land] LANDING AUDIT AND TRIAGE: Reviewed this epic (no prior notes), every note on all four closed child phases bob-cli-wa.7.1.1-.4, plan:202612/book_chapter_surfaces.md, parent phase bob-cli-wa.7 and its fixed DECISIONS, all seven governing decision records, Rust book JSON/current selection, plugin implementation and tests, and Mac models/caption/copy paths. Reviewed plugin commits 5c8cb6e6, 7823f4f7, 62c9da97, 72e83cbe, 8e1970cd and Mac 1dfe4995. Source preserves the read-only/catalog-writer boundary, explicit project finish, one queue row per book, optional JSON compatibility, existing marks and ordinary navigation. Remaining implementation defects mean this epic is NOT complete.

REPRODUCED on bob-plugins 8e1970cd using Node VM probes of actual source fragments: cabinetChaptersJoin enriches book_other#^ch-01 with book_one.md/ch-01 Done state and returns match=valid; cold/loading detail returns match=valid despite no rows. Project lookup returns the first of two owners. Chapter source resolution accepts stale detail with identity-changed error and wrong book.project and returns old.pdf page 42; a cold explicit command returns No book reference owns this project with zero requests. Two concurrent audio opens both execute and never set the launch guard. Additional source-confirmed gaps: cabinet hides before a closed deferred body is validated; stale snapshot fallback bypasses failed fresh proof; per-path detail subscription release has no runtime caller and onStackMounted subscribes every card path; known-length spine clamps percent weights to 2 and distorts 1:999 proportions. These are epic-caused and belong in the remaining-work tale, not standalone tasks.

INTEGRATION: Starting with first child commit 5c8cb6e6 (2026-12-10 05:25Z), later non-child plugin commit e50bf94f changes Record Links and the shared generated ledger bundle; it is present and must be retained. bob-cli drift includes 4aeec603 protected/surviving chapter catalogs and Markdown outline fallback, which must be exercised in consumer identity/unknown-length tests, and unrelated 9f3c0f2c record comma policy. No later Mac changes follow 1dfe4995. Mac exact landed SHA 1dfe49957f1fb8702d39cd5547b3ef814e0f1283 has successful push CI run 48481619082. Earlier gate run 48477455225 has successful Build/Test/Bundle and other required steps; fetched f465622728adda552badfd9798bcd5793740c639 and its full-tree diff to landed HEAD is empty. No Swift rerun or changes needed for this audit.

VERIFICATION: npm ci --ignore-scripts succeeded; npm run build:check and 182 focused tests across ref-library-report, cabinets-chapters, reading-board-data/models/block, task-tag-marks, navigation-hotkeys-ref-pdf-page and navigation-highlights-hints passed. Separate source probes above reproduce coverage gaps despite those passes. No Rust source edits; just check and just check-full were not run. No plugin source was changed/deployed by this audit. epic-symbols bob-cli-wa.7.1 and bob-cli-wa.7 both returned no entries.

FOLLOW-UP OUTCOMES (all proposals): bob-cli-wa.7.1.2 note #2, docs/cabinets.md missing Chapters, is accepted as already assigned parent-epic docs work; /sase_new_task used, searched bug then all-type tasks, swept last-week tasks and reviewed active epics. No same-remediation duplicate; no standalone task created because active parent bob-cli-wa and its docs phase bob-cli-wa.8 own this causally related omission. Recorded explicit DISCOVERED ISSUE and phase note there. bob-cli-wa.7.1.2 note #3, missing real-Obsidian screenshots, is declined as a separate follow-up because it is mandatory acceptance in this child plan; the repair tale must finish and inspect the synthetic visual matrix. No other child PROPOSED FOLLOW-UP entries exist.

NEXT: Validated medium tale sase_plan_book_chapter_surface_closeout.md covers only ownership/lifecycle, source-opening guards, truthful geometry, required real-Obsidian acceptance and final verification/deployment. Its final step closes bob-cli-wa.7.1 normally, rechecks symbols/symvision availability, marks 202612/book_chapter_surfaces.md done, then verifies and closes only parent PHASE bob-cli-wa.7. It must finish landing itself in its completion turn without waiting for its own future commit/push/CI and without force. Leave outer epic bob-cli-wa and its plan open.

[2026-12-10T12:02:40Z · bob-cli-wa.7.1.land--9] GO: cabinets matrix 338/338 pass, 110 screenshots, no capture failures (file:explicit:1e05eb93bfd40465e117a56f). Fixed bobSpawnJson row drop, chapters eager-detail/test math, reading best-panel probe, root branches settle, ref collapsed-foot un-collapse on Properties open. Deployed via bob plugins sync (2 copied). epic-symbols clean.

[2026-12-10T12:26:59Z · bob-cli-wa.7.1.land--a] GO after staged-monitor NO-GO (336/2 root-card-branches): fixed navGroupsTreeHandleChanged to rebuild direct-children buckets and clear directChildRows memo (296i-plugin-nav-groups-tree-index.js), rebuilt bundle, reran matrix inline 338/338 GO-PENDING-VISUAL-REVIEW, bob plugins sync deployed (1 copied), report retained as file:explicit:c5165fdb451b305c162058f8, epic-symbols clean for wa.7.1 and wa.7.

[2026-12-10T12:27:05Z · bob-cli-wa.7.1.land--a] Already closed; confirming GO 338/338 after direct-children rebuild fix.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wa.7.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.1.land.md) | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 6 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@02bf9dc`](https://github.com/bobs-org/bob-plugins/commit/02bf9dcfd0ff4b850cc264f4860438d48b4000fb) | feat(cabinets): harden book chapter ownership and lifecycle | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 02:53:59 EST |
| bob-plugins | [`bob-plugins@3117155`](https://github.com/bobs-org/bob-plugins/commit/3117155a2670a5b20dd127dc6d0d2f7fd3521f03) | fix(chapters): load mounted books from cached source | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 03:08:01 EST |
| bob-plugins | [`bob-plugins@8c0366a`](https://github.com/bobs-org/bob-plugins/commit/8c0366acc4c745e1b54920e0758d49f2eaceaf13) | fix(chapters): ship the cached-source fallback in the generated bundle | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 03:20:47 EST |
| bob-plugins | [`bob-plugins@2b335af`](https://github.com/bobs-org/bob-plugins/commit/2b335af0ae801044a65ebd9d0928490f94735d1f) | fix(cabinets): keep Electron TMPDIR short enough for Chromium sockets | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 03:28:55 EST |
| bob-plugins | [`bob-plugins@32917dd`](https://github.com/bobs-org/bob-plugins/commit/32917ddacee07fe900615d01e9e11a12ae6ed2a3) | fix(cabinets): show ref Properties from collapsed cards and harden acceptance probes | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 07:04:27 EST |
| bob-plugins | [`bob-plugins@c884fc4`](https://github.com/bobs-org/bob-plugins/commit/c884fc4000f6acea65947c251992a286d92c398e) | fix(ledger-tools): rebuild direct-children index on metadata change | [bob-cli-wa.7.1](bob-cli-wa.7.1.md) | 2026-12-10 07:27:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wa.7.1.1--1][1] | Need the governing epic decisions for this phase | 1 |
| read-by | [agent:bob-cli-wa.7.1.2][2] | Need epic DECISIONS that govern the cabinet phase | 3 |
| read-by | [agent:bob-cli-wa.7.1.land--1][3] | Review the assigned book chapter closeout scope and its descendants | 1 |
| read-by | [agent:bob-cli-wa.7.1.land--2][3] | Need current closeout bead status and remaining work | 1 |
| read-by | [agent:bob-cli-wa.7.1.land--9][3] | GO closeout: check wa.7.1 epic status before closeout | 1 |
| read-by | [agent:bob-cli-wa.7.1.land--a][3] | Closeout after GO cabinets matrix | 1 |
| read-by | [agent:bob-cli-wa.8][4] | Need landed plugin behavior (cabinet, kickers, page jump) to document in books contract and plugin docs | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.7.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.7.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wa.8/README.md

<!-- sase:referenced-by:end -->

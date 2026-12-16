# Bead: bob-cli-z0.16 — Docs, live recovery, live acceptance, and memory

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.16

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.16` · **Size:** medium
**Created:** 2026-12-15 10:32:49 EST · **Closed:** 2026-12-16 07:51:35 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

finish: complete docs and the vocabulary pass, run `bob snapshots recover` on the live blog album, tracks, and project, run the live acceptance loop and a second-host sync check, record budgets, and apply the memory decisions as answered.

## Notes

[2026-12-16T12:23:26Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): ended at agent killed (agent bob-cli-z0.16)

[2026-12-16T12:39:59Z · bob-cli-z0.16] PROPOSED FOLLOW-UP: Broaden glossary:prose-snapshot into Note Snapshot and Reading Copy — explain all eight eligible kinds, the shared album history and separate print targets, and the two stores. This phase was authorized to change only glossary:cabinet and decisions.

[2026-12-16T12:40:05Z · bob-cli-z0.16] PROPOSED FOLLOW-UP: Track sheets can show a Record badge on cold open — opening the generated sase_blog_zettel/tracks/section/close.md with gs before Obsidian indexed its frontmatter on a fresh profile gave species=record, title=close, with the correct album and 76 records. Once indexed the same page showed Track and 🏁 Conclusion. noteSnapshotSheetSpeciesFromBob in 241trb treats an unrecognized album page as a record. Check the track route as a fallback or refresh once metadata arrives.

[2026-12-16T12:41:11Z · bob-cli-z0.16] PROPOSED FOLLOW-UP: Immediate Retry can silently do nothing after a failed sheet print — in the 76-record blog loop the first click immediately after the XeLaTeX failure toast produced no second PDF in 90 s. Two reruns with a 400 ms delay filed the copy. In 241tnc the printing mark stays until snapshotServiceRefreshNow resolves, while 241tt proseSnapshotSheetPrint returns busy for that mark and the toast button discards the result. Keep Retry available or await refresh and report busy.

[2026-12-16T12:41:17Z · bob-cli-z0.16] PROPOSED FOLLOW-UP: Large-album sheet preview misses 300 ms — real Obsidian gs on the verified 76-record blog bundle with 1,500 other references took 637/422/522 ms to ready for first print, sibling edit and in-scope edit. Earlier z0.8 saw a 554 ms album preview p95. While a service refresh is pending the Prints row can also say unchanged for a freshly edited target even though the preview correctly offers a new print. Profile the keep preview and refresh per-target drift before claiming unchanged.

[2026-12-16T12:43:28Z · bob-cli-z0.16] PROPOSED FOLLOW-UP: Fix clock skew in reading-copy fixtures — with BOB_NOW set to 08:00 -0500 and the host at 07:35, snapshots keep wrote versions at 13:00Z but inline intake dated the first PDF 12:35Z and the retry 12:43Z. Both became text not kept after the second print, despite three verified versions. Reproduced twice in scratch Git vaults. Advancing fixture time between keeps while keeping it earlier than host time gave the expected v1/v3 joins. Check the intake timestamp source and avoid assuming a fixed BOB_NOW controls both clocks.

[2026-12-16T12:43:34Z · bob-cli-z0.16] PROPOSED FOLLOW-UP: Profile non-dry-run ref create keep overhead on 76-record albums — alternating seven fresh scratch Git pairs on the real blog v11 sources up to forced first XeLaTeX failure, new 02f9dc3 vs installed 36c7ed8 median paired delta +912 ms for the album (target +500), project +150 ms (+200). With just 02f9dc3 vs its -o export the deltas were +1181/+223 ms under concurrent build load. Dry runs alone miss publication and commit. Remeasure on an idle host and separate publish/Git from the duplicate projection/index work noted in z0.8.

[2026-12-16T12:44:29Z · bob-cli-z0.16] Epic budgets in ms unless marked. Rows 1–15 summarize the corresponding phase measurements. Rows 16 use the finished build (02f9dc362, bob-plugins dc005572) on Athena after recovery.

| Phase | Surface and target | Measurement |
| --- | --- | --- |
| 1 git_root_guard | Git root detection | p50/p95 1.41/2.07 vs 1.46/2.03 before. One extra check per commit. |
| 2 snapshot_store | Legacy prose list | ~176 vs ~184 warm debug, byte-identical. |
| 3 queued_names | Naming | One flock normally. Extra queued case estimated ~40 for two walks of 1,568 references. |
| 4 source_sets | Capture vs projection | Seven live runs, 0–6 additional median. Blog project 244 vs 240. |
| 5 album_bundle | 76-record bundle | Early capture 2.46–2.60 s median, improved by phase 8. Kept assembly 9, album projection 57–59, Close 15. |
| 6 snapshot_history | List p95 ≤150 all, ≤200 album | 40 runs, 91/24 live before backfill. Scratch with two versions and drift 129/71. |
| 7 reading_copy | Duplicate lookups | Up to one assembly per earlier album version (~9 per phase 5). No separate target. |
| 8 keep_command | Fresh Git keeps p95 ≤250 single, ≤800 album | 40 runs, ordinary 122, prose 118, project 339 OVER, album 731. Previous album 2276. |
| 9 ref_create_keeps | Added ≤200 single, ≤500 album | Live dry runs, medians of 3 vs installed, project −60, album −160, Close +10. See writes below. |
| 10 snapshot_diff | Prose v5 to live | Typical 23–25 vs prose diff 22–26. |
| 11 snapshot_recover | Exact Git preview | ~1.2 s per subject over ~18k commits. |
| 12 snapshot_service | Zero paint spawns | Zero. All-history p95 84 (311 under high load). Prose layout/numbers 32/80. |
| 13 snapshot_sheet | Next frame, numbers ≤300 | Ordinary layout/numbers 26/47, prose 30/95, closed-task sheet 154. |
| 14 snapshots_cabinet | Zero paint spawns, no work without history | Zero spawns. History-free checks 1.7/3.5 µs, 12-version album 56/49 µs, track key 22 µs. |
| 15 version_sheet | Zero paint spawns | Zero for Printed from. Version reads on demand, 16/16 tests. |
| 16 live list | Same p95 limits as 6 | 40 warm runs, all 134, album 77, Close 76. Medians 123/71/70. |
| 16 blog sheet | Same as 13 | 12 real Obsidian opens on 76 records + 1,500 library fixtures. First layout/numbers 27/431, worst warm 6/412. Numbers OVER. |
| 16 ref create | Same limits as 9 | Seven alternating fresh local Git pairs, through first forced XeLaTeX failure, verified keep commits vs installed 36c7ed8. Median paired deltas +150 project, +912 album OVER. Compared with -o on same binary +223/+1181 under concurrent build load. These are pre-render timings, not end-to-end PDF times. |

[2026-12-16T12:44:52Z · bob-cli-z0.16] Recovery and acceptance evidence, 2026-12-16. Checked landed work before printing. Athena and Apollo already had the recovered versions and both 261216 prints. Replayed bob snapshots recover first as previews then with -w on the close and not_ready track routes, sase_blog_zettel and sase_blog. All reported no new matches or writes. The recovered markers account for 11 exact states across 12 older prints. Four album states, three Close states for four copies (two share v6), three Not Ready states, one project state. Oct 16/17/19 project copies lack source digests and remain text not kept. The 76-record album v11 joins Close, project v5 joins its terminal print. The live Close preview and -s v11 -w returned exists, no new version or copy.

After vault sync both hosts were at c03511c1a13ae39b64ebea4c88c2ccd3974fb51d with no conflicts, snapshots check clean. Used the exact HEAD build locally and Apollo's 0.9.1+58.g02f9dc3. Compared stable IDs and SHA-256 of all 807 verified sources from snapshots show (including -F for files enumerated via diff ID ID) across 18 versions, including legacy prose. Both sorted-per-version inventories hashed to 4398286f03f3b3d4a778bbf2dbd779f06e8532a703a02c363d84678b40962c4e. Athena's default bob still predates the command.

Replayed the destructive parts in real desktop Obsidian against a private scratch Git root with local-only origin seeded via snapshots show from the live album v11 and project v5. 20/20 assertions passed. gs on Close (current title 🏁 Conclusion) kept all 76 records with the same e0be3a7a247f digest prefix and showed its chip on the album. One sibling edit gave 1 edited on the card and 1 edited since v1 on the sheet. Enter kept v2 with no duplicate copy. An in-scope edit and forced XeLaTeX failure kept v3 with Retry. Retrying after the refresh filed the copy, with 1/0/1 reading joins across v1/v2/v3. Terminal bob ref create sase_blog appeared in the project cabinet, pdftotext confirmed PROJECT · SASE on page one, final scratch check clean. No test edits or duplicate reading tasks in the live vault. Left Bryan's task untouched.

[2026-12-16T12:47:06Z · bob-cli-z0.16] PROPOSED FOLLOW-UP: Existing bob-cli-s6 reproduced in just check on 02f9dc362 with only docs and memory changes — native::highlights_ref::diagrams::tests::swap_replaces_local_svg_image_and_keeps_caption_width panicked at diagrams.rs:2209, Pandoc retained figure.svg with width 50%. Passed four isolated --exact reruns on the same tree. No additional task needed.

[2026-12-16T12:49:31Z · bob-cli-z0.16] PROPOSED FOLLOW-UP: Confirmed the queued_names lock flake already on bob-cli-z0 notes 1–5 — one_stem_is_named_by_one_print_at_a_time at queued_names.rs:134 hit name_busy immediately after release both in the library rerun and from a clean git archive of 02f9dc362 (unchanged Rust sources and test binary, 16 threads, 10,144 passed and just this failure). Passed in the original just check and 3/3 serial runs alongside both diagram tests. The other intermittent failure is bob-cli-s6.

[2026-12-16T12:51:35Z · bob-cli-z0.16] Finished snapshot and reading-copy docs, nav, prose and sync guidance, and the plugin cabinet reference. Applied the authorized Cabinet correction and two decision records with sase memory init. Ledger Tools 1.187.39 synced (manifest only). Live recover replay was idempotent, 11 recovered versions for 12 copies, 3 no-digest skips. Both hosts passed check and matched on 807 files across 18 versions. Real Obsidian replay on the verified blog bundle passed 20/20 including Retry after refresh, duplicate suppression, project cabinet and PDF kicker. Budget table, evidence and proposed follow-ups recorded. just docs-gen, just docs-check and npm run docs:check passed (449 passed, 1 skipped per docs run). npm build/test passed (12630 unit, 6 skipped, 48 perf). just check passed fmt and clippy, 16252 passed, 6 ignored and only bob-cli-s6 failed. Library rerun also exposed the known queued_names flake reproduced on the clean base. Full split coverage green (10142 plus 3 isolat

… and 49 more characters

## Dependencies

- **Depends on:** [bob-cli-z0.11](bob-cli-z0.11.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.13](bob-cli-z0.13.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.15](bob-cli-z0.15.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.9](bob-cli-z0.9.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.16](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md) | [bob-cli-z0.16](bob-cli-z0.16.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`edd11bf`](https://github.com/bobs-org/bob-cli/commit/edd11bf3c9857b94e0bf9082533e54e71f4b0c02) | docs(snapshots): distinguish kept versions from reading copies across Bob | [bob-cli-z0.16](bob-cli-z0.16.md) | 2026-12-16 07:52:38 EST |
| bob-plugins | [`bob-plugins@6f216e0`](https://github.com/bobs-org/bob-plugins/commit/6f216e074a2eb4a9e4178c6fe9da94492cc82303) | docs(ledger-tools): explain the Snapshots cabinet and reading copies | [bob-cli-z0.16](bob-cli-z0.16.md) | 2026-12-16 07:53:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.15][1] | Sibling phase notes: cabinet details and finish-phase scope | 2 |
| read-by | [agent:bob-cli-z0.16][2] | Collect closing-note measurements and verification for the finish budget table | 3 |
| read-by | [agent:bob-cli-z0.2][3] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.15/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->

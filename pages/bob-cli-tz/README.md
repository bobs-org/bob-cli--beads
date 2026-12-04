# Bead: bob-cli-tz — Album tracks: read one slice of an album as one beautiful page

[Bead Pages](../README.md) / bob-cli-tz

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.land`
**Created:** 2026-12-03 16:29:58 EST · **Closed:** 2026-12-04 02:29:34 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/album_tracks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md

<!-- sase:links:end -->

## Description

Every declared value of an album's Choices fields gets a bob-owned, read-only Markdown page at `<album>/tracks/<field>/<value>.md` that holds every matching record (fields, featured claim, chrome-stripped body with headings one level deeper) under its own H2. `bob albums sync` is the only writer; capture and `bob records` never touch tracks; a hand-edited track is reported and never overwritten. In Obsidian a Track Card frames the page, and tracks are reachable from the Album Card, Record Card chips, the Schema cabinet, and the `]n` / `]N` walk.

## Notes

[2026-12-03T22:25:57Z · bob-cli-tv.land] DISCOVERED ISSUE (resolved in passing): 6d5b2c49d (bob-cli-tz.3) left clippy::redundant_closure at src/native/host_catalog/txn.rs:945 (.map_err(|message| changed_after_planning(message))), which stops just check/just lint before tests and fails master CI lint + macOS lint (run 47211404207). The bob-cli-tv land commit replaces it with .map_err(changed_after_planning) (behavior-identical, rustfmt-joined line); no tz action needed beyond rebasing over it.

[2026-12-03T22:41:16Z · bob-cli-tu.land] DISCOVERED ISSUE: bob-cli-tu.2 PROPOSED FOLLOW-UP #2 is independently reproduced by the bob-cli-tu lander on clean 6d5b2c49 with just check (ToolRun f80ad845ebce3f4a51980fdb9f8aa512): src/native/host_catalog/txn.rs:945 .map_err(|message| changed_after_planning(message)) triggers clippy::redundant_closure. This is the exact issue already tracked in note #1 and fixed in the other lander pending commit, so no new task. Please retain that fix when it reaches master. The added removals: Vec::new() in records/tidy.rs preserves this epic’s restamp transaction behavior.

[2026-12-03T22:46:44Z · bob-cli-tu.land] Resolution update from bob-cli-tu landing: 5249f187 has now landed on origin/master and this checkout fast-forwarded to it. It replaces the exact redundant closure from tu.2 #2 with .map_err(changed_after_planning). The follow-up proposal is resolved; no new task needed.

[2026-12-04T06:56:15Z · bob-cli-tz.land] LANDING TRIAGE (bob-cli-tz.land) of every child PROPOSED FOLLOW-UP:
- tz.1 #1 / tz.7 #1 (bob-plugins unit failures: gcal-events, pomodoro-home-chips, pomodoro-themes, daily-context-incremental): DECLINED, no longer reproduce. All four suites pass at bob-plugins HEAD c553787a (40/39/40/8 ok) after the later editor fixes 9fb275cb/7cec2b94/a94ea879.
- tz.1 #2 (perf CPU budgets): nav-groups-tree perf now passes 2/2 at HEAD. The editor-update 'expanded editor workload' cursorAndScroll ceiling (34.5 ms) still fails on apollo, and identically on the pre-tz commit 7cec2b94 (35.14/37.23 vs HEAD 35.44/35.87 ms/op), so it is not caused by tz. The gate was calibrated by bob-cli-s9.15.1 (0dd1fe9a), so it is recorded as a DISCOVERED ISSUE note on in-progress epic bob-cli-s9 instead of a new task.
- tz.2 #1 (full-suite failures): meet_route x15 'pandoc command not found' on master CI is the existing task bob-cli-sy, +1'd with run 47275723123 evidence. The syntax-coverage/projects-catalog goldens task bob-cli-u0 was fixed by tz.10's e473614d/be0ab9d0 and closed with verification. The remaining local failures (profile/callouts/diagrams/ref_library attach/recatalog) come from apollo's /usr/bin/pandoc 3.1.3 and all pass with pandoc 3.1.11.1. They are environmental, not caused by tz, and CI does not run them, so no task.
- tz.6 #1 / tz.7 #2 / tz.8 #1 (docs privacy lint editor-performance.md:231): DECLINED, already fixed by bob-cli-s9.15.1 commit a94ea879, which replaced the home path with the /home/alex placeholder.
- tz.7 #3 / tz.9 #1 / tz.10 #1 (real-Obsidian Track Card, entry-point, and live acceptance e2e never exercised): caused by this epic (the plan required them) and kept as epic work in the landing tale.

[2026-12-04T07:29:34Z · bob-cli-tz.land] Landing tale complete. Fixes 1-8 in bob-plugins with tests: (1) Ctrl+Shift+P on track opens Schema Card at field via 551 track-fallback reading cached track_field with path fallback, tested in test-navigation-album-schema-fallback (track routes with field; path fallback); (2) record-section CSS rewritten for Reading (.el-h2, .el-h2+.el-p) and Live Preview (.cm-line.HyperMD-header-2, .HyperMD-header-2+.cm-line+.cm-line), pinned in test-ledger-tools-track-card; (3) album hue resolved like Album Card via notebookHostHueName on albumPath, set as data-root-hue + accent on card and surface scope, never spawning bob, tested via trackCardAlbumHue/ApplyHue; (4) dek reuses stored [!track] head with breakdown via trackCardDekFromSource with count-only fallback, model passes sourceText through host cache; (5) edit guard now reads Tracks are generated — this edit stops bob from refreshing <choice>. Edit the <singular> instead, keeping Open/Undo, tested in track-card-ux; (6) Track Card title-block ↗ Record action runs bob-ledger-tools:open-track-record, falling back to first record outside any section, pinned in track-card tests; (7) missing-track notice uses cached album title via missingTrackAlbumTitle with stem fallback, tested in group-links; (8) Record Card chips resolve anchor from track metadata cache H2 whose section holds the ↗ link, falling back to raw title only when cache not ready, tested for escaped + untitled in cabinet-tracks. Docs updated: track-card.md (dek, Ctrl+Shift+P, action, styling selectors, guard text, missing-track title), albums.md (Ctrl+Shift+P, sanitized H2 chips), record-card.md (sanitized H2 fallback). Verification: bob-plugins npm run build + build:check clean; focused suites pass (fallback, track-card, track-card-ux, cabinet-tracks, group-links, record-sheet 59, bundle-budget 2, track e2e offline 3 pass + 1 UNRUN without BOB_BIN); test:unit 11203 pass / 0 fail / 7 skipped; test:perf 46 pass / 1 fail = known apollo editor-update-cpu-performance expanded cursor+scroll 35.32ms vs 34.5ms ceiling (recorded on bob-cli-s9, reproduces on unmodified HEAD per land triage); docs:check passed (449 passed, 1 skipped); bob plugins sync from primary: 0 copied, all up to date (linked landing changes deploy on next sync after commit lands). Athena real-Obsidian CDP probe 15/15 PASS, bob 0.6.0 with album_tracks_v1, Electron /snap/obsidian/current/app/obsidian under xvfb-run: bob-sync-json ok, track-generated liked.md, capability ok, plugin-loaded, track-opened Reading, card-mounts with hue green + action + H2, track-absorbed hidden, rail k-of-n '2 of 2', card-action, member-h2, source-absent (0 visible cards in Source), live-card + live-hairline 1px + live-meta muted small + live-hue green; report /tmp/track-cdp-report.json on athena (also /tmp/track-cdp-report-athena.json locally). Offline track e2e self-test with BOB_BIN on athena: offline self-test complete (bob 0.6.0). Restating land findings: bob-cli verified against source, master CI green except 15 meet_route pandoc tests tracked by bob-cli-sy; stale #[allow(dead_code)] removed from src/native/albums/{tracks,projection}.rs, parse_track_path deleted, parse_trailer test-only; follow-up triage per LANDING TRIAGE note on bob-cli-tz (no new task beads).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tz.1](bob-cli-tz.1.md) | Plugin guards: tracks are never members, records, or accidental notes | ✓ closed | small | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.10](bob-cli-tz.10.md) | Acceptance: live backfill, day-one narrowing, real Obsidian, memory | ✓ closed | medium | 2026-12-03 | 1 | 4 |
| [bob-cli-tz.2](bob-cli-tz.2.md) | Track model: shared projection, \`tracks:\` key, membership, and path identity | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.3](bob-cli-tz.3.md) | Guarded deletes in the host-catalog transaction | ✓ closed | small | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.4](bob-cli-tz.4.md) | Track render: the Markdown emitter, digest, and state classifier | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.5](bob-cli-tz.5.md) | Track isolation: tracks stay out of every other bob reader and writer | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.6](bob-cli-tz.6.md) | \`bob albums sync\` writes tracks; list and check report them | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.7](bob-cli-tz.7.md) | Track Card: the property card, members cabinet, rail, and record styling | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.8](bob-cli-tz.8.md) | Track UX: open the record, edit guard, stale-on-open refresh, Restore | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tz.9](bob-cli-tz.9.md) | Entry points: Tracks cabinet, record chips, schema chips, index headings | ✓ closed | medium | 2026-12-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tz: Album tracks: read one slice of an album as one beautiful page [closed]"]
    n1["bob-cli-tz.1: Plugin guards: tracks are never members, records, or accidental notes [closed]"]
    n2["bob-cli-tz.10: Acceptance: live backfill, day-one narrowing, real Obsidian, memory [closed]"]
    n3["bob-cli-tz.2: Track model: shared projection, `tracks:` key, membership, and path identity [closed]"]
    n4["bob-cli-tz.3: Guarded deletes in the host-catalog transaction [closed]"]
    n5["bob-cli-tz.4: Track render: the Markdown emitter, digest, and state classifier [closed]"]
    n6["bob-cli-tz.5: Track isolation: tracks stay out of every other bob reader and writer [closed]"]
    n7["bob-cli-tz.6: `bob albums sync` writes tracks; list and check report them [closed]"]
    n8["bob-cli-tz.7: Track Card: the property card, members cabinet, rail, and record styling [closed]"]
    n9["bob-cli-tz.8: Track UX: open the record, edit guard, stale-on-open refresh, Restore [closed]"]
    n10["bob-cli-tz.9: Entry points: Tracks cabinet, record chips, schema chips, index headings [closed]"]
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
    n1 -.-> n7
    n3 -.-> n5
    n3 -.-> n6
    n4 -.-> n7
    n5 -.-> n7
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-tz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.1/README.md) | [bob-cli-tz.1](bob-cli-tz.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.10.md) | [bob-cli-tz.10](bob-cli-tz.10.md) | 4 |
| [bbugyi200.apollo.bob-cli-tz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.2/README.md) | [bob-cli-tz.2](bob-cli-tz.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.3/README.md) | [bob-cli-tz.3](bob-cli-tz.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.4/README.md) | [bob-cli-tz.4](bob-cli-tz.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.5/README.md) | [bob-cli-tz.5](bob-cli-tz.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.6/README.md) | [bob-cli-tz.6](bob-cli-tz.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.7/README.md) | [bob-cli-tz.7](bob-cli-tz.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.8/README.md) | [bob-cli-tz.8](bob-cli-tz.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.9/README.md) | [bob-cli-tz.9](bob-cli-tz.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-tz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md) | [bob-cli-tz](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6d5b2c4`](https://github.com/bobs-org/bob-cli/commit/6d5b2c49dd26afd607380b93d6b5bc30db6c35ba) | feat(host-catalog): add guarded transactional removals | [bob-cli-tz.3](bob-cli-tz.3.md) | 2026-12-03 16:52:54 EST |
| bob-plugins | [`bob-plugins@f6363af`](https://github.com/bobs-org/bob-plugins/commit/f6363af5b54725cd78c919b445d961f6858dd9b8) | feat(bob-plugins): guard album tracks as generated projections | [bob-cli-tz.1](bob-cli-tz.1.md) | 2026-12-03 17:04:46 EST |
| bob-cli | [`bdfd856`](https://github.com/bobs-org/bob-cli/commit/bdfd8566fc7b7984c70428870162076d22fe8bf5) | feat(albums): extract engine-neutral projection and add tracks selection model | [bob-cli-tz.2](bob-cli-tz.2.md) | 2026-12-03 18:08:10 EST |
| bob-cli | [`f418a5b`](https://github.com/bobs-org/bob-cli/commit/f418a5b9f4abcd866fa45b75be3a11ba05116a96) | feat(albums): render and classify track projections | [bob-cli-tz.4](bob-cli-tz.4.md) | 2026-12-03 19:01:55 EST |
| bob-cli | [`d1418cf`](https://github.com/bobs-org/bob-cli/commit/d1418cf1870a35a63fc3f98f8ef414daa6e9273e) | feat(albums): isolate track projections from readers and writers | [bob-cli-tz.5](bob-cli-tz.5.md) | 2026-12-03 19:28:39 EST |
| bob-cli | [`410ab89`](https://github.com/bobs-org/bob-cli/commit/410ab8984574db5a362215922ac00f3e16bf7efe) | feat(albums): sync stored track projections and reporting | [bob-cli-tz.6](bob-cli-tz.6.md) | 2026-12-03 20:36:49 EST |
| bob-plugins | [`bob-plugins@70f4eb1`](https://github.com/bobs-org/bob-plugins/commit/70f4eb100a44264a0724d97e240dc4e0b61feb8e) | feat(bob-plugins): paint the Track Card for stored album tracks | [bob-cli-tz.7](bob-cli-tz.7.md) | 2026-12-03 21:05:12 EST |
| bob-plugins | [`bob-plugins@426ff11`](https://github.com/bobs-org/bob-plugins/commit/426ff11b5362c336c55cd300a4715465bca03f71) | feat(track-card): add track record UX and restore | [bob-cli-tz.8](bob-cli-tz.8.md) | 2026-12-03 21:45:50 EST |
| bob-plugins | [`bob-plugins@c553787`](https://github.com/bobs-org/bob-plugins/commit/c553787a94e4b0cab4caa876fa9829bd982531ec) | feat(tracks): add Tracks cabinet and track entry-point links | [bob-cli-tz.9](bob-cli-tz.9.md) | 2026-12-03 22:20:55 EST |
| bob-cli | [`6b8ccba`](https://github.com/bobs-org/bob-cli/commit/6b8ccba851d2277fb6c99251d856363fb38f2f53) | docs(memory): document album tracks | [bob-cli-tz.10](bob-cli-tz.10.md) | 2026-12-03 22:46:47 EST |
| bob-cli | [`cf6dd4f`](https://github.com/bobs-org/bob-cli/commit/cf6dd4f3ae37a8489c53613a585c58d2a4cc47a3) | fix(refs): infer parents for album track snapshots | [bob-cli-tz.10](bob-cli-tz.10.md) | 2026-12-03 23:56:26 EST |
| bob-cli | [`e473614`](https://github.com/bobs-org/bob-cli/commit/e473614d2dfb1bc96571239ff8cbd6a725c8bb84) | test(albums): update stored track expectations | [bob-cli-tz.10](bob-cli-tz.10.md) | 2026-12-04 00:20:52 EST |
| bob-cli | [`be0ab9d`](https://github.com/bobs-org/bob-cli/commit/be0ab9d0532fc078c2e2323b750d85f7a6b6c9f9) | test: update Pandoc nested callout syntax golden | [bob-cli-tz.10](bob-cli-tz.10.md) | 2026-12-04 00:41:23 EST |
| bob-cli | [`b931016`](https://github.com/bobs-org/bob-cli/commit/b931016d6546d255391d06a26fb86af3e23c0c72) | refactor(albums): drop stale phase dead-code allowances from album tracks | [bob-cli-tz](README.md) | 2026-12-04 01:58:07 EST |
| bob-plugins | [`bob-plugins@75441d4`](https://github.com/bobs-org/bob-plugins/commit/75441d4040f530c617c941448f271d6c86ce9ca3) | feat(tracks): land Track Card gaps with real-Obsidian proof | [bob-cli-tz](README.md) | 2026-12-04 02:31:30 EST |
| bob-cli--plans | [`bob-cli--plans@eee0bcb`](https://github.com/bobs-org/bob-cli--plans/commit/eee0bcb74dd1b0116c8b40bb1d93acefd3c5a0af) | chore(plans): mark album tracks epic plan done | [bob-cli-tz](README.md) | 2026-12-04 02:32:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.land][1] | Concurrent epic touching album projection; check overlap with album editions landing | 1 |
| read-by | [agent:bob-cli-tu.land][2] | Need causal ownership and latest resolution of host_catalog redundant closure | 1 |
| read-by | [agent:bob-cli-tv.land][3] | Check whether the epic that introduced the txn.rs clippy failure is active | 1 |
| read-by | [agent:bob-cli-tz.land][4] | Need the epic scope, children, and linked plan file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ts.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tu.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tv.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md

<!-- sase:referenced-by:end -->

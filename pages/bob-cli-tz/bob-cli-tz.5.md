# Bead: bob-cli-tz.5 — Track isolation: tracks stay out of every other bob reader and writer

[Bead Pages](../README.md) / [bob-cli-tz](README.md) / bob-cli-tz.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.5` · **Size:** medium
**Created:** 2026-12-03 16:29:58 EST · **Closed:** 2026-12-03 19:27:12 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

## Description

track_isolation: keep track files out of bare-name link resolution, task, stats, plan, done, prose, ref, and freshness scans and vault-wide writers; stop `records show` reporting them; teach capture's `@album/tracks/...` refusal; add a `track` kind to Go To Notes and the props contract; write track links by exact path; guard capture lanes with a zero-track-read counter.

## Notes

[2026-12-04T00:27:12Z · bob-cli-tz.5] track_isolation done: NoteIndex keeps tracks in relative_paths but out of basename_paths (bare [[memory]] resolves to record, exact track path resolves); records show outside-folder skips tracks; capture @<album>/tracks refuses with teaching message (record_tracks_route) and [[ inserts tracks by exact path only; note_catalog gains Track kind (as_str track, rank 5, title=choice label, detail=<Album>·<Field> from alias, zero extra reads); props gains NoteKind::Track (wire track, all keys read-only). Scanners skip via is_album_tracks_path_in_vault/dir_in_vault: stats, dataview (covers freshness/plan), vault_note_paths (covers task pickers/reconcile/relations), collect_done, task_status_hooks, snooze, records/check, notebooks, prose, tick, highlights_ref/sync; link-repair (capture_links, rename) intentionally includes tracks (digest-tolerated) with comment; ref/gmail/template scoped with comment. Tests observed passing: vault_links track_paths_stay_out, records show outside_folder_skips, capture_language album_tracks_routes_refuse, capture album_index zero_track_files, note_catalog track_kind, props track_keys_read_only, dependency vault_note_paths_skips, dataview native_walk_skips. Full lib suite: 8919 passed, 27 failed pre-existing environmental (pandoc alerts extension, meet_route, ref attach) reproducing on clean base. Docs: props.md wire list + role row, golden updated; docs-check links pass (tutorial step timeout environmental). Bench_capture not run on athena (workspace is apollo); Go To change is frontmatter-only zero extra reads, no new I/O. No track file written. Audited walkers: stats/index, dataview/sources+index, capture_dependency_tasks, collect_done/transform+pair, task_status_hooks/parse, snooze/shell, records/check+show, notebooks/snapshot, meetings/model (link index keeps tracks), tick/gates, prose/vault, highlights_ref/sync+create+rename, gmail/compose+list+note (scoped mail), task_drawer_rename (vault_note_paths + scoped template), freshness/state (upstream dataview), capture_links (exact-path), vault_links, note_catalog, props.

## Dependencies

- **Depends on:** [bob-cli-tz.2](bob-cli-tz.2.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tz.6](bob-cli-tz.6.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-tz.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.5/README.md) | [bob-cli-tz.5](bob-cli-tz.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d1418cf`](https://github.com/bobs-org/bob-cli/commit/d1418cf1870a35a63fc3f98f8ef414daa6e9273e) | feat(albums): isolate track projections from readers and writers | [bob-cli-tz.5](bob-cli-tz.5.md) | 2026-12-03 19:28:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tz.5][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-tz.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md

<!-- sase:referenced-by:end -->

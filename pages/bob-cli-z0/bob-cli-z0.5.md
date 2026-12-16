# Bead: bob-cli-z0.5 — Kept-universe album loader and album-family subjects

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.5` · **Size:** medium
**Created:** 2026-12-15 10:32:48 EST · **Closed:** 2026-12-15 13:14:02 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

album_bundle: split load_album_edition into live discovery and pure assembly from an AlbumBundle, keep the album note plus every member under the existing composite digest, and resolve track and record gestures to the album subject plus a print target with a per-target content set.

## Notes

[2026-12-15T18:13:37Z · bob-cli-z0.5] For snapshot_history, reading_copy, keep_command: load_album_edition now = discover_album_bundle (registry + folder walk, live) or, when the store is SourceStore::from_kept, load_album_edition_from_bundle (kept files only, via the new SourceStore::kept_roles), then pure assemble_album_edition(&AlbumBundle). Album-family membership in a kept store = kept files with role member directly under <album stem>/; the story note = kept role story that is still prose (it alone decides story order). capture_source_set on an album, track page, or record now captures the whole album (one -C -U album projection): album subject, records member, bound prose note story, record/intro embeds embed; track pages are never kept (plan_projection reads a track host as a lookup unless -M). SourceSet gained target, scheme (DigestScheme::Sha256 | AlbumEdition, as_str = manifest digest_scheme) and digest (the plan source_digest; album capture cross-checks album_family_digest(files)). Exports in note_snapshot: resolve_subject -> SnapshotSubject{subject,target}, target_sources(edition, target_path) -> album source + in-scope records (album = all, record = itself, track = own + subtracks from the track model), album_family_digest(files), edition_digest (pub(crate) for the store), verify_album_rendered_from(kept, digest, store) (album post-render check: unread embeds allowed, since a track/record or a print without -C/-U never reads other passages; DigestMismatch -> code source-mismatch). Lookups stay live: the kept parent crumb follows the album parent: link (live discovery prefers the registry breadcrumb), and a track page whose album note was deleted live no longer classifies as a track, so reading_copy should classify track targets knowing their kept album if that matters. docs/snapshots.md (snapshot_history) should say the story note is kept with role story but stays outside the composite digest (noted in docs/highlights-create.md).

[2026-12-15T18:13:42Z · bob-cli-z0.5] Budgets (release build, read-only on ~/bob, 7 runs, median/max): capture_source_set(sase_blog_zettel.md) keeps 78 files / 254 KiB in 2565-2596 / 2643-3064 ms; via the Close track page 2461/2521 ms (same 78 files). Plain default projection today (what ref create runs): album 364-382 / 378-395 ms, Close 318/334 ms. Widened -C -U projection 2567-2576 / 2629-2762 ms, -C alone 389/398, -U alone 2545/2574 -> the -U projection is the whole capture cost. Kept-universe print from the bundle: album 57-59 / 61-62 ms, Close 15/16 ms; kept bundle assembly alone 9 / 9-12 ms. Capture is therefore OVER the 800 ms keep -m -w and 200 ms live-drift budgets for the largest album until the follow-up below lands.

[2026-12-15T18:13:48Z · bob-cli-z0.5] PROPOSED FOLLOW-UP: Make -U note-snapshot projection of sase_blog_zettel fast enough for album keeps — 75 of its 76 records carry #hide notes with ~72 [[lib/chat/sase_blog_zettel_anchor_fold_triage.pdf#page=N]] links; each resolves as missing (lib/ is excluded) and VaultNotes::resolve_note then runs member_suggestions -> near_stems edit distance over every vault stem, ~11 ms per link (a member link costs ~10 us). That is ~2.2 s of the 2.6 s capture (capture always projects with -C -U) and the same cost in today`s ref create -U. Likely fixes: skip suggestions for links into excluded dirs or non-Markdown targets, cache near_stems per target within one projection, or compute suggestions only when a warning is shown. Needed before keep_command can meet its 800 ms / live-drift 200 ms budgets on the largest album.

[2026-12-15T18:14:02Z · bob-cli-z0.5] album_bundle landed: load_album_edition split into live discover_album_bundle (registry + folder walk) and pure assemble_album_edition(&AlbumBundle); load_album_edition_from_bundle builds only from a kept store`s files (never walks <album>/ or the registry), and load_album_edition routes kept stores there, so record/track prints from a version need no new parameters. Album-family source set = album (subject) + every record (member) + bound prose note when story order applies (story, outside the unchanged bob-album-edition-v1 digest; gap noted in docs/highlights-create.md) + record/intro embeds (embed); track pages are never kept (plan_projection reads a track host as a lookup unless -M). capture_source_set resolves the subject (resolve_subject: Track/Record/Album -> album, else the note) and records scheme + digest; target_sources gives album + in-scope records from the edition track model; verify_album_rendered_from is the album post-render check. Goldens taken first (new track-parent, track-leaf, track-story-memory; existing album/record/track/story goldens) all unchanged. 12 new tests: live == kept projected Markdown + digest for album, record, parent track, leaf track, bound-story album/track, unbound album; a record added after keep never prints; edited/deleted records and a deleted album note print kept bytes; a rewritten track page leaves the kept set equal; a sibling edit leaves the Memory target content set equal while an in-scope edit changes it; story note kept but not digested; embeds kept and allowed unread by narrower targets; digest/member mismatch refused; kept store without the album refuses; subject resolution. just check (fmt, clippy gate, all test binaries) passes; just docs-gen no diff; just docs-check passes; no epic symbols. Budgets and the -U performance follow-up are in the notes.

## Dependencies

- **Depends on:** [bob-cli-z0.4](bob-cli-z0.4.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.6](bob-cli-z0.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.5/README.md) | [bob-cli-z0.5](bob-cli-z0.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`36c7ed8`](https://github.com/bobs-org/bob-cli/commit/36c7ed81cd36eeb8462034ef77cf8a0835a4c780) | feat(snapshots): keep an album as one subject and print it from kept files only | [bob-cli-z0.5](bob-cli-z0.5.md) | 2026-12-15 13:28:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.16][1] | Extract exact timing figures for each phase from the untruncated notes | 2 |
| read-by | [agent:bob-cli-z0.2][2] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.5][3] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-z0.7][4] | Learn what earlier phases built for reading_copy | 2 |
| read-by | [agent:bob-cli-z0.8][5] | Check how earlier phases measured source-set capture timing against keep budgets | 1 |
| read-by | [agent:bob-cli-z0.land][6] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.8/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-z0.4 — Source-set capture and kept-source rendering for single-note subjects

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.4` · **Size:** medium
**Created:** 2026-12-15 10:32:48 EST · **Closed:** 2026-12-15 11:42:50 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

source_sets: tag SourceStore reads as content or lookup. Capture a note's source set (the note plus its one-level embeds, with attachments recorded by digest) with a two-read stability rule. Seed a store from kept files only, and add the post-render digest check.

## Notes

[2026-12-15T16:42:29Z · bob-cli-z0.4] For album_bundle: every SourceStore read now takes a SourceRead (Content(role) | Lookup). plan_projection (plan.rs, plan_snapshot minus the parent) tags the host read Content(Subject) for every kind, including track and record pages; album.rs tags the album note Subject and members Member; parent crumbs, fragment checks, block excerpts, ref-note probes and classification are Lookup. album_bundle should retag track-page host reads as lookups (track pages are never sources), add ContentRole::Story for a bound prose note, and build album-family sets from AlbumEdition.sources. SourceStore::from_kept / with_kept_loader seed kept bytes at vault_root.join(path) and give VaultNotes a kept-first resolution overlay (resolve.rs KeptNotes); read_vault_relative skips canonicalize for kept paths, so load_album_edition_from_bundle can read deleted members.

[2026-12-15T16:42:34Z · bob-cli-z0.4] Budgets (release build, read-only on ~/bob, 7 runs, median/max): capture_source_set adds 0-6 ms over the plain projection ref create already runs. sase_blog.md (2 files, 4 attachments) 244/249 ms vs plain 240/253; sase_better_macros.md (2 files) 217/233 vs 220/225; bob.md (71 KB, 10 attachments) 135/140 vs 128/143; sase_model.md (1 file) 142/144 vs 141/143.

[2026-12-15T16:42:40Z · bob-cli-z0.4] PROPOSED FOLLOW-UP: Parent-crumb title lookups dominate single-note projection time — 1-2 KB children of sase.md (sase_model, sase_config) take ~140 ms to project, about the cost of projecting the 70 KB sase.md itself (~126 ms), consistent with the readable-title path in transclusion.rs running project_obsidian_syntax_as over the whole parent just for its title. sase_blog.md capture p95 is ~249 ms against the 250 ms keep -m -w budget; a title-only scan (frontmatter title, then first H1) would likely recover ~100 ms per print and per keep.

[2026-12-15T16:42:50Z · bob-cli-z0.4] source_sets landed: SourceStore reads are tagged Content(role)|Lookup and content_sources() exposes {path, sha256, role, bytes}; capture_source_set (note_snapshot/source_set.rs) runs plan_projection once (no pandoc) over saved_note reads, keeps subject + one-level embeds, records attachments by digest, and applies the two-read rule (3 retries, then text-moving); SourceStore::from_kept seeds kept bytes by vault-root-joined path with kept-first link resolution and a typed outside-kept-set error on unseeded content reads; verify_rendered_from is the post-render check (outside-kept-set / source-mismatch). 14 new tests cover: edited embed prints kept bytes, deleted embed and subject still print, moved embed prints from its kept path, unseeded content read trips the check, unread kept file and drifted live render fail the check, empty-then-restored file never captures empty bytes, text-moving after retries, settle-on-retry, single file read once, kept render byte-identical to live. Existing 35 projection goldens unchanged. just check, just lint, just docs-gen (no diff), just docs-check all pass; no epic symbols.

## Dependencies

- **Blocks:** [bob-cli-z0.5](bob-cli-z0.5.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.4/README.md) | [bob-cli-z0.4](bob-cli-z0.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3ff7cf4`](https://github.com/bobs-org/bob-cli/commit/3ff7cf468d2d9430b2c7f1fc26499dc594927bcf) | feat(snapshots): capture note source sets and verify prints from kept bytes | [bob-cli-z0.4](bob-cli-z0.4.md) | 2026-12-15 11:43:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.16][1] | Extract exact timing figures for each phase from the untruncated notes | 2 |
| read-by | [agent:bob-cli-z0.2][2] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.4][3] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z0.5][4] | see what source_sets phase delivered | 2 |
| read-by | [agent:bob-cli-z0.7][5] | Learn what earlier phases built for reading_copy | 2 |
| read-by | [agent:bob-cli-z0.8][6] | Check how earlier phases measured source-set capture timing against keep budgets | 1 |
| read-by | [agent:bob-cli-z0.land][7] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.8/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-z0.7 — Reading copies printed from any kept version, deduplicated per target

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.7` · **Size:** medium
**Created:** 2026-12-15 10:32:48 EST · **Closed:** 2026-12-15 17:56:15 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

reading_copy: generalize create_prose_reading_copy to print any (version, target, options) from the kept universe through existing intake with the post-render check. Record print options in the source catalog and deduplicate on (version, target, options).

## Notes

[2026-12-15T22:55:25Z · bob-cli-z0.7] HANDOFF for keep_command (z0.8) and ref_create_keeps (z0.9): call crate::native::snapshots::reading_copy::print(&ReadingRequest{bob_dir, history, version: &VersionRow, target (vault-relative page), options: NotePrintOptions{closed, show_hidden}, parent, again, write}) -> ReadingOutcome{state, target (route), options, ref, task, printed_from, error, warnings}. States: would_file|filed|queued|exists|elsewhere|busy|failed; ReadingOutcome::failed() is true for failed|busy (exit 1). `version` need not be in `history`: pass a VersionRow built from the planned/just-published files (VersionRow now carries digest_scheme) and the unchanged-target rule still finds an earlier copy (printed_from = that version id). Prose-layout rows print through KeptText::Prose (byte-identical to bob prose snapshot) and share its reading lock key; notes-layout rows print via SourceStore::from_kept with the post-render check (codes outside-kept-set / source-mismatch). A fresh print with intake off returns state queued with ref null, exactly like prose. Remove #[cfg_attr(not(test), allow(dead_code))] on `pub(crate) mod reading_copy` in src/native/snapshots/mod.rs once keep calls print(). The engine is highlights_ref::create::create_snapshot_reading_copy(bob_dir, &KeptPrint{text: KeptText::{Prose{bytes}|Files{files, album, digest}}, target, options}, parent, readings, dry_run) in src/native/highlights_ref/create/snapshot_reading.rs; create_prose_reading_copy is now a thin wrapper over it.

[2026-12-15T22:55:39Z · bob-cli-z0.7] PROPOSED FOLLOW-UP: Make `elsewhere` per (version, target, options) — version manifests record no print target or options, so a version kept for reading on host A to print Close reports `elsewhere` on host B for the album or any other target until A's copy syncs (-a overrides). keep_command could add an optional `target` + `options` to the schema 2 manifest (additive) and reading_copy::existing would then match them.

[2026-12-15T22:55:45Z · bob-cli-z0.7] PROPOSED FOLLOW-UP: Record `-S` section selection in source_note_options — `bob ref create NOTE -S Intro` of a vault note records no options today, so it joins its version as a default-options reading copy and a later keep or gs would report `exists` for a partial print. Either record sections (for example `section:<name>`) or stop treating section-limited prints as reading copies.

[2026-12-15T22:55:50Z · bob-cli-z0.7] PROPOSED FOLLOW-UP: Bug — native::albums::prose_rules::tests::an_accepted_write_breaks_nothing (proptest) fails on the clean base a3bef545 with the shrunk counterexample start = ["a to_write anchor memory - -", "b seed - - - -", "c seed - - - -", "d to_write fold - a -", "e seed - - - -", "f seed - - - -"], edits = {0: "x seed - - - -"} -> "d HostInvalid at src/native/albums/prose_rules.rs:1277" (seed cc a6e9ca559d5bd3211f5060f7316a7ab96d32f657defecd8af606cf90412f4413). Reproduced identically in a clean worktree with the seed file; the regression file was not committed so just check stays green. Not touched by this phase.

[2026-12-15T22:55:56Z · bob-cli-z0.7] PROPOSED FOLLOW-UP: Flaky test native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time failed again in one full just check run here (name_busy after drop) and passed 3/3 isolated and in the second full run — same flake z0.6 recorded in its note #1; not touched by this phase.

[2026-12-15T22:56:15Z · bob-cli-z0.7] reading_copy landed. Generalized create_prose_reading_copy into create_snapshot_reading_copy (new highlights_ref/create/snapshot_reading.rs): notes-layout versions print from SourceStore::from_kept with -C/-U applied, and a projection hook in create_vault_note_route_with_outcome runs the post-render check (new verify_note_rendered_from for single notes; verify_album_rendered_from for the album family; plus plan digest == version digest) before anything is named, rendered, or filed (outside-kept-set / source-mismatch). Prose prints through the same engine with only its own text seeded, byte-identical. Every vault-note print now records sorted non-default options as additive source_note_options in code.json (closed, plain, show_hidden; absent = defaults, so default catalogs are unchanged). New snapshots::reading_copy::print dedupes on (version, target, options): exists / queued (new target+options-aware readings::queued_copy; prose is_queued now delegates) / elsewhere, a per-(version,target,options) render lock (busy, prose default key shared) with a re-check under the lock, and the unchanged-target rule (drift::unchanged_target_run) naming the earlier copy and version unless -a. Parent defaults to the newest reading of that target, then default_parent (track walks album). #hide notes that print on ordinary/notebook/area/project targets warn with a count. VERIFIED: 17 new tests (exists for same target+options, other options/-a print; album target vs track vs record not duplicates; added + mangled record never read; unchanged INNER names v1 copy after an unrelated edit, changed track reprints; planned version finds earlier copy; queued per target+options; elsewhere; busy; newest-reading parent; #hide counts; damaged refused; outside-kept-set, digest mismatch, bad target; source_store options round trip; and an end-to-end write through intake with fake renderers proving the kept embed prints over a live edit, code.json records digest + ["closed"], a repeat finds the queued copy without rendering, default options read again under a new name). just check: exit 0, 16052 passed, fmt + clippy gate clean (first run: two pre-existing failures noted as follow-ups, both reproduce off this change). just docs-gen no diff; just docs-check passed. Docs: docs/snapshots.md Reading copies, docs/highlights-create.md source_note_options. Budgets: no budget row belongs to this phase; ref create only gains an optional catalog field, and the duplicate look costs one kept-edition assembly per older album version (~9 ms each per z0.5). No epic symbols.

## Dependencies

- **Depends on:** [bob-cli-z0.6](bob-cli-z0.6.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.8](bob-cli-z0.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.7/README.md) | [bob-cli-z0.7](bob-cli-z0.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9afe5a6`](https://github.com/bobs-org/bob-cli/commit/9afe5a6ba499f93f5c58d16e288f4c5d646e2cba) | feat(snapshots): print reading copies from any kept version, one per (version, target, options) | [bob-cli-z0.7](bob-cli-z0.7.md) | 2026-12-15 18:16:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.16][1] | Collect closing-note measurements and verification for the finish budget table | 2 |
| read-by | [agent:bob-cli-z0.2][2] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.7][3] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z0.8][4] | See how sibling phases recorded budgets and closing notes | 2 |
| read-by | [agent:bob-cli-z0.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.8/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->

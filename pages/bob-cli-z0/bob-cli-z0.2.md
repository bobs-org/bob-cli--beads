# Bead: bob-cli-z0.2 — Shared write-once version store with a legacy prose union reader

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.2` · **Size:** medium
**Created:** 2026-12-15 10:32:48 EST · **Closed:** 2026-12-15 11:50:42 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

snapshot_store: extract publish, lock, verify, damage, doctor, and Git-rule code from prose/snapshots.rs into one store module. Add the `.bob/snapshots/<route>.snap/` layout and manifest v2, and read legacy prose versions through one union reader. Prose output stays byte-identical.

## Notes

[2026-12-15T16:50:26Z · bob-cli-z0.2] HANDOFF for later phases: src/native/kept_versions/ is the store. Layout::{Prose,Notes}; NoteVersion::new(NoteVersionSpec, Vec<SourceFile>) freezes a source set (subject first, digest+id by scheme; album scheme reuses note_snapshot/album.rs edition_sources+edition_digest, story/embed files excluded from the composite); publish_notes(bob_dir,&NoteVersion) publishes write-once; read_all/read_store return KeptVersion (both layouts, damaged versions expose no bytes, `damage` says why); lock_subject/lock_reading take a Layout. The notes writer API carries cfg_attr(not(test), allow(dead_code)) until keep_command (z0.8) and snapshot_history (z0.6) call it: remove those attributes then. Doctor: kept_versions::append_doctor_rows replaces the prose one; prose unattached/ambiguous still come from prose::snapshots::unresolved; z0.6 should add notes-store subject resolution there. Notes Git-rule warnings appear only once .bob/snapshots/ exists. VaultGit (snapshot_write.rs) was deliberately left untouched for git_root_guard; keep_command must teach commit_version and its missing-rules check about Layout::Notes.

[2026-12-15T16:50:42Z · bob-cli-z0.2] snapshot_store done. New src/native/kept_versions/ (layout, manifest v1+v2, publish, lock, union reader, health) holds publish/lock/verify/damage/doctor/Git-rule code moved out of prose/snapshots.rs; prose keeps only derived history and thin Layout::Prose delegations, so snapshot_write.rs/recover.rs/create.rs are untouched. Added the .bob/snapshots/<route>.snap/<id>/ layout with schema 2 manifests (files[] path/sha256/bytes/role, attachments[], digest_scheme sha256|bob-album-edition-v1 via album.rs edition_sources/edition_digest, measure, subject_kind). Publish stages .tmp, fsyncs, reads every file back, rechecks per-file digests and recomputes the version digest by scheme, then renames; identical existing folder = success. Union reader returns legacy prose (subject file stored as original.md) and notes versions as one KeptVersion; any missing/changed file, digest or manifest mismatch marks the whole version damaged with no bytes. bob ref doctor now reports notes-store damaged versions with reasons, .tmp leftovers, and missing rules (once the store exists); prose rows unchanged. VERIFIED: goldens of bob prose snapshot/snapshots/diff/outline/list JSON+human, recover preview, saved-version and damaged retries, and prose doctor rows are byte-identical before/after (cmp, scratch vault, BOB_NOW fixed); live ~/bob `bob prose snapshots -f json` byte-identical, ~176ms vs ~184ms warm (debug). 19 new store unit tests (interrupted publish at every step for both layouts, read-back tamper, busy locks, album composite pinned by hand-computed hash, damage cases, nested/.snap-named/.tmp-named routes, forward-compatible kinds) plus note_walkers CLI test now proves every walker skips .bob/snapshots/ and .bob/prose-snapshots/. just check green (53 test binaries, 0 failures), just docs-gen no diff, just docs-check passed. Docs: vault-git-sync.md#note-snapshots, ref.md doctor rows. Budgets: no keep/list command yet in this phase; nothing to time beyond the history read above.

## Dependencies

- **Blocks:** [bob-cli-z0.6](bob-cli-z0.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md) | [bob-cli-z0.2](bob-cli-z0.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`855d292`](https://github.com/bobs-org/bob-cli/commit/855d292bd5d4a07bd71e5f29772b91eec0896637) | feat(snapshots): extract a shared write-once version store with a legacy prose union reader | [bob-cli-z0.2](bob-cli-z0.2.md) | 2026-12-15 11:51:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.16][1] | Extract exact timing figures for each phase from the untruncated notes | 2 |
| read-by | [agent:bob-cli-z0.2][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-z0.5][3] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.7][4] | Learn what earlier phases built for reading_copy | 1 |
| read-by | [agent:bob-cli-z0.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->

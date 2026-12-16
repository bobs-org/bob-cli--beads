# Bead: bob-cli-z0.11 — Exact-match vault-Git backfill with bob snapshots recover

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.11` · **Size:** medium
**Created:** 2026-12-15 10:32:49 EST · **Closed:** 2026-12-15 17:52:09 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

snapshot_recover: add `bob snapshots recover NOTE [-w]`, which keeps the text of text-not-kept reading copies only from exact per-file vault-Git matches. Albums use the per-member SHA list each reading's ref-sources source.md records, and a miss is never guessed.

## Notes

[2026-12-15T22:51:35Z · bob-cli-z0.11] Landed for later phases: `bob snapshots recover NOTE [-w] [-f json]` (src/native/snapshots/recover.rs) plus shared exact-blob search src/native/snapshots/git_blobs.rs (note_blobs = git log --follow, markdown_blobs = git log -m --raw new-side blobs, one cat-file --batch). Single notes match the reading source_note_sha256 against blobs at the path, following renames. Albums use the reading .bob/ref-sources/.../source.md bob-edition.sources[], need every recorded record exactly, and recompose bob-album-edition-v1. Any miss is a typed skip: no-digest, no-sources, members-not-found, sources-mismatch, not-in-git, no-vault-git, store-busy, not-kept. Recovered versions carry recovered:<commit> and captured = the reading capture time, and land in one guarded VaultGit commit "snapshots: recover <stem> (N versions)" via the new VaultGit::inspect_store(Layout::Notes). Prose delegates to prose::recover::recover_prose; bob prose snapshot -r output is byte-identical (its CLI tests pass unchanged). ReadingCopy gained source_markdown; readings::read_one is public in the crate. Catalog: Excluded (preview-first backfill).

[2026-12-15T22:51:42Z · bob-cli-z0.11] Budget/measurement (no recover budget defined): read-only previews on the live vault (release build, BOB_DIR=~/bob, no -w; verified no .bob/snapshots created) take about 1.2 s each, mostly git log over ~18k commits. sase_blog_zettel would recover 10 versions from 11 readings with 0 unmatched. The close track would recover 3 from 4 readings. sase_blog would recover 1, with 3 readings that record no source digest (no-sources). sase_blog_contents has nothing to recover. For finish (z0.16): the live vault still lacks the notes-store Git rules, so recover -w there would keep versions locally, warn with the missing .gitignore lines, and commit nothing. Run it only after ref_create_keeps lands the rules.

[2026-12-15T22:51:48Z · bob-cli-z0.11] PROPOSED FOLLOW-UP: Flaky lib test native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — corroborates the same PROPOSED FOLLOW-UP on bob-cli-z0.6 and bob-cli-z1.1 (no task bead yet). It failed twice in full-suite runs under just check load, passes alone 5/5, and passed in three later full runs (two cargo test --lib and the final just check, all green) on this same tree. Cause: the names lock is an fs2 flock; a subprocess spawned concurrently by another test inherits the fd until exec closes it, so the lock outlives drop(held) and the single Duration::ZERO retry at queued_names.rs:133 sees name_busy. Fix: retry with a short wait (e.g. 2 s) instead of Duration::ZERO.

[2026-12-15T22:51:55Z · bob-cli-z0.11] PROPOSED FOLLOW-UP: snapshots recover rebuilds album versions from the album note plus recorded member records only — the bob-album-edition-v1 composite covers only those sources, so a reading records no digest for story/embed files. A recovered album version therefore holds no story or embed files, even when vault Git had them at that commit. Consider recording per-file digests for story/embed sources in bob-edition so a future recover can include them exactly.

[2026-12-15T22:52:09Z · bob-cli-z0.11] Verified: just check exit 0 (lib 9987 passed, cli 5124 passed, lint, docs-check). tests/cli/snapshots_recover.rs (6 tests) covers: a single note following a rename with an exact match, every miss typed (not-in-git, no-digest), a manifest with recovered:<commit> and captured = reading time, the guarded commit subject and file list, list states, and an idempotent rerun; missing notes Git rules keep locally, name the line, and commit nothing; an album needing every recorded record (members-not-found, no-sources, track focus filter, member diff via show -F) with no guessing; prose recovering into the prose store; a nested vault reading no history and writing nothing; refused or unknown notes exiting 2. The prose snapshot -r CLI tests pass unchanged (output byte-identical). just docs-gen and docs-check are green; root help goldens are updated. Read-only live-vault previews match expectations (see notes). No epic symbols. The live -w run is left to finish (z0.16).

## Dependencies

- **Depends on:** [bob-cli-z0.1](bob-cli-z0.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.16](bob-cli-z0.16.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.6](bob-cli-z0.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.11/README.md) | [bob-cli-z0.11](bob-cli-z0.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d2f0984`](https://github.com/bobs-org/bob-cli/commit/d2f0984c6205aefa45fed1477a79bca19a006ece) | feat(snapshots): add bob snapshots recover for exact vault-Git backfill of reading copies | [bob-cli-z0.11](bob-cli-z0.11.md) | 2026-12-15 18:46:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.11][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z0.16][2] | Collect closing-note measurements and verification for the finish budget table | 2 |
| read-by | [agent:bob-cli-z0.2][3] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.8][4] | See how sibling phases recorded budgets and closing notes | 1 |
| read-by | [agent:bob-cli-z0.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.8/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->

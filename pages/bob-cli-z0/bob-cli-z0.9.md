# Bead: bob-cli-z0.9 — bob ref create keeps a version first for every eligible kind

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.9` · **Size:** small
**Created:** 2026-12-15 10:32:48 EST · **Closed:** 2026-12-15 23:34:04 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

ref_create_keeps: add the two vault Git rules for the new store. Per the ref_create_keeps decision, extend the prose keep-first hook in create.rs to every eligible kind, keeping exactly the source set the projection read; -o, -M, and -q are exempt.

## Notes

[2026-12-16T04:33:30Z · bob-cli-z0.9] BUDGETS: optimized build, `bob ref create NOTE -d` on live ~/bob (read-only, median of 3), new vs installed master: project bob_command_mode_improvements 1.27s vs 1.33s; 76-record album sase_blog_zettel 1.77s vs 1.93s; Close track 1.41s vs 1.40s. The keep reads nothing twice (it reuses the projection store), so the hook cost is within noise; a real keep adds one write-once publish of the source set (~218 KiB for the largest album).

[2026-12-16T04:33:41Z · bob-cli-z0.9] PROPOSED FOLLOW-UP: `bob ref create -f overwrite` on a same-day vault-note snapshot keeps no version — the keep-first hook (prose and every other kind) sits after the overwrite branch in create_vault_note_route_with_outcome, so an in-place replacement prints current text with no kept version; decide whether overwrite should keep first too (would change prose behavior, so it needs its own decision).

[2026-12-16T04:33:50Z · bob-cli-z0.9] PROPOSED FOLLOW-UP: Flaky lib test native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time failed once in full `just check` here (name_busy after drop) and passed isolated and in a full `cargo test --lib` rerun (10114 passed); same flake bob-cli-z0.6 already proposed — corroborating, not a new item.

[2026-12-16T04:34:04Z · bob-cli-z0.9] Vault Git rules: added `!/.bob/snapshots/**/*.json` to ~/bob/.gitignore and `.bob/snapshots/**/*.md -text` to ~/bob/.gitattributes beside the prose lines; verified with git check-ignore -v (manifest trackable, kept .md via !*.md, .write.lock and <id>.<pid>.tmp staging stay ignored) and git check-attr (text: unset); landed and pushed as vault commit 61ba34f18 `vault(athena): 2 files - .gitattributes, .gitignore`. ref_create_keeps=yes: create.rs keep-first hook now covers every eligible kind; non-prose kinds keep exactly the projection store content reads (new note_snapshot::printed_source_set, no second read; album family keeps the bundle incl. story note, record self-read normalized to member) through snapshots::keep_printed, which reuses keep.rs plan/publish/commit; already-kept when the latest version holds every file the print read with the same bytes and the print read every must-read file; -o, -q, -M (non-prose) and refused kinds exempt; prose path byte-identical. Prints `snapshot: kept|already kept|would keep vN (<dir>)`, warns and continues on failure. Tests: 8 unit tests (keep/printed/tests.rs) + 3 CLI tests (snapshots_keep.rs). Docs: highlights-create.md, snapshots.md (Keeping from bob ref create), vault-git-sync.md, ref create --help. just check: fmt+clippy pass, all targets pass except known queued_names flake (passes on rerun; see note); docs-gen + docs-check pass. Live dry runs on ~/bob show would-keep lines with no writes.

## Dependencies

- **Blocks:** [bob-cli-z0.16](bob-cli-z0.16.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.8](bob-cli-z0.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.9/README.md) | [bob-cli-z0.9](bob-cli-z0.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`02f9dc3`](https://github.com/bobs-org/bob-cli/commit/02f9dc3625b90c33de42eb025ec54a9ae4a52e7d) | feat(ref): keep a snapshot version before bob ref create prints any eligible note | [bob-cli-z0.9](bob-cli-z0.9.md) | 2026-12-15 23:35:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.13][1] | check sibling phase progress to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.16][2] | Collect closing-note measurements and verification for the finish budget table | 3 |
| read-by | [agent:bob-cli-z0.2][3] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.9][4] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z0.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.9/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->

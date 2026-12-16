# Bead: bob-cli-z0.8 — bob snapshots keep

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.8` · **Size:** medium
**Created:** 2026-12-15 10:32:48 EST · **Closed:** 2026-12-15 21:54:33 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

keep_command: add `bob snapshots keep NOTE` with preview, -w, and the prose-snapshot option set plus -C and -U. It freezes, publishes, emits version_kept, commits through the guarded VaultGit, prints, returns the snapshot_write_v1 JSON with 0/1/2 exits, and ships the release-gating reliability tests.

## Notes

[2026-12-16T02:53:51Z · bob-cli-z0.8] PROPOSED FOLLOW-UP: bob snapshots keep sase_blog -m -w is 339 ms p95 against the 250 ms single-note budget — release, fresh scratch store, 40 real keeps. About 180 ms is projection: the parent-crumb readable-title path (transclusion.rs ~1545) runs project_obsidian_syntax_as over the whole parent just for its title, which is the z0.4 follow-up (title-only scan of frontmatter title then first H1, keeping its readable-text rules). About 100 ms is the guarded VaultGit commit, which spawns rev-parse twice, add, diff --cached, a pathspec commit (--only, about 50 ms on an 8k-file index), rev-parse HEAD, hostname 4 times, and a bash ssh-agent env source. Caching host_name and folding the rev-parse calls would trim about 20 ms. Plain and prose notes already pass (12qs 122 ms, sase_blog_contents 118 ms p95).

[2026-12-16T02:54:03Z · bob-cli-z0.8] PROPOSED FOLLOW-UP: history::for_subject reads and SHA-verifies every kept file of every subject (notes_groups -> kept_versions::read_store(Layout::Notes)) so renamed subjects still attach, which makes every keep/list grow with the whole store. Measured: keeping the 64-word 12qs note took 236 ms p50 in a scratch store holding about 80 sase_blog_zettel versions (76 files each), against 94 ms in an empty store. This also threatens the 150 ms vault-wide list budget as albums accumulate versions. Fix: group by manifest only (subject identity and digest) and verify files only for the requested subject, lazily, or keep a per-subject manifest index.

[2026-12-16T02:54:10Z · bob-cli-z0.8] PROPOSED FOLLOW-UP: The print path still rebuilds the vault basename index once per album record. SourceStore::vault_notes() builds a fresh VaultNotes/VaultLinkResolver per call, and outside a RequestScope each resolver walks the vault again (75 full walks for sase_blog_zettel). This phase scoped capture_source_set to one index per pass (album capture 2.1 s -> about 0.5 s), but reading_copy::print / bob ref create projection does not hold the scope, so album prints and the ref_create_keeps +500 ms budget still pay those walks. Fix: hold one RequestScope around plan_snapshot/print projection, or let SourceStore own one shared resolver index.

[2026-12-16T02:54:33Z · bob-cli-z0.8] Landed bob snapshots keep NOTE (src/native/snapshots/keep.rs). It previews without -w and supports -l, -m, -a, -C, -U, -P, -s, -e, and -f json. It refuses label-multiline, conflict-copy, not-eligible, note-not-found, stale-text, text-moving, album-invalid, store-busy, history-unreadable, snapshot-not-found, not-kept (with a bob snapshots recover hint), and snapshot-damaged. Flow: freeze the source set through capture_source_set with its two-read rule (prose notes freeze into the legacy prose store with the bob prose snapshot manifest); detect unchanged against the latest kept version; publish write-once under the subject lock; emit a version_kept stderr event in JSON mode; commit "snapshots: keep <stem> vN" through the guarded VaultGit (missing rule -> pending with the line named, nested vault -> not_git, parent repo untouched); then print the reading copy, or skip it with -m. JSON is snapshot_write_v1, and the capability is added to bob snapshots list. Exits: 0 ok, 1 print failed after a keep (retry with -s vN), 2 refused. Same-minute same-digest ids bump the capture minute. Tests: 12 unit tests (release gate: forced XeLaTeX failure, edit a record, -s v1 -w files the old record; unrelated-record edit reprints nothing; text-moving and unwritable archive fail closed; refusals write nothing; prose store) and 5 CLI tests (commit contents, missing rule, nested vault, prose, usage). Perf fixes for the album budget: lazy near-stem suggestions in resolve_content_target (computed only for links that stay missing; behavior identical, test added) and one RequestScope per capture pass (test pins 1 index build, 6 without). just check passes (16137 tests, 0 failed); just docs-gen and just docs-check pass; docs/snapshots.md "Keeping a version", vault-git-sync.md, and contracts updated. Budgets (release, p95 of 40): -m -w on a scratch Git copy of ~/bob, fresh store per subject: sase_blog_zettel 731 ms (budget 800; was 2276 before the fixes), 12qs 122 ms, sase_blog_contents (prose) 118 ms, sase_blog 339 ms (OVER 250; see follow-up). Read-only previews on ~/bob: sase_blog 216, sase_blog_contents 32, 12qs 34, album 554 ms. The live vault was never written: no .bob/snapshots and no keep commits. No epic symbols; three PROPOSED FOLLOW-UP notes recorded.

## Dependencies

- **Depends on:** [bob-cli-z0.1](bob-cli-z0.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.12](bob-cli-z0.12.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.3](bob-cli-z0.3.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.7](bob-cli-z0.7.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.9](bob-cli-z0.9.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.8/README.md) | [bob-cli-z0.8](bob-cli-z0.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c8a1ebc`](https://github.com/bobs-org/bob-cli/commit/c8a1ebc92af4f3b1cf88f562c1c289e39d7bfa23) | feat(snapshots): add bob snapshots keep to freeze, publish, commit, and print a note version | [bob-cli-z0.8](bob-cli-z0.8.md) | 2026-12-15 22:14:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.16][1] | Find final keep medians and live-rule changes for the budget table | 3 |
| read-by | [agent:bob-cli-z0.2][2] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.8][3] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-z0.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->

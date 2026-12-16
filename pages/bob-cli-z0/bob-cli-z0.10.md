# Bead: bob-cli-z0.10 — Kind-aware bob snapshots diff

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.10` · **Size:** medium
**Created:** 2026-12-15 10:32:49 EST · **Closed:** 2026-12-15 17:25:35 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

snapshot_diff: add `bob snapshots diff NOTE [FROM] [TO]`, using the prose engine for prose, a word diff for single-file notes, a labelled text diff for projects/areas, and a record-level diff for the album family. Track or record NOTE filters to its target. snapshot_diff_v1 JSON.

## Notes

[2026-12-15T22:24:59Z · bob-cli-z0.10] BUDGETS (release build, read-only against ~/bob, 7 runs each): `bob snapshots diff sase_blog_contents` (prose, v5 -> live) min 22 ms, typical 23-25 ms, same as `bob prose diff` (22-26 ms); `... v1 v5` min 33 ms; `... -f json` min 32 ms. The live prose output is byte-identical to `bob prose diff`. The album engine cannot be timed live yet: sase_blog_zettel has only text-not-kept rows until keep_command can keep it, and diff correctly exits 2 with version-not-found there.

[2026-12-15T22:25:07Z · bob-cli-z0.10] PROPOSED FOLLOW-UP: Time `bob snapshots diff sase_blog_zettel` on the live 76-record album once keep_command can keep it — record the record-level engine budget (two edition assemblies plus per-record word diffs) in the finish phase table.

[2026-12-15T22:25:15Z · bob-cli-z0.10] PROPOSED FOLLOW-UP: Drop the empty `~~~~` / `****` markers that prose diff render_runs prints for whitespace-only insert/delete runs (pre-existing; e.g. a trailing-newline change prints `here.~~~~****`). Shared by `bob prose diff` and `bob snapshots diff`, so fixing it changes prose diff human output; it was left alone here to keep prose byte-identical.

[2026-12-15T22:25:24Z · bob-cli-z0.10] PROPOSED FOLLOW-UP: `bob prose diff -s` silently ignores TO, while docs/prose.md says --stdin "cannot be combined with TO" (pre-existing mismatch). `bob snapshots diff` enforces the conflict with clap; prose diff could do the same.

[2026-12-15T22:25:35Z · bob-cli-z0.10] Shipped `bob snapshots diff NOTE [FROM] [TO]` (read-only; FROM defaults to latest, TO to live; -b/-f/-h/-s, where -s conflicts with TO and works for single-file subjects only) with snapshot_diff_v1 JSON. The capability is added to `snapshots list`. Engines: prose reuses the bob prose diff section engine, with human output byte-identical (verified by a CLI test and on the live sase_blog_contents); words for ordinary, notebook, and standalone record notes (headings unnumbered, frontmatter as a Properties section); a labelled line diff for projects and areas ("Text diff · archived tasks appear as removed"); records for the album family (path+sha pairing matching history member_changes, TO edition order, removed last, edited records and the album note expanded into word diffs). A track or record NOTE filters to target_sources on both sides. Embeds and the story note are compared by path. Damaged and text-not-kept rows are refused with text-unavailable. Wired into the catalog row, completion kinds, the Vault help group, and docs/snapshots.md "Comparing versions" plus JSON, with a cross-link in docs/prose.md. Verified: 7 new unit tests (every engine, scoping, refusals, stdin) and 2 new CLI tests; just docs-gen; just docs-check passed; just check exit 0. Budgets and follow-ups are in the notes.

## Dependencies

- **Blocks:** [bob-cli-z0.15](bob-cli-z0.15.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.6](bob-cli-z0.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.10/README.md) | [bob-cli-z0.10](bob-cli-z0.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4e446ee`](https://github.com/bobs-org/bob-cli/commit/4e446ee20764b9967a9afac32b604f9e6c3bf610) | feat(snapshots): add kind-aware bob snapshots diff with snapshot\_diff\_v1 JSON | [bob-cli-z0.10](bob-cli-z0.10.md) | 2026-12-15 17:26:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.10][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z0.15][2] | Sibling phase notes: what SnapshotService, cabinet, sheet, and diff provide, to build version_sheet on top | 1 |
| read-by | [agent:bob-cli-z0.16][3] | Collect closing-note measurements and verification for the finish budget table | 2 |
| read-by | [agent:bob-cli-z0.2][4] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.15/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->

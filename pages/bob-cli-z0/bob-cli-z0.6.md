# Bead: bob-cli-z0.6 — Eligibility, derived history, and the read-only bob snapshots commands

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.6` · **Size:** medium
**Created:** 2026-12-15 10:32:48 EST · **Closed:** 2026-12-15 15:49:17 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

snapshot_history: add eligibility with teaching refusals and derived per-subject history (versions, reading copies joined by digest and target, text-not-kept rows, kind measures, per-target change). Add `bob snapshots`, `list`, `show`, and `check` with the snapshots_v1 JSON, plus docs/snapshots.md.

## Notes

[2026-12-15T20:48:34Z · bob-cli-z0.6] PROPOSED FOLLOW-UP: Flaky test native::highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — fails in full `just check` runs (2 of 3 here) but passes isolated (3/3) and in full `cargo test --lib` reruns (2/2) on the unchanged tree. Likely cause: the names lock is an fs2 flock, and a concurrently forked test child briefly inherits the fd, so the lock outlives drop(held) and the Duration::ZERO re-lock sees name_busy. Introduced with 5b33adc46; not touched by this phase.

[2026-12-15T20:48:40Z · bob-cli-z0.6] PROPOSED FOLLOW-UP: reading_copy phase (bob-cli-z0.7) must write `source.source_note_options` (sorted list) in each .bob/ref-sources/<type>/<name>--hash/code.json — the history reader already reads it into readings[].options (empty = defaults) and the duplicate key (version, target, options) depends on it.

[2026-12-15T20:48:46Z · bob-cli-z0.6] PROPOSED FOLLOW-UP: keep_command and snapshot_diff phases must append `snapshot_write_v1` / `snapshot_diff_v1` to `crate::native::snapshots::CAPABILITIES` (src/native/snapshots/mod.rs); list JSON advertises only `snapshots_v1` today, and docs/snapshots.md says the others join when their commands ship.

[2026-12-15T20:48:52Z · bob-cli-z0.6] PROPOSED FOLLOW-UP: Per-target measures — versions and live drift report the subject measure (an album counts all records even for a track or record target); the plan eligibility table wants records-in-the-track for Track and words for Record on the filtered Track/Record Card. Add a per-target measure to live.targets (cheap from the target scope) before the cabinet phase needs it.

[2026-12-15T20:48:58Z · bob-cli-z0.6] PROPOSED FOLLOW-UP: `bob snapshots show` VERSION completion (Kind::SnapshotVersion) lists latest plus every version id/ordinal vault-wide via history::all, not scoped to the NOTE already on the line; completion has no prior-slot context today.

[2026-12-15T20:49:04Z · bob-cli-z0.6] PROPOSED FOLLOW-UP: Vault-wide list computes live drift for every subject; with one kept 76-record album it is p95 129 ms vs the 150 ms budget. Several kept albums would cross it — consider skipping per-target drift on the bare list (cards call list NOTE) or sharing one SourceStore across subjects.

[2026-12-15T20:49:17Z · bob-cli-z0.6] Implemented eligibility (all eight kinds; reference/daily/period/bank/root/mail refused with exit 2 not-eligible and the exact teaching messages), derived per-subject history (union reader, reading copies joined by digest + target in family, renames via created stamp, copies never take history, text-not-kept rows, pending queued/elsewhere, live reading status), shared measures (Prose Card words, album records, Project Card open tasks via a new projects::open_task_count), album member changes, live drift overall and per target, and read-only bob snapshots / list [NOTE] / show NOTE VERSION [-F] / check with snapshots_v1 JSON; catalog rows, completion kinds, Vault help placement, docs/snapshots.md, docs-gen. Verified: just check green except the pre-existing queued_names flake (full cargo test --lib passes 2/2 on rerun; follow-up noted); just docs-check passes; bob snapshots list sase_blog_contents matches bob prose snapshots (5/5 rows); bob prose snapshots outputs byte-identical to the installed bob on ~/bob. Budgets (release, read-only on ~/bob, p95 of 40 runs): vault-wide bob snapshots list -f json 91 ms (<=150); list sase_blog_zettel -f json 24 ms. With 2 kept sase_blog_zettel versions + live edits in a scratch copy of the vault Markdown: list sase_blog_zettel[/tracks/section/close] -f json with live drift 71 ms (<=200), vault-wide 129 ms (<=150). Drift reads kept files + a registry-free live album edition instead of re-running the print projection (that was 2.2 s).

## Dependencies

- **Blocks:** [bob-cli-z0.10](bob-cli-z0.10.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.11](bob-cli-z0.11.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.2](bob-cli-z0.2.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.5](bob-cli-z0.5.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.7](bob-cli-z0.7.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.6/README.md) | [bob-cli-z0.6](bob-cli-z0.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6a4dbb6`](https://github.com/bobs-org/bob-cli/commit/6a4dbb6764055ba8fd9a5375ae19737d487da157) | feat(snapshots): add eligibility, derived history, live drift, and read-only bob snapshots list/show/check | [bob-cli-z0.6](bob-cli-z0.6.md) | 2026-12-15 15:50:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.16][1] | Collect closing-note measurements and verification for the finish budget table | 2 |
| read-by | [agent:bob-cli-z0.2][2] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.6][3] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z0.7][4] | Learn what earlier phases built for reading_copy | 2 |
| read-by | [agent:bob-cli-z0.8][5] | See how sibling phases recorded budgets and closing notes | 1 |
| read-by | [agent:bob-cli-z0.9][6] | See how the earlier phase recorded the known queued_names flake | 1 |
| read-by | [agent:bob-cli-z0.land][7] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.8/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.9/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->

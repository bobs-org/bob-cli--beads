# Bead: bob-cli-10y.1 — Bank flag grammar, read-time task resolution, and import guard

[Bead Pages](../README.md) / [bob-cli-10y](README.md) / bob-cli-10y.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9s.plan.md) · **Assignee:** `bob-cli-10y.1` · **Size:** medium
**Created:** 2026-12-18 20:44:19 EST · **Closed:** 2026-12-18 22:54:45 EST
**Plan:** [202612/flagged\_bank\_row\_groups.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/flagged_bank_row_groups.md)

## Description

cli-read-and-import-guard: exclude block and flag links from import learning, parse |⚑ links, resolve flag task status boundedly, add flag_tasks JSON, list -F, report navigation.flagged, and check lints.

## Notes

[2026-12-19T03:54:45Z · bob-cli-10y.1] Read-side flag grammar, resolution, and import guard landed. Parsed |⚑ links into flag_links (links stay backwards-compatible; bare_flagged tracked separately); new flag_resolve.rs resolves distinct targets boundedly (direct <target>.md first incl. done/ archives, stem fallback only for slash-free misses) and classifies open/done/cancelled/missing with clean titles; BankRow carries bare_flagged + flag_tasks, flagged = bare OR open/missing; row_json adds flag_tasks[]; list -F filters active-flagged oldest-first; report adds navigation.flagged; print_list renders flagged/all with waiting==0 plus clear empty states; check emits bank_flagged (non-bare active) + bank_flag_task_missing; import filtered_learned drops #^ and |⚑ links. Verified: cargo fmt clean, full clippy gate 0 errors, full lib suite 10369 passed / 0 failed, incl. 7 new tests (grammar, open/done/cancelled/missing/archive resolution, list -F with waiting==0, report counts+navigation.flagged, check findings, import non-propagation).

## Dependencies

- **Blocks:** [bob-cli-10y.2](bob-cli-10y.2.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10y.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10y.1/README.md) | [bob-cli-10y.1](bob-cli-10y.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`16d9ad3`](https://github.com/bobs-org/bob-cli/commit/16d9ad3679c3619c9af341b143982eeb5c64310b) | feat(bank)!: read-side flagged task resolution with bounded status | [bob-cli-10y.1](bob-cli-10y.1.md) | 2026-12-18 22:56:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10y.1][1] | check notes for earlier work | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10y.1/README.md

<!-- sase:referenced-by:end -->

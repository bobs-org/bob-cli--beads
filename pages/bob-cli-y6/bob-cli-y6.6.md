# Bead: bob-cli-y6.6 — Rust lints, tidy repair, and additive JSON

[Bead Pages](../README.md) / [bob-cli-y6](README.md) / bob-cli-y6.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6r.plan.md) · **Assignee:** `bob-cli-y6.6` · **Size:** medium
**Created:** 2026-12-14 20:23:41 EST · **Closed:** 2026-12-14 23:26:45 EST
**Plan:** [202612/task\_birth\_close\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)

## Description

rust-instant-surfaces: add the companion lints, let `bob task tidy` repair companions on open lines only, expose optional `created_at`/`closed_at` JSON keys, and tie-break the closed picker by `closed_at`.

## Notes

[2026-12-15T04:26:18Z · bob-cli-y6.6] PROPOSED FOLLOW-UP: docs/reference/json-outputs.md sits at its 6000-word reference budget (~5997 after this phase) — the next JSON contract addition must trim the page or split a section, so plan for it before the writer phases add rows.

[2026-12-15T04:26:25Z · bob-cli-y6.6] PROPOSED FOLLOW-UP: Task-minute lints (task_time_*, closed_at_on_open_task) are Rust-only in bob freshness warnings — decide whether the bob-ledger-tools freshness lint surface should mirror them via the taskInstants twin (js-instant-readers phase) or stay Rust-only as docs/freshness.md now says.

[2026-12-15T04:26:31Z · bob-cli-y6.6] PROPOSED FOLLOW-UP: Bob Mac Capture could show the additive closed_at minute on closed (( and / picker rows (it decodes the key only if present today) — optional display polish once Rust close writers ship.

[2026-12-15T04:26:45Z · bob-cli-y6.6] Shipped rust-instant-surfaces. Lints: bob freshness list/seed warnings now report every task_instants issue (task_time_duplicate/malformed/misplaced/on_recurring, closed_at_on_open_task, task_time_mismatch) on any task, open or closed, with key-naming messages (tests/cli/freshness.rs). Tidy: repair_open_instants re-places misordered/misplaced/identical-duplicate companions and drops other invalid ones on OPEN #task lines only; closed lines never rewritten; repairs that cannot remove a field exactly (other key case, code-straddling, bracket in value) are skipped; content_preserved now verifies a rewritten line differs only in companions; tidy JSON adds counts.minutes_repaired and per-task minutes[] (unit + CLI apply/rerun tests). JSON: optional closed_at beside closed on wikilink_task -C rows, task_goto closed rows, caret-goto landing, capture-related matches, and projects list; optional created_at on freshness queue rows; all omitted when absent and only paired with the same-day date. Picker: closed_order_key tie-breaks same-day closes by closed_at desc, untimed after timed (dependency cache schema 1->2). Docs: task-instants.md Lints/Tidy repair/JSON/Rollout, freshness.md, task-requirements.md 3.4, capture.md, projects.md, json-outputs.md, regenerated CLI reference. Verified: cargo fmt --check, just lint, just test (all green), just docs-check passed.

## Dependencies

- **Depends on:** [bob-cli-y6.5](bob-cli-y6.5.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.6/README.md) | [bob-cli-y6.6](bob-cli-y6.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`644e50e`](https://github.com/bobs-org/bob-cli/commit/644e50ec877c549142ac31e923b4f51e6a2d980a) | feat(tasks): lint, tidy, and report task birth and close minutes | [bob-cli-y6.6](bob-cli-y6.6.md) | 2026-12-14 23:46:01 EST |
| bob-cli | [`ac58066`](https://github.com/bobs-org/bob-cli/commit/ac58066d92c037d840259c9c927a9511f845d5e8) | docs(glossary): regenerate the reference glossary from memory | [bob-cli-y6.6](bob-cli-y6.6.md) | 2026-12-14 23:49:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.6][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->

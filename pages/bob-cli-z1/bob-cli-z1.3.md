# Bead: bob-cli-z1.3 — Clean every Rust reader and add additive JSON

[Bead Pages](../README.md) / [bob-cli-z1](README.md) / bob-cli-z1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9f.plan.md) · **Assignee:** `bob-cli-z1.3` · **Size:** medium
**Created:** 2026-12-15 13:16:31 EST · **Closed:** 2026-12-15 17:08:36 EST
**Plan:** [202612/req\_birth\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md)

## Description

req-birth-readers: optional created_at on req JSON surfaces, semantic text on every title/digest/agenda/snapshot, human-card labels, and bob task tidy req repair.

## Notes

[2026-12-15T22:07:55Z · bob-cli-z1.3] Landed for later phases: ReqLineJson.created_at (preview block lines + idle agenda req objects), ReqNode::semantic_text()/created_at_wire(), task_reqs::req_semantic_text_of_rest(rest) for raw-line readers, req_instants::req_birth_label(minute, today)/req_birth_suffix (human "+ {label}" with the date-mark grammar + minutes rule) and repair_req_birth(line) -> {line, fix{code, action}}. ReqCloseNode/ReqCloseRow.text is now the semantic text (+ created_at); req_writes::find_pending_node and req_landing::req_line compare node.semantic_text() == row text exactly, and row keys still hash node.text through req_row_key. Capture dry-run diffs (block_diff text) stay raw bytes by design. Tidy repair interpretation: mirrors the task-line rule — misplaced, or same-minute duplicates, are re-placed; every other invalid req created_at (malformed, differing duplicates, with_created, with_closed_at, unplaceable misplaced) is DROPPED; only created_at bytes ever change (the created/closed_at beside it stays). Documented in docs/task-instants.md §Requirement readers and §Requirement repair.

[2026-12-15T22:08:02Z · bob-cli-z1.3] PROPOSED FOLLOW-UP: Mac Capture req birth badge — decode the additive req.created_at (agenda lines, block-diff rows, pull_in req rows) and show "+ {label}" beside req text; needs an exact-SHA macOS CI watch (plan follow-up list, OQ7). The Mac is already clean: every Rust text surface now peels the field.

[2026-12-15T22:08:10Z · bob-cli-z1.3] PROPOSED FOLLOW-UP: Flaky highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — third corroboration after bob-cli-z1.1 and bob-cli-z1.2 notes: failed in two consecutive full `cargo test --lib` runs on this tree (name_busy at queued_names.rs:134) and passed 3/3 in isolation; no task bead tracks it yet.

[2026-12-15T22:08:19Z · bob-cli-z1.3] PROPOSED FOLLOW-UP: Flaky capture_pomodoros_agenda::tests::september_shaped_vault_finishes_fast — a 250ms wall-clock assert failed once under full `just test` load (261ms) and passed in the next full lib run and 5/5 isolated (~70ms); its fixture has no requirements, so this phase did not touch its path. Consider a looser bound or a read-count assertion instead of wall time.

[2026-12-15T22:08:36Z · bob-cli-z1.3] Readers are clean and the JSON additions are additive: an optional created_at (YYYY-MM-DDTHH:MM, present only when the field is valid) on ReqLineJson (capture preview block lines and the idle agenda), on close-card/successor rows (pull_in req rows), on split candidates[].req, and on agents snapshot reqs. The semantic req text now drives close-card text, consequences and receipts, req_outcomes, agenda req rows (the [c] lead is kept), agent snapshots, and the nested-req refusal copy. Capture dry-run diffs keep the raw bytes. The human CLI cards (capture req card, task split list, agents requests --task) print a dim "+ {label}" using the date-mark grammar from BOB_NOW. bob task tidy now repairs req created_at on open owners only, with req_minutes JSON, the minutes_repaired count, and a content-preserved plus settled second pass. Docs updated: task-instants (Requirement readers/repair), task-requirements, capture, task-dependencies §12.25, task-split, agents, date-marks. Verified: cargo fmt --check; just lint exit 0; just docs-check passed; full just test 16037 passed with 2 failures, both load flakes recorded as PROPOSED FOLLOW-UP (queued_names, already known; agenda perf 261ms/250ms, passes isolated and on rerun). New unit tests: req_instants label + repair, agenda, close-card round trip, snapshot, split, tidy. New CLI tests: req_close JSON + human, agents requests detail, task_tidy req_minutes. No epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-z1.2](bob-cli-z1.2.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z1.5](bob-cli-z1.5.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z1.6](bob-cli-z1.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-z1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.3/README.md) | [bob-cli-z1.3](bob-cli-z1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1ca8a2f`](https://github.com/bobs-org/bob-cli/commit/1ca8a2f5e8c9495086bd1caad1642f6ad18508e1) | feat(reqs): show req birth minutes as additive JSON, clean every req text, and repair them in tidy | [bob-cli-z1.3](bob-cli-z1.3.md) | 2026-12-15 17:09:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z1.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-z1.5][2] | Check sibling phase notes and status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md

<!-- sase:referenced-by:end -->

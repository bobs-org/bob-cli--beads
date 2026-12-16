# Bead: bob-cli-z1.5 — Rust writers for capture and merge

[Bead Pages](../README.md) / [bob-cli-z1](README.md) / bob-cli-z1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9f.plan.md) · **Assignee:** `bob-cli-z1.5` · **Size:** medium
**Created:** 2026-12-15 13:16:31 EST · **Closed:** 2026-12-15 19:38:00 EST
**Plan:** [202612/req\_birth\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md)

## Description

req-birth-capture: gate inserted req roots in capture (both insert and same-line preview paths) and the merge's new req head, invert the plain-req test, bench the lane, and update capture docs.

## Notes

[2026-12-16T00:37:34Z · bob-cli-z1.5] PROPOSED FOLLOW-UP: flaky highlights_ref::queued_names::tests::one_stem_is_named_by_one_print_at_a_time — fails deterministically in the full parallel `cargo test --lib` run (name_busy after the first lock drops) and passes alone; already recorded on bob-cli-z1.1 and bob-cli-z0.6, untouched by this phase

[2026-12-16T00:37:40Z · bob-cli-z1.5] PROPOSED FOLLOW-UP: add a req lane to scripts/dev/bench_capture — it has no `@route+id [ ] text` / req-group dry-run lane, so this phase timed those drafts by hand (A/B below); a `dry-run-req` lane would keep decisions:capture-keystrokes-have-latency-budgets checks reproducible

[2026-12-16T00:37:46Z · bob-cli-z1.5] Landed for later phases: req_instants::OwnerReqGate::new(owner_line, minute, in_creation_session).stamp(block) gates a new depth-1 req block (head only, subtree kept) against the owner line; capture::sub_bullet::owner_born_in_draft is the shared creation-session test for notes and reqs; MergeContext gained target_born_in_gesture and its close_minute now also stamps the merge req head. Mac previews now show the raw [created_at::] on same-line req task_line and block lines (raw bytes by design; the Mac badge follow-up decodes req.created_at).

[2026-12-16T00:38:00Z · bob-cli-z1.5] Capture gates every inserted req root on an existing task with the draft clock (note-less @route+id groups, same-line @route+id [ ] text, existing-task link bullets) via req_instants::OwnerReqGate before insert_reqs (kept byte-pure); preview task_line/requirement rows/task_blocks read the same gated bytes. Creation session (task_was_created or draft-born ^prj), recurring owner, existing key, and exact owner birth minute stay plain; children never stamped. Task merge gates S new req head at the merge minute vs T birth (target_born_in_gesture for capture-created targets); copied reqs verbatim. Inverted the plain-req test (new-task plain vs existing-owner stamped root), added capture/tests/req_birth_gate.rs (birth minute, later minute subtree root-only, other day, unknown owner, recurring, existing key, same-line preview, draft-born ^prj verified by mutation, > merge, < merge-in) and merge unit tests; updated 21 CLI expectations to the new stamps. Docs: capture.md Requirement birth minutes + stamps table, task-instants witness row + rollout, task-merge fate table. Verified: cargo fmt --check, just lint (exit 0), just docs-check, cargo test --workspace all green except the pre-existing highlights_ref flake (follow-up noted). Bench A/B release before/after on ~/bob: dry-run-link p50 69.5->68.3ms, same-line req p50 91.9->91.2ms, req group p50 92.9->94.7ms (+1.9%, noise); lane cost O(1) per root.

## Dependencies

- **Depends on:** [bob-cli-z1.3](bob-cli-z1.3.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z1.4](bob-cli-z1.4.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-z1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md) | [bob-cli-z1.5](bob-cli-z1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3fe8332`](https://github.com/bobs-org/bob-cli/commit/3fe83329a306b25fdb249adb94c16d386b767097) | feat(capture): stamp requirement roots added to existing tasks and merge heads with their birth minute | [bob-cli-z1.5](bob-cli-z1.5.md) | 2026-12-15 20:04:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z1.5][1] | Need the phase scope and design file | 4 |
| read-by | [agent:bob-cli-z1.7][2] | Check whether z1.5 has landed to decide who writes the epic memory record | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.7/README.md

<!-- sase:referenced-by:end -->

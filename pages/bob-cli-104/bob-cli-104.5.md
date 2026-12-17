# Bead: bob-cli-104.5 — Stop bob periods brief from panicking on multi-byte Work Log leads

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.5` · **Size:** small
**Created:** 2026-12-16 09:14:42 EST · **Closed:** 2026-12-16 14:14:05 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

brief-char-boundary: replace the byte slices in periods/brief.rs dated_entry_text with stamp parsing that cannot split a char, and audit sibling byte slices (bob-cli-xe).

## Notes

[2026-12-16T18:40:17Z · bob-cli-104.5] bob-cli-xe — Verified the earlier fix 2dd84f06df339cb69460b763162222431479713d is already on master. Replayed both new CLI tests on its parent 004d8253419fe6cc008db0463d6742373bed1d56 with cargo test --test cli -- periods::brief_skips_invalid_work_log_stamps_and_keeps_dated_entries periods::list_ignores_unicode_filenames_that_are_not_periods --exact. Both exited 101. brief.rs:2113 reported “end byte index 4 is not a char boundary” inside the em dash of “the—italic lead”. calendar.rs:63 reported “start byte index 1 is not a char boundary” inside 📌 while periods list scanned 📌.md. The second panic is part of the requested sibling audit.

[2026-12-16T18:42:29Z · bob-cli-104.5] bob-cli-xe audit — On 1a8d7615 (includes 2dd84f06), the same two tests still failed. The earlier patch removed the brief panic but emitted three rows instead of two by accepting 2026-07-14 9:05. The filename panic remained. Applied decisions:task-log-entries-are-stamped-at-write with parse_task_log_stamp on the whole italic lead for both Work and Rotten logs, accepting legacy dates and minute stamps. No optional decision branch applies. Replaced PeriodId::parse byte suffix probing with rsplit_once and a case-insensitive extension comparison. Audited all periods/ string ranges. brief.rs alias/link scans, keeps markers and review_parts use delimiter offsets, inline_date uses get(..10), and description truncation uses chars. calendar path separators, draft list digits and links, note reflection and version extraction, migrate whitespace and quotes, migrate_intentions bullets and labels, and problems Markdown links and comments all use matched ASCII markers, trim lengths or char_indices. ensure/list/migrate/problems year stems and report daily stems use exact lengths with a required .md suffix. Other ranges are over vectors or line arrays. No other panic-prone authored-text slice found.

[2026-12-16T18:43:57Z · bob-cli-104.5] PROPOSED FOLLOW-UP: Regenerate docs/develop/decisions.md after the Task Card tags decision — just docs-check exits 1 at generated drift with “out of date: docs/develop/decisions.md (run just docs-gen)” on the patched tree and on a clean 1a8d76150e3b2c1ae0dc2b90e899039498e5c149 worktree. Output from assembly through failure is identical. Base commit 1a8d7615 added task-card-tags-toggle-catalog under bob-cli-106 without regenerating the page. No matching open task found. bob-cli-b6 was a different, closed decision and bob-cli-sc concerns the idle-agenda link.

[2026-12-16T18:52:32Z · bob-cli-104.5] bob-cli-xe passing evidence — On 1a8d7615 with the follow-up patch (stable git patch-id 664053a5035f9b0139e4dfdd6f8aa5d403f88808), cargo test --test cli -- periods::brief_skips_invalid_work_log_stamps_and_keeps_dated_entries periods::list_ignores_unicode_filenames_that_are_not_periods --exact passed 2/2. Separate CLI smoke runs with bob periods brief 2026-W29 -f json and -f md ignored 58 malformed leads (including Unicode at all 17 positions), rendered exactly the two expected entries “café” and “shipped 📌”, and left the input file unchanged. The original panic fix is 2dd84f06, and the host assigns the follow-up SHA after this turn. Find it with git log --fixed-strings --grep="fix(periods): validate log stamps and handle Unicode note names". No epic symbols remain.

[2026-12-16T19:10:04Z · bob-cli-104.5] PROPOSED FOLLOW-UP: Keep the task-cache flake with bob-cli-xo (already planned for bob-cli-104.10) — just check failed warm_task_facts_rehydrate_clock_and_dependency_state at src/native/dataview/tasks/index.rs:616, !second_dependent.is_blocked. The test alone passed 12/12 on each tree. With the documented RUST_TEST_THREADS=1 <lib test binary> vault_cache:: tasks::index:: reproduction, clean 1a8d7615 failed identically 3/20 and the patch failed identically 1/20. No new task needed.

[2026-12-16T19:12:42Z · bob-cli-104.5] PROPOSED FOLLOW-UP: Reconcile the capture tests with the separated leads and backslash alias change (2961f946) — just check on clean 1a8d7615 and this patch gives identical failures. In src/native/capture_language/tests/rewrite.rs:2422 and :2475, rewrite_draft_leaves_backslash_directive_alias_literal and rewrite_draft_leaves_item_start_backslash_literal see Some(ExpandSigilAlias) vs None. tests/cli/capture/complete_task_types.rs:680 editor_lead_wire_bytes_cover_the_worked_table gets null instead of the Fix lead. No matching task found.

[2026-12-16T19:12:48Z · bob-cli-104.5] PROPOSED FOLLOW-UP: Align task_status_hooks CLI sync fixtures with the approved mixed-line strike policy — same failures as bob-cli-104.4 note 2, reproduced by just check on both clean 1a8d7615 and this patch. In tests/cli/task_status_hooks/sync.rs, task_status_hooks_syncs_fixture_and_is_idempotent at :258 has 3 strikes vs 2 expected, task_status_hooks_prunes_duplicate_lines_before_dependency_sync at :1414 has 0 duplicate lines removed vs 1 expected. Include in the land review for bob-cli-xd, which already covers mixed-line retention.

[2026-12-16T19:14:05Z · bob-cli-104.5] Verified bob-cli-xe on 1a8d7615 plus patch 664053a5035f9b0139e4dfdd6f8aa5d403f88808. cargo test --lib --test cli -- periods:: periods_gap_time:: periods_update:: --test-threads=8 passed 111 unit and 66 CLI tests, including both regressions that exited 101 on 004d8253. Markdown and JSON smoke passed. git diff --check, fmt and clippy passed. No epic-symbol entries. just check on the patch (df25d76a42e5f00565c689e0ffca48b5) had 16308 passed, 6 failed. Five assertions matched clean 1a8d7615 (fa8650aee378ad182bb488f2ed6e9e52), and bob-cli-xo reproduced separately on clean base. just docs-check failed identically on clean base with generated decisions.md drift. Recorded all failures as PROPOSED FOLLOW-UP notes. Original task and epic left for the land agent.

## Dependencies

- **Depends on:** [bob-cli-104.4](bob-cli-104.4.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-104.6](bob-cli-104.6.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.5/README.md) | [bob-cli-104.5](bob-cli-104.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2dd84f0`](https://github.com/bobs-org/bob-cli/commit/2dd84f06df339cb69460b763162222431479713d) | fix(periods): parse brief entry stamps safely | [bob-cli-104.5](bob-cli-104.5.md) | 2026-12-16 13:16:17 EST |
| bob-cli | [`fe96412`](https://github.com/bobs-org/bob-cli/commit/fe964125388516ce9edf42498a0aaf803456cb08) | fix(periods): validate log stamps and handle Unicode note names | [bob-cli-104.5](bob-cli-104.5.md) | 2026-12-16 14:15:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.5][1] | Need the phase scope, notes, and design file before completing reserved work | 4 |
| read-by | [agent:bob-cli-104.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.land.md

<!-- sase:referenced-by:end -->

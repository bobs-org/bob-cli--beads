# Bead: bob-cli-3n.12.9 — Land task dependency link fixes: nav writer and mirror bugs, Reading-view chips, DP29, hooks test gaps, rollout

[Bead Pages](../README.md) / [bob-cli-3n.12](bob-cli-3n.12.md) / bob-cli-3n.12.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-3n.12.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-3n.12.land.md) · **Assignee:** `bob-cli-3n.12.9.land`
**Created:** 2026-10-03 01:27:48 EDT · **Closed:** 2026-10-03 05:03:54 EDT
**Plan:** [202610/task\_dep\_links\_landing\_fixes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/task_dep_links_landing_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/task_dep_links_landing_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/task_dep_links_landing_fixes.md

<!-- sase:links:end -->

## Description

Every gap the bob-cli-3n.12 landing audit confirmed is fixed and pinned by a test: nav writes the right ids and one undo step per gesture, the hand-edit mirror and stage match their design, Reading-view chips act on the right task, all five recognisers agree on every DP vector including DP29, the hooks DW/DP/Summary tests are real, and the fixed bob and plugins are installed across the fleet.

## Notes

[2026-10-03T06:50:03Z · bob-cli-3n.12.9.land] FOLLOW-UP TRIAGE (land agent): (1) bob-cli-3n.12.9.1 note #1 note_ready::scan_excludes_r3_and_r7_paths parallel flake -> semantic duplicate of bob-cli-2e (lib tests mutate process env with no shared lock; capture_complete with_env sets BOB_NOW which note_ready reads twice); recorded +1 on bob-cli-2e, no new task. (2) bob-cli-3n.12.9.2 note #2 completion::vault plugins_come_from_the_repo_checkout / task_sections_offer_exact_titles empty-stdout flake and (3) bob-cli-3n.12.9.4 note #2 completion::bash::bash_readline_inserts_what_bob_returned flake -> causally caused by in-progress epic bob-cli-3j (150 ms COMPLETE_DEADLINE_MS with no test override; fixed zpty sleeps); recorded one DISCOVERED ISSUE note on bob-cli-3j, no new task. None of the three is caused by this epic.

[2026-10-03T06:52:50Z · bob-cli-3n.12.9.land] LAND AUDIT (bob-cli-3n.12.9.land; bob-cli master 72964be, bob-plugins master 2bd875d). Read all 5 closed phases, every note, the plan, and the epic commits (bob-cli eb9d846, 72964be; bob-plugins e09b424, b168458, 2bd875d). INTEGRATION: nothing landed in bob-cli or bob-plugins after the epic started except its own commits, so there is nothing to integrate; the bob-cli-3n.12.9.3 'uncommitted changes' note was resolved by 2bd875d (bob-plugins tree clean). No --epic-symbol entries. Suites green: just all (fmt+clippy clean; the only lib failure was the bob-cli-2e flake, which passed alone and on a --no-fail-fast rerun: 1561 lib + 869 cli + integration bins), npm test 1357/1357, npm run validate 6/6. CONFIRMED DONE: DP29 contract + Rust DP24-DP30 rows; DP29 regex/refusals on most nav paths; kept-link id lookup; pendingTargetLine one transaction; counted add one transaction; dead scheduleDependencyHandEditMirror removed; cycle tooltip descriptions; lookup index via freshnessEnsureMemo; visible-ranges and nested-li chip tests real; cycler/bip malformed vs not-a-line guards; DW1/DW2 engine tests; Summary/Dependencies CLI assertions; task-status-hooks JSON example; vault_relative_link_target narrowed; ReconcileWorker per-note line views once. REMAINING (confirmed in source/probes; planned as child epic with parent_bead bob-cli-3n.12.9): nav regressions -- needsDependencyRecoverySnapshot skips field-only clears (Pomodoro-linked [?] recovers to [ ] not [*]), hand-edit clear reads the whole vault every time, applyVaultCountedDependencyRef refuses target-not-found on unloaded cross-note links, removeCountedDependency still per-source partial writes, blockquote notice missing on counted/single Ctrl+D, no DP30 row in nav; mirror owner mapped to current doc but looked up in baseline (wrong task when a line is inserted above in the burst); stage 'waits on 0' for no-block-id or scheduled-only Blocked tasks; cross-note batch/counted vault/commitVaultRefs stale paths not routed through refuseDependencyStale; several plan-required tests missing or passing on pre-fix code. ledger-tools rejects DP30 (extra 'Work Log anywhere above' rule, also an unbounded O(n) scan per candidate); Reading view hides actions on identical lines instead of acting on the right row; cycler/bip tables lack DP19/DP20 rows; prose-only Depends-On line unguarded in cycler (no vector). Hooks: label-only line with adoptable field is re-adopted instead of R9 delete (predates the epic, 043d9c5, but the DW5 test sidestepped it); reconcile.rs 1531 and dependency_lines.rs 1580 lines; DW3/DW6 comments overstate coverage. Rollout: real-vault dry-run never ran (20261003.md missing); MacBook unreachable.

[2026-10-03T09:03:54Z · bob-cli-3n.12.9.6.land--2] ANCESTOR RECHECK (closeout plan Step 7). All descendants closed: 5 phases plus child epic bob-cli-3n.12.9.6 (closed this turn). Every REMAINING item from the land audit (note #2) is done: the nav/mirror/stage/DP30/Reading/R9 gaps shipped in bob-plugins 5d6e769 (nav 1.64.0) and bob-cli 6192017; rollout verified live on athena and apollo (both 6192017/5d6e769, nav 1.64.0, 0 drift); MacBook unreachable and real-vault dry run refused (no 20261003.md) are recorded leftovers for Bryan, per plan. Suites green on these exact commits per the epic record (npm test 1388/1388, validate 6/6, just all ALL CHECKS PASSED); working tree clean, no drift since the child landed (HEAD == child commits in both repos). epic-symbols: none. Flake follow-ups already triaged to bob-cli-2e; deferred beads out of scope per plan.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-87.7--1][1] | Need prior flake citation for bash_readline test | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-87.7.md

<!-- sase:referenced-by:end -->

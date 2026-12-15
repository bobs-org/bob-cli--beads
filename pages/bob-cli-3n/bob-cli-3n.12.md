# Bead: bob-cli-3n.12 — Finish task dependency links: fix the hooks reconcile, chips, nav writer, mirror, and stage defects found at landing

[Bead Pages](../README.md) / [bob-cli-3n](README.md) / bob-cli-3n.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-3n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-3n.land.md) · **Assignee:** `bob-cli-3n.12.land`
**Created:** 2026-10-02 23:24:08 EDT · **Closed:** 2026-10-03 05:04:17 EDT
**Plan:** [202610/task\_dep\_links\_fixes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/task_dep_links_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/task_dep_links_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/task_dep_links_fixes.md

<!-- sase:links:end -->

## Description

Every defect the bob-cli-3n landing found in the shipped Depends-On contract is fixed and pinned by a test: the hooks reconcile never corrupts notes, chips act on the right task, the nav writer works across notes, the hand-edit mirror works in the live editor, the stage matches its design, the legacy writers are gone, the docs and decision record are accurate, and the fixed bob and plugins are installed across the fleet.

## Notes

[2026-10-03T05:22:47Z · bob-cli-3n.12.land] DISCOVERED ISSUE: bob-navigation-hotkeys applyVaultCountedDependencyRef (main.js ~26309, walk order rewritten by bob-cli-3n.12.4 / 3ffa187) calls plugin.applyDependencyEdit once per counted source task in the SAME editor note, so one counted Depends on add/remove gesture takes N undo steps, and a mid-run refusal leaves the earlier sources written ('Updated k tasks; could not update ...'). Violates the epic's one-gesture-one-undo-step rule; folded into the landing's remaining-work child plan (plan all sources first, refuse before any write, commit once).

[2026-10-03T05:22:51Z · bob-cli-3n.12.land] LANDING FOLLOW-UP TRIAGE: (1) bob-cli-3n.12.3 PROPOSED FOLLOW-UP (nav reader accepts blockquoted Depends-On lines vs DP29 not-a-line) - NOT a separate task: still open at HEAD (nav main.js:270 regex accepts '>' prefixes; test-navigation-dependencies.cjs pins DP29 accept), caused by this epic's recogniser alignment, so it is remaining epic work in the child plan. (2) bob-cli-3n.12.5 #1 'none yet' - nothing to file. (3) bob-cli-3n.12.5 #2 and bob-cli-3n.12.7 #1 capture_pomodoros parallel flake - duplicate of bob-cli-2e; corroborated with sase bead +1 (now +7), no new task. (4) bob-cli-3n.12.8 MacBook unreachable - not a task; carried into the child plan's rollout phase (best effort, else left for Bryan). (5) Land-audit finding counted vault writer N undo steps / partial writes - DISCOVERED ISSUE on this epic, folded into the child plan.

[2026-10-03T05:25:55Z · bob-cli-3n.12.land] LANDING VERIFICATION (bob-cli-3n.12.land): all 8 phases closed; commits bob-cli 8d54b0e/b61727a/a069239/79e39af/3b04a06 and bob-plugins 3ffa187/330fc58/f78ffad/40e2e3a/0a7ee3d. No non-epic commits landed in either repo since the epic started (no integration drift). npm test 1331/1331, validate 6/6, cargo test --test cli dependency_lines 25/25. epic-symbols: none. athena vault at nav 1.59.0 / ledger-tools 1.20.0 / cycler 1.21.0 / bip 1.19.0; apollo left at bob-plugins 40e2e3a (nav 1.58.0, lt 1.19.0) because rollout ran before docs-memory-fix's 0a7ee3d. Audit CONFIRMED remaining epic work: nav planDependencyEdit kept-link field id taken by keptExisting index vs original-order parentFieldValues (wrong id written); setLocalTaskDependencyLink diffs pre-modified content so the same-note target ^id/[id::] write is dropped when line count is unchanged; counted vault add/remove is N transactions; readDependencyRecoveryVaultContents reads every vault note on every applyDependencyEdit incl. mirror passes; hand-edit clear path recovery is note-only; mirror baseline not from CM6 startState (first-edit last-child deletion touches the sibling); dead scheduleDependencyHandEditMirror; stage waits-on counts closed prereqs, cycle tooltip shows raw NUL keys, 3 stale paths refuse without reopen, plan-listed stage harness tests missing; nav reader accepts DP29 blockquote (3n.12.3 follow-up never settled); Reading-view chips lack owning-line rules and dependencyReadingLineFor picks the first matching line (x/+ can act on the wrong task); vacuous offscreen chip test; lookup index bypasses freshnessEnsureMemo; cycler/bip malformed handling inconsistent across DP15/16 vs 23/25/26; Rust dp_vectors lacks DP24-29 rows; hooks DW5 empty assertion remains, DW1/DW2 untested, DW3/DW6 hollow, no Summary-count test, wrong JSON example in docs/task-status-hooks.md, ReconcileWorker::new still copies every note per run with a false comment. Declined as not worth separate work: DR table driving only the field writer (CLI tests cover DR3 end to end), fields stripped from whole line rather than Tasks suffix (low risk, behaviour pinned by tests), #hide ^prj stamp unit-only (reconcile never stamps over an existing id). Planned as child epic plan sase_plan_task_dep_links_landing_fixes.md (parent_bead bob-cli-3n.12).

[2026-10-03T09:04:17Z · bob-cli-3n.12.9.6.land--2] ANCESTOR RECHECK (closeout plan Step 7). All descendants closed: 8 phases plus child epic bob-cli-3n.12.9 (closed this turn after its own child 3n.12.9.6 closed). Every REMAINING item from the land verification (note #3) was planned into the child chain and is now done: hooks R1-R10 correctness + docs, chips/recogniser alignment incl DP24-29 rows, nav writer/mirror/stage fixes, DP29/DP30/DP31 coverage, R9 label-only lines, contract 7.4, dead-branch removal. Items explicitly declined as not worth separate work (DR-table scope, whole-line field strip, #hide stamp unit-only) stand declined. Deferred features live on their own beads (3o,3p,3q,3r) and never block per plan. Suites green on HEAD commits (bob-cli 6192017, bob-plugins 5d6e769) per the epic record; tree clean, no drift (HEAD == landed child commits); epic-symbols none; no symvision recipe. Rollout: athena + apollo at 6192017/nav 1.64.0 with 0 drift (verified live); MacBook steps and real-vault dry run recorded for Bryan.

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-3n.12.2][1] | Need parent epic symbols and Justfile epic-symbol entries | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3n.12.2/README.md

<!-- sase:referenced-by:end -->

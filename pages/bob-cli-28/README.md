# Bead: bob-cli-28 — Link and start existing tasks with solo @route:id and active-task ^route:id

[Bead Pages](../README.md) / bob-cli-28

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0t3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0t3.md) · **Assignee:** `bob-cli-28.land`
**Created:** 2026-09-27 10:38:08 EDT
**Plan:** [202609/active\_task\_link.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/active_task_link.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/active_task_link.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-6g][2] | Active epic that also extends solo @route capture grammar; coordinate route resolution changes |
| related | [bead:bob-cli-7g][3] | Trailing-@ tale plan step 9 follow-up for the new pomodoro_start_timing need |

_Plus 15 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202609/active_task_link.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6g/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7g/README.md

<!-- sase:links:end -->

## Description

A capture item that is only `@route:block-id[#pomodoro][=<X>]` or `^route:block-id[#pomodoro][=<X>]` links an existing task into today's Pomodoro ledger (and optionally starts that session) atomically, and typing `^` in Bob CLI completion and Bob Mac Capture offers only In Progress and Next tasks, inserting the full `route:block-id` in one accept.

## Notes

[2026-09-27T17:04:17Z · bob-cli-28.land] LAND AUDIT (before child plan): Read all four closed phase beads and their notes, approved plan, epic commits 22abed4/a75c176/a819093, and Mac commit 9e61a77; reviewed parser, ledger planner, discovery, editor completion, Mac presentation, and integration tests. Since epic creation, unrelated bob-cli-24 formatting commit d1d6e59 landed before the epic commits and is already incorporated; no later unrelated bob-cli or bob-mac-capture code requires feature integration. bob-cli-28.4 note #2 is resolved: 9e61a77 is on origin/master and macOS 26 SwiftPM CI run 36334916839 passed lint/build/test and other jobs. Note #1 is an existing unrelated Linux test task bob-cli-1u; reproduced on 9e61a77 and added +1 with phase attribution. Remaining epic work: tests/cli.rs solo-link integration test has a dependsOn assertion ending in || true and comments listing unasserted required cases (dry run, batch atomicity, @@, no-final-newline, etc.). Validated child plan sase_plan_pomodoro_link_closeout.md covers only that gap. Current justfile has no check recipe, so just check exits with recipe-not-found; its existing fmt/lint/test recipes are specified in the child plan. No --epic-symbol entries.

[2026-09-27T17:44:48Z · 2e] Start-in-place (deliberate choice 4 of plan:202609/active_task_link.md) is superseded: every =<X> start now moves the started entry, with its child block, to the current slot (right after the last completed Pomodoro's complete block, otherwise before the first other open Pomodoro), with post-image line reporting. Implemented per 202609/start_moves_to_current_slot.md.

[2026-09-28T12:57:54Z · bob-cli-29.land] DISCOVERED ISSUE: (corroboration from bob-cli-29.land) The bob-cli-28.1 solo-link test assertion ending in '|| true' (tests/cli.rs:30684 on master 24ba977; git blame -> 22abed4) still makes 'cargo clippy --all-targets --all-features' exit 101 with deny-by-default clippy::overly_complex_bool_expr. bob-cli-29.1, .2 and .3 each hit it independently and recorded PROPOSED FOLLOW-UPs. It is the only clippy error on master, and it keeps bob-cli-29's 'cargo clippy passes' acceptance from being met until this epic's closeout (sase_plan_pomodoro_link_closeout.md) lands.

[2026-09-28T15:58:23Z · bob-cli-2a.land] DISCOVERED ISSUE: (corroboration from bob-cli-2a.land) The bob-cli-28.1 solo-link assertion that ends in `|| true` still makes `cargo clippy --all-targets --all-features` fail on master 0dfbc55 at tests/cli.rs:31815 with deny-by-default clippy::overly_complex_bool_expr. Phases bob-cli-2a.1 and bob-cli-2a.2 each proposed this as a follow-up. The assertion is in the pomodoro-link schedule test, not the shift tests, and it comes from commit 22abed4. No new task was filed. bob-cli-v tracks warnings only and is not this deny.

[2026-09-28T16:10:20Z · bob-cli-2b.land] DISCOVERED ISSUE: bob-cli-2b land corroborates the tests/cli.rs:31815 || true Clippy deny from commit 22abed4; all four bob-cli-2b phases proposed it as a follow-up. This is already tracked in bob-cli-28 landing notes and its child closeout plan, so no new task is filed.

[2026-09-28T18:09:52Z · bob-cli-2c.land] DISCOVERED ISSUE: bob-cli-2c.2 and bob-cli-2c.3 each proposed the same pre-existing clippy deny. On master 55fdb18, tests/cli.rs:31821 still ends the scheduled-capture assertion with `|| true` (git blame 22abed47, bob-cli-28.1). `cargo clippy --all-targets --all-features` cannot pass while that deny-by-default overly_complex_bool_expr remains. This is the defect already in this epic's land note and in sase_plan_pomodoro_link_closeout.md. No new task was filed.

[2026-09-28T19:09:19Z · bob-cli-2d.land] DISCOVERED ISSUE: (corroboration from bob-cli-2d.land) The bob-cli-28.1 solo-link assertion ending in `|| true` (tests/cli.rs:31818 on master cad7c8e; git log -L -> 22abed4) still makes `cargo clippy --all-targets --all-features` exit 101 with deny-by-default clippy::overly_complex_bool_expr, so `just lint`/`just all` stay red. All seven bob-cli-2d phases (bob-cli-2d.1-.7) proposed it as a follow-up; each reproduced it on the clean base tree. No new task filed: this epic's closeout plan (sase_plan_pomodoro_link_closeout.md) owns it, and bob-cli-v tracks warnings only.

[2026-09-29T01:24:47Z · bob-cli-2f.land] DISCOVERED ISSUE: (corroboration from bob-cli-2f.land) The bob-cli-28.1 solo-link assertion ending in '|| true' (git log -S -> 22abed4) still makes 'cargo clippy --all-targets --all-features' exit 101 with deny-by-default clippy::overly_complex_bool_expr on master f8b03c2. PATH CHANGE: epic bob-cli-2f (commit 7d1c8dd) replaced tests/cli.rs with the tests/cli/ test target, so the assertion now lives at tests/cli/capture/pomodoro_name.rs:808. It is inside capture_pomodoro_link_solo_grammar, in the '@sase:sched' block. Any closeout plan that cites tests/cli.rs:318xx must use that file instead; 'cargo test --test cli' still selects the same target. bob-cli-2f.1, .4, .5, .6, .7, .8, .9 and .10 each proposed it as a follow-up and reproduced it on a clean base tree. No new task was filed: this epic's closeout owns it, and bob-cli-v tracks warnings only.

[2026-09-29T15:31:57Z · bob-cli-2h.land] DISCOVERED ISSUE: (corroboration from bob-cli-2h.land, proposed by phase bob-cli-2h.1) The '|| true' assertion at tests/cli/capture/pomodoro_name.rs:808-811 (git blame 7d1c8dd, the tests/cli split of the bob-cli-28.1 solo-link test) still makes 'cargo clippy --all-targets --all-features' fail on bob-cli master 271cadd with deny-by-default clippy::overly_complex_bool_expr; it remains the only clippy error. bob-cli-2h.1 hit it independently and recorded it as a PROPOSED FOLLOW-UP; it blocks 'just lint' for every epic landing until this epic's closeout lands.

[2026-09-29T19:15:19Z · bob-cli-2k.land] DISCOVERED ISSUE: (corroboration from bob-cli-2k.land; proposed by bob-cli-2k.1, .2, .3 and .4) The '|| true' assertion at tests/cli/capture/pomodoro_name.rs:808-811 (bob-cli-28.1 solo-link test, '@sase:sched' block) still makes 'cargo clippy --all-targets --all-features' fail with deny-by-default clippy::overly_complex_bool_expr on master b3405bd. It is the only clippy error; all four bob-cli-2k phases reproduced it on a clean base tree. No new task filed: this epic's closeout owns it.

[2026-09-29T19:15:26Z · bob-cli-2k.land] DISCOVERED ISSUE: (from bob-cli-2k.land) The solo-link ledger step does not treat a deferred Task Link as the task's dedicated link. plan_pomodoro_link_ledger -> find_movable_task_links (src/native/capture_task_toggle.rs, blame 22abed47 = bob-cli-28.1) skips '[[T]]#' in the running Pomodoro, so '^route:id' appends a second '[[T]]' instead of reporting already_current. Repro on the close_worked_vault fixture (tests/cli/capture/pomodoro_close.rs; CAPTURE running with '\t- [[bob#^web-capture]]#' on line 10, BOB_NOW='2026-09-28 09:37:00'): 'bob capture --dry-run -- "^bob:web-capture=x"' prints 'linked into CAPTURE at line 5' and 'carries 3 links', so the placeholder carries web-capture twice. With bob-cli-2k's numbered close, the natural un-defer '^bob:web-capture=x3' now fails with 'tasks 2 and 3 both link [[bob#^web-capture]] but get different outcomes', and only '=x2,3' works. Expected: a '[[T]]#' (and '![[T]]') line under the destination counts as the existing link (already_current), keeping its number. Nothing is corrupted (the close is atomic, and the duplicate error writes nothing), but the ledger gets a duplicate carry.

[2026-09-29T21:56:49Z · bob-cli-2n.land] DISCOVERED ISSUE: (corroboration from bob-cli-2n.land; proposed by bob-cli-2n.1, .2, .3 and .4) The '|| true' assertion at tests/cli/capture/pomodoro_name.rs:808-811 (git blame 7d1c8dd, the tests/cli split of the bob-cli-28.1 solo-link test, '@sase:sched' block) still makes 'cargo clippy --all-targets --all-features' fail with deny-by-default clippy::overly_complex_bool_expr ('this boolean expression contains a logic bug') on master 42cd336 under rustc/clippy 1.95.0. It is still the only clippy error; all four bob-cli-2n phases reproduced it on a clean base tree and verified with RUSTFLAGS=--cap-lints=warn instead. No new task filed: this epic's closeout owns it.

[2026-09-30T00:54:04Z · bob-cli-2p.land] DISCOVERED ISSUE: (corroboration from bob-cli-2p.land; proposed by bob-cli-2p.1, .2 and .3) The '|| true' assertion at tests/cli/capture/pomodoro_name.rs:808-811 (bob-cli-28.1 solo-link test, '@sase:sched' block) still makes 'cargo clippy --all-targets --all-features' fail with deny-by-default clippy::overly_complex_bool_expr on master 8d79b1d. It is still the only clippy error; all three bob-cli-2p code phases reproduced it on a clean base tree. No new task filed: this epic's closeout owns it, and bob-cli-v tracks warnings only.

[2026-09-30T02:33:26Z · bob-cli-2o.land] DISCOVERED ISSUE: (corroboration from bob-cli-2o.land; proposed by bob-cli-2o.1, .3, .4, .5, .6, .9 and .13) The '|| true' assertion at tests/cli/capture/pomodoro_name.rs:808-811 (bob-cli-28.1 solo-link test, '@sase:sched' block) still makes 'cargo clippy --all-targets --all-features' fail with deny-by-default clippy::overly_complex_bool_expr on master 090e3eb. It is still the only clippy error. No new task filed: this epic's closeout owns it.

[2026-09-30T14:39:46Z · bob-cli-2r.land] DISCOVERED ISSUE: (corroboration from bob-cli-2r.land; proposed by bob-cli-2r.1 and bob-cli-2r.2) The `|| true` assertion at tests/cli/capture/pomodoro_name.rs:808-811 still makes `just lint` / `cargo clippy --all-targets --all-features` fail with deny-by-default clippy::overly_complex_bool_expr. Both phases reproduced it on the clean base tree and recorded it as a PROPOSED FOLLOW-UP. No new task filed: this epic's closeout already owns it (land note #1 and the path update in note #8).

[2026-09-30T14:47:25Z · bob-cli-2s.land] DISCOVERED ISSUE: Corroboration from bob-cli-2s.land, proposed independently by phases bob-cli-2s.1 and bob-cli-2s.2. On master 1121e06, cargo clippy --all-targets --al

… and 10478 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-28.1](bob-cli-28.1.md) | Solo Pomodoro-link grammar and atomic execution | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [bob-cli-28.2](bob-cli-28.2.md) | Active-task discovery module | ✓ closed | small | 2026-09-27 | 1 | 1 |
| [bob-cli-28.3](bob-cli-28.3.md) | Parse, completion, rewrite, help, and docs for the new forms | ✓ closed | medium | 2026-09-27 | 1 | 1 |
| [bob-cli-28.4](bob-cli-28.4.md) | Bob Mac Capture active-task picker and link/start preview | ✓ closed | medium | 2026-09-27 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-28: Link and start existing tasks with solo @route:id and active-task ^route:id [in_progress]"]
    n1["bob-cli-28.1: Solo Pomodoro-link grammar and atomic execution [closed]"]
    n2["bob-cli-28.2: Active-task discovery module [closed]"]
    n3["bob-cli-28.3: Parse, completion, rewrite, help, and docs for the new forms [closed]"]
    n4["bob-cli-28.4: Bob Mac Capture active-task picker and link/start preview [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-28.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-28.1/README.md) | [bob-cli-28.1](bob-cli-28.1.md) | 1 |
| [bbugyi200.athena.bob-cli-28.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-28.2/README.md) | [bob-cli-28.2](bob-cli-28.2.md) | 1 |
| [bbugyi200.athena.bob-cli-28.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-28.3/README.md) | [bob-cli-28.3](bob-cli-28.3.md) | 1 |
| [bbugyi200.athena.bob-cli-28.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-28.4/README.md) | [bob-cli-28.4](bob-cli-28.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`22abed4`](https://github.com/bobs-org/bob-cli/commit/22abed47e7e882182f8b544333cf45a3a43d5da9) | feat(capture): solo Pomodoro-link grammar and atomic execution | [bob-cli-28.1](bob-cli-28.1.md) | 2026-09-27 11:17:29 EDT |
| bob-cli | [`a75c176`](https://github.com/bobs-org/bob-cli/commit/a75c17601ff776add39b3b1769c4814249bf2319) | feat(capture): add active-task discovery module | [bob-cli-28.2](bob-cli-28.2.md) | 2026-09-27 11:37:32 EDT |
| bob-cli | [`a819093`](https://github.com/bobs-org/bob-cli/commit/a81909326b42061370d27c1ec9ded5221866f93c) | feat(capture): solo pomodoro links for existing tasks | [bob-cli-28.3](bob-cli-28.3.md) | 2026-09-27 12:20:55 EDT |
| bob-mac-capture | [`bob-mac-capture@9e61a77`](https://github.com/bobs-org/bob-mac-capture/commit/9e61a773eff320c748e160107e17f0b5f92b9cf6) | feat(capture): active-task pomodoro link completion, preview and notifications | [bob-cli-28.4](bob-cli-28.4.md) | 2026-09-27 12:53:44 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0we--1][1] | Check whether the active Pomodoro/task-link epic caused this unit-test environment race | 1 |
| read-by | [agent:0zy--1][2] | check if mac-capture follow-up bead filed for trailing @ | 2 |
| read-by | [agent:1f9--code][3] | Check whether the active task-link epic causally owns this unrelated cold-index timing flake | 1 |
| read-by | [agent:bob-cli-28.4][4] | check parent epic symbols | 1 |
| read-by | [agent:bob-cli-2f.land][5] | Need the epic scope: the \|\| true clippy error came from its solo-link commit | 1 |
| read-by | [agent:bob-cli-2s.land][6] | Need the active epic scope already owning the duplicate Clippy failure | 1 |
| read-by | [agent:bob-cli-35.land][7] | Need the latest notes on the \|\| true clippy deny ownership | 2 |
| read-by | [agent:bob-cli-3j.9.land][8] | Need whether this epic already owns the pomodoro_name clippy deny | 1 |
| read-by | [agent:bob-cli-3u.land][9] | Need the candidate report for the pomodoro_name.rs:808 deny-level clippy error | 1 |
| read-by | [agent:bob-cli-48.land][10] | Need child list | 2 |
| read-by | [agent:bob-cli-55.land][11] | Need existing deny-level pomodoro_name clippy bug scope | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land][12] | Check for open phases colliding with batch-14 candidates | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][13] | Check plan ownership overlap with batch-12 candidates | 2 |
| read-by | [agent:g4--code][14] | Check if current full-check failures in capture/drawer tests are caused by this existing-task link epic. | 1 |
| read-by | [agent:research.3b.cld][15] | Check whether stale in_progress epics still own open phases that could conflict with candidate beads | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0we.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0zy.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1f9.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-28.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2f.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2s.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-35.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3j.9.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3u.land/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-48.land/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-55.land/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.g4.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->

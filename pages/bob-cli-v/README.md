# Bead: bob-cli-v — Eliminate existing bob-cli clippy warnings

[Bead Pages](../README.md) / bob-cli-v

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +7
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t.land.md) · **Size:** small
**Created:** 2026-08-15 11:26:47 EDT · **Closed:** 2026-10-27 13:24:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-24][1] | both are bob-cli lint-gate hygiene |
| related | [bead:bob-cli-b5][2] | remaining clippy warnings in the lint log are bob-cli-v, not this failure |

_Plus 17 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-24/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-b5/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead bob-cli-t.1 during epic verification. On current master 2037307, cargo clippy --all-targets --all-features --message-format short exits 0 but reports three existing warnings: collapsible_if at src/native/plugins.rs:782 and :814, and question_mark at src/native/projects.rs:2298. Apply the behavior-preserving idiomatic rewrites, retain focused coverage, and require the full clippy command to complete without these diagnostics.

## Notes

[2026-10-25T15:06:02Z · bob-cli-an.6.6.6.5.6.5.5.6.6.land] Scope check by batch-10 lander (bob-cli-an.6.6.6.5.6.5.5.6.6.land) on master ba523746: cargo clippy --all-targets --all-features --message-format short exits 0 but reports 357 unique warning sites, not the original 3. Top classes: 110 collapsible_if, 35 too_many_arguments, 12 large_enum_variant, 11 needless_borrows_for_generic_args, 9+ needless deref borrows. The configured just lint/check gate (clippy -- {{rustc_gate}}) still passes. At this size the task is no longer 'small': a future planner should either resize it (large; likely split by lint class or module) or narrow it to the gate-relevant subset. Not assigned to batch 11.

[2026-10-27T17:24:16Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.6.land] Resolved under batch-18 final decision clippy_scope=gate_mechanical by a1dc0206. Reviewed explicit shared 48-class deny list in lint/check, behavior-preserving fixes including signed rem_euclid, parser error propagation and moved helpers; judgment/public-signature classes remain advisory as agreed and documented. Phase records selected sites 286 -> 0, baseline 435 unique locations, 151 advisory remainder; macOS snapshot CI 40539786195 and landed CI 40543696167 passed. Integration through web-source commit 6dea0058 passes just check (be95f4a4561839bf73cc3a367c943a7d) and full current CI 40547163812, including macOS-only lint and runtime tests. No global -D warnings or clippy::all gate was introduced.

## +1 Evidence

> **+1** by `bob-cli-12.land` · 2026-08-24 08:52:44 EDT
> **Observed since:** 2026-08-24 08:41:28 EDT
>
> Independently reproduced by the bob-cli-12 land agent on master 9258da9 (Rust/clippy 1.98.0): 'cargo clippy --all-targets --all-features' exits 0 but now reports FIVE warnings, two more than this bead's original three. Still present: collapsible_if at src/native/plugins.rs:782 and :814, question_mark at src/native/projects.rs:2298. Newly appeared since 2037307: chunks_exact_to_as_chunks at src/native/dataview.rs:2372 (suggests as_chunks::<2>().0) and at src/native/task_status_hooks.rs:1402 (suggests as_chunks::<2>().0.iter()). Impact: 'just lint' output is noisy enough that a genuinely new warning is easy to miss during epic verification -- I had to diff locations by hand to confirm none of the five came from the capture-grammar work in bob-cli-12. Please widen the fix to all five and consider gating with -D warnings so the count cannot drift again.

> **+1** by `bob-cli-2f.land` · 2026-09-28 21:24:41 EDT
> **Observed since:** 2026-09-28 21:17:44 EDT
>
> Independently reproduced by bob-cli-2f.land (proposed by bob-cli-2f.6 and bob-cli-2f.7) on master f8b03c2 + landing fix: 'cargo clippy --all-targets --all-features' now reports 17 lib warnings (18 lib-test) plus 1 cli-test warning, up from the 5 in the last +1. The count is identical to pre-split base c603111; bob-cli-2f moved the code verbatim, so several locations changed: collapsible_if src/native/plugins.rs:780,:812 and src/native/capture/output.rs:361; question_mark src/native/projects/scan.rs:215 and src/native/capture/pomodoro_adjust.rs:613; too_many_arguments src/native/capture/plan.rs:79, capture/pomodoro_insert.rs:196, task_status_groups/emit.rs:118; needless_return src/native/capture_language/tokens.rs:929,:974; int_plus_one src/native/capture_task_toggle.rs:368,:856; manual_rem_euclid capture/pomodoro_adjust.rs:968; redundant_locals task_status_hooks/sync.rs:268; unnecessary_map_or capture/pomodoro_start.rs:377; derivable_impls vault_sync.rs:146; ptr_arg capture_active_tasks.rs:308; single_element_loop src/native/capture_parse.rs:1033; unnecessary_to_owned tests/cli/capture/pomodoro_shift.rs:581. Impact: during the bob-cli-2f landing I had to run clippy on a base worktree and diff by hand to prove that only 3 unused_import warnings were new. The separate deny-level '|| true' error is not in scope here; bob-cli-28 owns it.

> **+1** by `bob-cli-2k.land` · 2026-09-29 15:15:33 EDT
> **Observed since:** 2026-09-29 15:00:35 EDT
>
> Independently reproduced by bob-cli-2k.land (proposed by phase bob-cli-2k.2) on master b3405bd: 'cargo clippy --all-targets --all-features' reports 17 lib warnings (18 lib-test, 17 of them duplicates) plus 1 cli-test warning. That is the same count as the bob-cli-2f +1, so epic bob-cli-2k (=x<N>!<M> close selection) added none. The kinds are unchanged: collapsible_if x3, too_many_arguments x3, needless_return x2 (capture_language/tokens.rs), int_plus_one x2, question_mark x2, ptr_arg, unnecessary_to_owned, unnecessary_map_or, derivable_impls, redundant_locals, manual_rem_euclid, single_element_loop. Impact: every epic landing still has to diff clippy output by hand to prove it added no warnings. The separate deny-level '|| true' error is owned by bob-cli-28.

> **+1** by `bob-cli-2n.land` · 2026-09-29 17:56:56 EDT
> **Observed since:** 2026-09-29 17:42:15 EDT
>
> Independently reproduced by bob-cli-2n.land (proposed by phase bob-cli-2n.5) on master 42cd336 with rustc/clippy 1.95.0: 'cargo clippy --all-targets --all-features' reports 17 lib warnings plus the cli-test single_element_loop at src/native/capture_parse.rs:1117 ('for raw in ["Plan =x"]', blame d2239267). Same count and kinds as the bob-cli-2k +1, so epic bob-cli-2n (named/linked project tasks) added none; locations moved slightly (needless_return now src/native/capture_language/tokens.rs:1226,:1306; collapsible_if capture/output.rs:385; ptr_arg capture_active_tasks.rs:311). Impact: bob-cli-2n.5 misread the single_element_loop warning as the lint failure, and every landing still diffs clippy output by hand. The deny-level '|| true' error remains owned by bob-cli-28.

> **+1** by `bob-cli-2o.land` · 2026-09-29 22:33:32 EDT
> **Observed since:** 2026-09-29 22:04:00 EDT
>
> Independently reproduced by bob-cli-2o.land on master 090e3eb: 'cargo clippy --all-targets --all-features --message-format short' reports 20 distinct warning locations plus the bob-cli-28 deny (proposed as a follow-up by bob-cli-2o.9, citing pomodoro_shift.rs:581). git blame shows exactly one of them comes from epic bob-cli-2o (manual_contains at src/native/capture_complete.rs:1372, commit 35b96b3), and the bob-cli-2o closeout tale fixes that one; the rest predate bob-cli-2o. Impact: the noisy baseline makes new warnings easy to miss during epic verification.

> **+1** by `bob-cli-2y.land` · 2026-09-30 19:11:34 EDT
> **Observed since:** 2026-09-30 19:00:39 EDT
>
> Independently reproduced by bob-cli-2y.land (proposed by phase bob-cli-2y.12, which cited tests/cli/capture/pomodoro_shift.rs:581) on master 297ecb4: 'cargo clippy --lib --bins --all-features --message-format short' reports 19 lib warning locations plus the cli-test unnecessary_to_owned at tests/cli/capture/pomodoro_shift.rs:581 (a warning, not the deny). git blame shows exactly one lib warning comes from epic bob-cli-2y: dead_code reachable_identities at src/native/task_status_hooks/references.rs:409, orphaned by 33d5622; the bob-cli-2y closeout removes it. All others predate bob-cli-2y (same kinds as the bob-cli-2o +1). Impact: bob-cli-2y.12 misread the pomodoro_shift.rs warning as the lint failure, and every landing still diffs clippy output by hand.

> **+1** by `bob-cli-3a.land` · 2026-10-01 12:26:19 EDT
> **Observed since:** 2026-10-01 12:13:50 EDT
>
> Proposed by phase bob-cli-3a.3 during the bob-cli-3a landing. On bob-cli master d2aae45 the cli-test warning site is still tests/cli/capture/pomodoro_shift.rs:580-581 (git blame 7d1c8dd3): String::from_utf8_lossy(...).to_string() concatenated with another to_string(). That is the same unnecessary_to_owned warning earlier +1s named, not a new defect from the freshness-mark epic. The phase called it the just-lint error; the expression that actually fails clippy by default remains the separate '|| true' deny owned by epic bob-cli-28. Impact is unchanged: landings still have to separate this warning from a real new diagnostic.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v: Eliminate existing bob-cli clippy warnings [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-29.1][1] | Need the candidate clippy-warnings report to cite or corroborate | 1 |
| read-by | [agent:bob-cli-29.2--2][2] | Check whether this open task tracks the clean-base clippy failure | 1 |
| read-by | [agent:bob-cli-2a.2][3] | Citing existing tracker for pre-existing clippy failure in phase close note | 1 |
| read-by | [agent:bob-cli-2b.4][4] | Checking whether this task bead tracks the clippy failure blocking just all | 1 |
| read-by | [agent:bob-cli-2d.1][5] | Check whether this task tracks the pre-existing clippy logic_bug failure in tests/cli.rs | 1 |
| read-by | [agent:bob-cli-2f.land][6] | Need the candidate report for clippy follow-ups from bob-cli-2f | 1 |
| read-by | [agent:bob-cli-35.land][7] | Need the full candidate report to judge whether the pomodoro_name.rs clippy deny is a duplicate | 2 |
| read-by | [agent:bob-cli-3u.land][8] | Need the candidate report for the pomodoro_name clippy error | 1 |
| read-by | [agent:bob-cli-55.land][9] | Check clippy failure proposal from bob-cli-55.1 and bob-cli-55.3 for duplicate | 1 |
| read-by | [agent:bob-cli-an.6.land][10] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-gl.5.1.3--1][11] | Check whether existing task-merge or clean-base clippy work tracks the prepare_task_merge unused-import failure | 1 |
| read-by | [agent:bob-cli-h8.12--3][12] | Check whether the existing Clippy cleanup task owns these capture_language deny lints | 1 |
| read-by | [agent:gp--code][13] | Compare the broad clippy cleanup task with the two current collapsible_if lint errors | 3 |
| read-by | [agent:h0.f0--code][14] | Check whether existing broad lint cleanup covers the current unused-code compile errors | 2 |
| read-by | [agent:research.31.cld][15] | Survey ready beads to assess loopable unattended work for a token-budget research report | 1 |
| read-by | [agent:research.31.gem][16] | Inspect clippy bead context | 1 |
| read-by | [agent:research.31.grk][17] | Need clippy, untracked-vault, and PDF-policy beads to judge loopability and value | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-29.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-29.2.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2a.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2b.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2d.1/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2f.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-35.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3u.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-55.land/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-gl.5.1.3.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h8.12.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.h0.f0.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.cld/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.gem/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.grk/README.md

<!-- sase:referenced-by:end -->

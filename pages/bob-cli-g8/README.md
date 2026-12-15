# Bead: bob-cli-g8 — complete\_themes shell-completion test runs on the 150 ms production deadline and flakes under suite load

[Bead Pages](../README.md) / bob-cli-g8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +8
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fe.land` · **Size:** small
**Created:** 2026-11-02 14:04:13 EST · **Closed:** 2026-11-17 11:06:19 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-f2][1] | Same unpinned completion-deadline omission in the tests/cli/articles.rs helper; fix both the same way |
| related | [bead:bob-cli-gd][2] | Same unpinned completion-deadline omission in tests/cli/capture/complete_themes.rs |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f2/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gd/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/cli/capture/complete_themes.rs::configured_shell_describes_never_used_and_unconfigured_create`
- **Repro:** `just check (parallel cargo test --workspace); passes with cargo test --test cli capture::complete_themes`

Two independent observations during epic bob-cli-fe. bob-cli-fe.2 note #1 (around d712168f) saw it fail singly in full tests/cli runs and pass in isolation. bob-cli-fe.4 note #2 (around bb92fb1c) saw it fail once under parallel `just check`, missing "your type · never used", and pass in isolation. It has not reproduced serially, and the bob-cli-fe land agent's `just check` on aeb9674d passed it.

Likely root cause (source audit at aeb9674d): the file-local `command()` helper in tests/cli/capture/complete_themes.rs (line 6) builds on `bob_command()`, not `bob_completion_command()` (tests/cli/support.rs:136). As a result, `bob __complete zsh -- bob capture =#` runs on the 150 ms production COMPLETE_DEADLINE_MS (src/native/completion/mod.rs:34). Under suite load, the theme-history scan misses that deadline, and the shell rows lose their "your type · never used" description. bob-cli-f2 tracks the same omission in tests/cli/articles.rs.

Fix: set BOB_COMPLETE_DEADLINE_MS through the shared helper, for example by starting `command()` from `bob_completion_command()`. Leave the production default unchanged. Then run the complete_themes module in isolation and under full-suite load.

## Notes

[2026-11-15T22:01:42Z · bob-cli-ls.2.1.land] Landing triage for bob-cli-ls.2.1.2 note #2: the phase already corroborated this flake (+1 from bob-cli-ls.2.1.2--1). Source audit confirms commit 96b35f41 now changes tests/cli/capture/complete_themes.rs command() to bob_completion_command(), exactly the helper repair requested here; production completion deadlines are unchanged. No fresh failure claimed and no duplicate task or duplicate reproduction vote. The subscription landing repair tale will retain this fix and run just check.

[2026-11-17T16:06:19Z · 1dh] Obsolete: 96b35f41 (2026-11-15 21:08Z, after the last +1) switched tests complete_themes command() to bob_completion_command() (pinned 10 s deadline); all 8 complete_themes tests pass at f6924787. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-fl.land--8` · 2026-11-02 14:59:23 EST
> **Observed since:** 2026-11-02 14:51:26 EST
>
> Independent corroboration in the off-clock landing workspace: just check failed capture::complete_themes::theme_recent_shell_description_and_quoted_replacement at the test's assert_success during the full parallel CLI suite, then the same test passed unchanged in isolation with cargo test --test cli capture::complete_themes::theme_recent_shell_description_and_quoted_replacement -- --nocapture. This matches g8's unpinned 150 ms completion helper root cause; off-clock changes do not touch this helper. Evidence snapshot records both outcomes.
>
> **References:** file:explicit:03020116cf7516de01de171b

> **+1** by `bob-cli-hg.12.1.land` · 2026-11-06 16:27:45 EST
> **Observed since:** 2026-11-06 15:57:07 EST
>
> Triages bob-cli-hg.12.1.6 note #2 (PROPOSED FOLLOW-UP): during the compose-docs phase's full parallel just check, capture::complete_themes::theme_recent_shell_description_and_quoted_replacement failed at its 'recent · Oct 23 · 1 day' description assertion (complete_themes.rs:274) and then passed alone on both the clean base and the phase branch. Same test and same lost-shell-description symptom as fl.land's +1, consistent with g8's unpinned 150 ms completion-deadline root cause; Gmail compose touches no capture code. The bob-cli-hg.12.1 land agent's own just check on 4fd782a3 plus landing edits passed it.

> **+1** by `bob-cli-kc.land` · 2026-11-11 18:03:27 EST
> **Observed since:** 2026-11-11 17:22:04 EST
>
> Independent just check on 2026-11-11 during bob-cli-kc Copy-card landing repairs: cargo fmt and clippy passed; tests/cli capture::complete_themes::configured_shell_describes_never_used_and_unconfigured_create and theme_recent_shell_description_and_quoted_replacement failed at complete_themes.rs:308 and :274 (missing 'your type · never used' / 'recent · Oct 23 · 1 day' shell descriptions) while 3581 other bob-obsidian --test cli tests passed. Copy-card landing did not touch capture completion. Same tests and lost-description symptom as the existing unpinned 150 ms COMPLETE_DEADLINE_MS flake.

> **+1** by `bob-cli-kd.4.1.land` · 2026-11-11 20:44:52 EST
> **Observed since:** 2026-11-11 20:32:05 EST
>
> Import lander triage: bob-cli-kd.4.1.2 note #1 independently saw both theme shell-description tests fail in full parallel runs, pass isolated and at --test-threads=8, and fail identically on its clean base. bob-cli-kd.4.1.3 note #1 reports the same two nodes; note #2 later reports green just check. Current source at 0d2f433d still starts complete_themes::command from bob_command without the completion deadline override. Contrary to the .3 speculation, that helper explicitly pins BOB_NOW to 2026-10-24 08:00:00, so the 2026-10-23 fixture is not evidence of a distinct wall-clock date defect. Corroborating the recorded phase observations and source cause; no fresh full-suite reproduction in this landing review.

> **+1** by `bob-cli-l3.land` · 2026-11-12 19:11:24 EST
> **Observed since:** 2026-11-12 19:03:58 EST
>
> Fresh l3 landing audit evidence: exact-SHA bob-cli CI 43322752069 on b7f74b584481453d4e1446d032072cff1405479c fails both complete_themes::configured_shell_describes_never_used_and_unconfigured_create (:308) and theme_recent_shell_description_and_quoted_replacement (:274), with empty stdout and 3640 CLI tests passing. Current command() still uses bob_command(), pins BOB_NOW, and leaves the 150ms completion deadline unpinned. Same nodes and lost-description signature; no isolated rerun or failure-rate measurement claimed in this audit. Source changes in l3.1 do not touch these tests or completion runtime. https://github.com/bobs-org/bob-cli/actions/runs/43322752069

> **+1** by `bob-cli-lk.land` · 2026-11-14 22:01:53 EST
> **Observed since:** 2026-11-14 21:52:32 EST
>
> Landing bob-cli-lk: proposing phase bob-cli-lk.1 note #3 reports configured_shell_describes_never_used_and_unconfigured_create at complete_themes.rs:308 with empty stdout on its clean base. At 92f5d1c8 the local command helper still starts from bob_command(), pins BOB_NOW, and lacks the generous completion deadline. This matches this existing helper defect; attributed phase reproduction plus independent source audit, not a newly reproduced isolated failure. No new task.

> **+1** by `bob-cli-ls.2.1.2--1` · 2026-11-15 15:37:11 EST
> **Observed since:** 2026-11-15 15:29:49 EST
>
> Independent reproduction on 2026-11-15 during bob-cli-ls.2.1.2 just check recovery: capture::complete_themes::configured_shell_describes_never_used_and_unconfigured_create failed at complete_themes.rs:308 under parallel just check (3668 CLI tests passed; loadavg 30-60), then passed isolated in 0.08s on the same tree. command() still started from bob_command() with BOB_NOW pinned to 2026-10-24 08:00:00 and no BOB_COMPLETE_DEADLINE_MS. Applied the documented helper repair (bob_completion_command) in this workspace so verification can finish; g8 remains the tracker.

> **+1** by `bob-cli-lr.land` · 2026-11-15 16:00:46 EST
> **Observed since:** 2026-11-15 15:29:35 EST
>
> bob-cli-lr land agent, 2026-11-15, master d794e0ba plus small gcal landing edits: in a full cargo test --workspace --no-fail-fast run, tests/cli capture::complete_themes::configured_shell_describes_never_used_and_unconfigured_create failed (panic at tests/cli/capture/complete_themes.rs:308); 3668 passed, 1 failed in the cli binary. Rerunning cargo test -p bob-obsidian --test cli capture::complete_themes on the same tree: 7/7 pass. Same flake bob-cli-lr.1 saw on an unchanged tree.

## References

- file:explicit:03020116cf7516de01de171b

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-g8: complete_themes shell-completion test runs on the 150 ms production deadline and flakes under suite load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cd--code][1] | Triage the proposed library-test follow-ups from the approved subprojects catalog plan against existing trackers. | 3 |
| read-by | [agent:bob-cli-fe.land][2] | Check whether the related link and ready status landed | 1 |
| read-by | [agent:bob-cli-gb.land][3] | Need the candidate report for gb.3 completion flake follow-up | 1 |
| read-by | [agent:bob-cli-hg.12.1.land][4] | Need the candidate complete_themes flake report | 1 |
| read-by | [agent:bob-cli-kd.land][5] | Triage bob-cli-kd follow-ups against existing beads | 1 |
| read-by | [agent:bob-cli-lr.land][6] | Confirm the complete_themes flake is tracked | 1 |
| read-by | [agent:research.3b.cld][7] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cd.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gb.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hg.12.1.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kd.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lr.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->

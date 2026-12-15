# Bead: bob-cli-8q — bash\_readline\_inserts\_what\_bob\_returned PTY test fails under parallel just check, passes alone

[Bead Pages](../README.md) / bob-cli-8q

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-87.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-87.land.md) · **Size:** large
**Created:** 2026-10-17 10:04:48 EDT · **Closed:** 2026-10-27 16:23:13 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5l][1] | Another parallel-load test flake under just check; different test (PTY completion driver, not exec ETXTBSY), possibly shared load sensitivity |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5l/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/cli/completion/bash.rs::bash_readline_inserts_what_bob_returned`
- **Repro:** `just check`

Proposed by bob-cli-87.7 note #1 (bob-cli-87 land agent triage). On athena, 2026-10-16, during `just check` (parallel `cargo test --no-fail-fast`), `completion::bash::bash_readline_inserts_what_bob_returned` failed: the PTY driver exited after printing SETUP/EQUALS OK. An isolated rerun on the same tree passed (about 21s). Fail rate: 1 of 1 parallel runs observed by that agent; 0 of 1 serial reruns. The bob-cli-87 land agent's own `just check` at 5af6521 on 2026-10-17 passed this test, so the failure is intermittent. bob-cli-87 did not touch tests/cli/completion/bash.rs.

## Notes

[2026-10-27T19:18:33Z · bob-cli-d7.3] Resolved by phase bob-cli-d7.3: historical baseline was 1/1 loaded failure and 0/1 isolated rerun. This workspace could not reproduce before the fix because the old PTY drivers misused zpty -t and silently skipped; after replacing those waits, 5 consecutive loaded completion-module runs passed (0 failures across 580 tests). This task remains ready because the assigned phase worker was instructed to close only bob-cli-d7.3.

[2026-10-27T20:23:13Z · bob-cli-d7.land] Resolved by f00854be (test-only 10000ms completion deadlines, bounded PTY readiness waits, load-tolerant timing; production completion code unchanged). Honest baseline: historical 1/1 loaded failure and 0/1 isolated rerun; no fresh pre-fix baseline because invalid old zpty calls silently skipped, not a controlled experiment. Phase d7.3 reports two passing athena just check runs and five loaded completion-module runs, 116 tests each, 0/580 failures. Current tree adds full cargo test --no-fail-fast green (2306 cli, 0 failed) after the unrelated heading-predicate repair. Ready, no force.

[2026-10-27T22:47:30Z · bob-cli-da.land] LAND TRIAGE from bob-cli-da.1 note #2: historical macOS run 40572791226 attempt 1 at f00854be failed real_zsh_first_tab_completes FORMAT-TAB / PROMPT-READ-FAILED before this task closed at 20:23:13Z. Independently checked equivalent full-suite macOS run 40580690009 job 122458945477: node passed at 20:55:21Z and all 2302 CLI tests passed. No fresh post-close reproduction; retain closure, no duplicate task or reopening. This is supplementary historical context, not independent new +1 evidence.

## +1 Evidence

> **+1** by `bob-cli-87.13.land` · 2026-10-17 19:44:37 EDT
> **Observed since:** 2026-10-17 19:36:38 EDT
>
> Triaged bob-cli-87.13.2 PROPOSED FOLLOW-UP note #1: monitor 1p75wv4yv9cr failed completion::bash::bash_readline_inserts_what_bob_returned and completion::zsh_adapter::real_zsh_first_tab_completes under load1=81; phase reports both passed on the unchanged tree in other monitors and isolated in ~21s. Same fixed-sleep PTY/deadline sensitivity as this task; snapshot phase does not touch completion. Existing active epic bob-cli-3j notes #4 and #8-#11 also own both PTY drivers; recording evidence there as well. Evidence is the proposing phase note and retained monitor record, not a fresh reproduction by this lander.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8q: bash_readline_inserts_what_bob_returned PTY test fails under parallel just check, passes alone [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][1] | Scope batch-9 successor phases for bo, 8q, and bl | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-b9 — aliases::completion\_offers\_group\_members\_status\_flags\_and\_alias\_options intermittently gets no completions on macOS CI

[Bead Pages](../README.md) / bob-cli-b9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md) · **Size:** large
**Created:** 2026-10-24 05:20:44 EDT · **Closed:** 2026-10-27 18:48:14 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-3j][1] | In-progress shell-completion epic owns the dynamic completion engine this test exercises |
| related | [bead:bob-cli-f2][2] | Same test-deadline pattern, but b9 fixed aliases only; f2 owns the separately added article helper |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-3j/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f2/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/cli/aliases.rs::aliases::completion_offers_group_members_status_flags_and_alias_options`
- **Repro:** `cargo test --test cli -- aliases::completion_offers_group_members_status_flags_and_alias_options (macos-latest, full suite)`

Found by lander bob-cli-an.6.6 while checking master CI on 2026-10-24.

`test (macos-latest)` failed this test on bob-cli master in 2 of the last 7 runs:

- 37594eb2 (run 40031534403)
- 339578cb (run 40078163325)

It passed on macOS at 134016ce, 7e3bdb2e, fb535ef6, 21e674d7, and a08581d8. The commits around the failures do not touch completion: the failure appears at 37594eb2 (web-clip fonts), is gone at 21e674d7 (day timezone), and returns at 339578cb (date-stamp fixes). `test (ubuntu-latest)` passed it in every run, and it passes in local Linux `just check`.

Failure (tests/cli/aliases.rs:515):

\```
panicked at tests/cli/aliases.rs:515:9:
missing archive: []
\```

So `complete_values(&["bob", "task", ""])` returned no candidates at all, rather than a wrong list. That points to the dynamic completion subprocess returning empty under macOS full-suite load (a timeout or startup race) rather than a group-membership regression. The root cause is unconfirmed: check how `complete_values` invokes the completion engine and whether a timeout or empty-stdout path can return `[]` silently.

## Notes

[2026-10-27T20:01:58Z · bob-cli-d7.land] COORDINATION from bob-cli-d7.3 note #1, independently source-verified by d7 lander: f00854be changes tests/cli/aliases.rs complete() to bob_completion_command(), so complete_values now inherits the same explicit 10000 ms test deadline as the completion suite. Production deadlines are unchanged. The phase reports two passing athena just check runs and 0/580 loaded completion-module failures. This is not a macOS reproduction or proof of b9 resolution; leave b9 ready for the next backlog batch to re-check on macOS.

[2026-10-27T21:07:45Z · bob-cli-da.1--1] READY FOR LANDER CLOSURE from bob-cli-da.1: b9_close_gate=ci_green is met. A full-suite macOS job containing the f00854be aliases pin is green with aliases::completion_offers_group_members_status_flags_and_alias_options passing. Leave b9 open for the lander.

Pin: f00854be tests/cli/aliases.rs complete() uses bob_completion_command(); tests/cli/support.rs sets BOB_COMPLETE_DEADLINE_MS=10000. Production COMPLETE_DEADLINE_MS remains 150. Helpers unchanged through origin/master f628784743a47d9f295aabc93114d41c52f47f0b (f00854be ancestor; git diff empty on aliases.rs, support.rs, and completion/mod.rs).

Linux evidence from bob-cli-da.1 at SHA 4fd82919009fa061ced90434f8033528c9eb6f85 (pin ancestor): isolated `cargo test --locked --test cli aliases::` 12 passed, 0 failed, 6.75s harness / 6.953s wall, parent affinity 0-63, flake node ok. Loaded: harness cli-806002a2a1095e1f; 5 waves x 4 concurrent; filter aliases::; --test-threads=8; taskset -c 0,1 from host affinity 0-63; 20/20 instances exit 0; 240 cases; 20/20 flake-node ok; 38.971s total. Logs in /tmp/bob-cli-da1/.

Original macOS: run 40572791226 attempt 1 SHA f00854be job 122433733173 https://github.com/bobs-org/bob-cli/actions/runs/40572791226/job/122433733173 command cargo test --locked --no-fail-fast FAILED overall (2301 passed, 1 failed). aliases node ok at 2026-10-27T20:05:20Z. Sole failure completion::zsh_adapter::real_zsh_first_tab_completes FORMAT-TAB MISS / PROMPT-READ-FAILED, recorded as PROPOSED FOLLOW-UP on bob-cli-da.1.

Qualifying green macOS: run 40580690009 attempt 1 SHA f628784743a47d9f295aabc93114d41c52f47f0b https://github.com/bobs-org/bob-cli/actions/runs/40580690009 job 122458945477 test (macos-latest) SUCCESS https://github.com/bobs-org/bob-cli/actions/runs/40580690009/job/122458945477. Command cargo test --locked --no-fail-fast. aliases::completion_offers_group_members_status_flags_and_alias_options ok at 2026-10-27T20:54:45Z. CLI suite 2302 passed, 0 failed, 304.83s. real_zsh_first_tab_completes also ok at 2026-10-27T20:55:21Z. Overall run success (macos, ubuntu, lint, package). No source changes in this phase. No new gh rerun was requested; the pending equivalent run was used.

[2026-10-27T22:48:14Z · bob-cli-da.land] The selected ci_green gate is met. Independently checked gh run 40580690009, SHA f628784743a47d9f295aabc93114d41c52f47f0b, job 122458945477: full cargo test --locked --no-fail-fast macOS job succeeded; exact aliases node passed at 20:54:45Z; 2302 CLI tests passed, zero failed. f00854be is an ancestor and aliases/support/completion helper source is unchanged through 232d68c0. complete_values inherits bob_completion_command test deadline 10000ms; production default remains 150ms. Phase da.1 recorded isolated 12/12 and loaded 240/240 Linux passes. Historical zsh PTY observation was separately triaged; no force.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-b9: aliases::completion_offers_group_members_status_flags_and_alias_options intermittently gets no completions on macOS CI [closed]"]
```

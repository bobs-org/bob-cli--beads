# Bead: bob-cli-ks — block-id-prompt task-wikilink picker runtime test passes 19/19 then never exits, hanging bob-plugins npm test

[Bead Pages](../README.md) / bob-cli-ks

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-kd.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kd.6.1.land.md) · **Size:** small
**Created:** 2026-11-12 08:08:23 EST

## Description

\## What fails

Repo: bob-plugins (linked). `scripts/test-block-id-prompt-task-wikilink-picker-runtime.cjs`
passes all 19 test cases, then its `node --test` file process never exits. Under
`--test-timeout` it is reported as one cancelled file-level `testTimeoutFailure`
(ERR_TEST_FAILURE). Without a timeout, `npm test` (whose `test:unit` stage lists this
file) never returns, so the full bob-plugins suite cannot complete as a gate.

\## Reproduction (Node 22.14.0, athena)

    node --test --test-timeout=10000 scripts/test-block-id-prompt-task-wikilink-picker-runtime.cjs
    # tests 20, pass 19, fail 0, cancelled 1

Reproduced identically on bob-plugins 99ccca1 (before the bank epic), d532aad, 70408bf,
9c79123, 564f3c1, and current master d2e4137, so it predates bob-cli-kd.6.1 and is
unrelated to the bank UI.

\## Likely cause and fix direction

A lingering handle (an un-cleared real interval/timeout, or an un-closed listener)
created by the picker runtime under Node, where no `window` exists. A sibling case in the
same repo was fixed during the bob-cli-kd.6.1 landing: `241p-plugin-bank-marks.js`
created a 60 s `setInterval` through a `globalThis` fallback without the timer-host
guard the other bank timers use, which kept `test-ledger-tools-day-strip-plan-host.cjs`
alive. Find the handle here (e.g. `node --test` with `why-is-node-running`, or
`process._getActiveHandles()` at the end of the file) and either guard the timer behind
an injected/`window` timer host, `unref()` it, or tear the plugin down in the test's
`after` hook. Do not merely raise timeouts.

\## Evidence

Proposed by bob-cli-kd.6.1.3 notes #4/#5 (6215-pass bounded full-suite diagnostic with
only this file timing out, evidence file:explicit:459723958199a494a5792a15) and
bob-cli-kd.6.1.5 note #4; re-reproduced by the bob-cli-kd.6.1 land agent.

---

\## CI failure

- **Node:** `scripts/test-block-id-prompt-task-wikilink-picker-runtime.cjs`

Deterministic: every run on six commits from 99ccca1 to d2e4137 passes 19 cases then times out at file level; it never exits on any run.

## Notes

[2026-11-18T06:48:11Z · bob-cli-n5.land] Re-triage (bob-cli-n5.land, 2026-11-18, bob-plugins 87c7b72, Node 22.14): the file is not an unbounded hang. 'node --test scripts/test-block-id-prompt-task-wikilink-picker-runtime.cjs' without a timeout passes 19/19 and exits after ~30.2 s (duration_ms 30162), so a ~30 s lingering timer, not a never-exiting handle, holds it; with --test-timeout=20000 it still reports 1 cancelled file. npm test's test:unit passes no --test-timeout, so the default gate completes (slowed ~30 s) rather than hanging. Still a valid lingering-handle defect; lower priority than the master macOS red gate.

## References

- file:explicit:459723958199a494a5792a15

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ks: block-id-prompt task-wikilink picker runtime test passes 19/19 then never exits, hanging bob-plugins npm test [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-kd.land][1] | Triage bob-cli-kd follow-ups against existing beads | 1 |
| read-by | [agent:bob-cli-mr.1][2] | checking if timing flake covers off-clock-link-chips | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kd.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md

<!-- sase:referenced-by:end -->

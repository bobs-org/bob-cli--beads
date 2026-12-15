# Bead: bob-cli-d9 — Make command-mode FIFO and parallel-read test robust under suite load

[Bead Pages](../README.md) / bob-cli-d9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.ar--1` · **Size:** large
**Created:** 2026-10-27 16:07:36 EDT · **Closed:** 2026-10-27 20:32:17 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ca][1] | Both are distinct tests whose wall-clock assertions can be stressed by parallel-suite load; the resolved task offers relevant test-only load-tolerance evidence. |
| related | [bead:bob-cli-d7.3][2] | Recent test-only load-tolerance work on completion tests may offer a useful strategy, though the plugin runner and assertion are distinct. |
| related | [bead:bob-cli-p1][3] | bob-cli-d9/dd.2 fixed the FIFO race in the same test file by gating on fake-bob events; the same remediation pattern applies here |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ca/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-d7/bob-cli-d7.3.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-p1/README.md

<!-- sase:links:end -->

## Description

Investigate the intermittent failure in scripts/test-command-mode-runner.cjs::writers serialize FIFO while reads run in parallel. The test asserts a minimum delay between serialized writer spawns and a strict 590 ms wall-clock bound for overlapping reads; it failed in the full parallel npm test run and passed in the isolated rerun. Identify the timing/load interaction and make the test reliable without weakening its FIFO writer or parallel reader guarantees.

---

\## Flake report

- **Test:** `scripts/test-command-mode-runner.cjs::writers serialize FIFO while reads run in parallel`
- **Repro:** `npm test`

Observed 1 failure in the full npm test run under parallel suite load. Focused rerun `node --test --test-name-pattern="writers serialize FIFO while reads run in parallel" scripts/test-command-mode-runner.cjs` passed 1/1 (2.38 s) on the unchanged test file. No isolated failure observed; current sample is one full-suite failure and one focused pass.

## Notes

[2026-10-28T00:32:17Z · bob-cli-dd.land] Verified dd.2 commit 8baf763 in bob-plugins, all phase notes, fake-bob lifecycle gates, real child-process harness, and production runner pump/settlement. Writer two stays queued until writer one settles; both readers start before either gate releases. No production scheduling changes. Fresh landing checks: node --test scripts/test-command-mode-runner.cjs passed 13/13; npm test passed 3847/3847; npm run validate passed 8/8. Phase recorded 10 sequential and 6 concurrent focused passes and bob plugins sync up-to-date. No non-epic drift in this repository since dd began.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-d9: Make command-mode FIFO and parallel-read test robust under suite load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:ar--1][1] | Verify the flake bead, its required fields, and related testing precedents before triage | 1 |
| read-by | [agent:bob-cli-dd.2][2] | Need full flake report and acceptance criteria | 2 |
| read-by | [agent:bob-cli-dw.4][3] | Need the load-tolerance precedent for retuning paired perf gates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ar.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dd.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.4/README.md

<!-- sase:referenced-by:end -->

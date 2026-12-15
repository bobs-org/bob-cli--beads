# Bead: bob-cli-wf — Classify hosted-runner acquisition cancellations as unverified in macos-ci-check

[Bead Pages](../README.md) / bob-cli-wf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-w6.land` · **Size:** small
**Created:** 2026-12-09 18:32:00 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ok][1] | Shared gate test harness; timing flakes are distinct from cancellation classification |
| related | [bead:bob-cli-th][2] | Shared macos-ci-check script and tests; discovery repair is distinct from cancellation classification |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ok/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-th/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `scripts/dev/macos-ci-check::evaluate_run and bob-mac-capture Scripts/macos-ci-check::evaluate_run`

At bob-cli 5e5a1b0d and bob-mac-capture e65a72d0, the gate scripts are byte-identical. Load the script with runpy.run_path; call evaluate_run with the bob-mac-capture profile and payload status=completed, conclusion=failure, jobs=[{name: macOS 26 SwiftPM, status: completed, conclusion: cancelled, steps: [], runner_name: empty}]. It returns 1 with workflow failed; later required macOS steps did not run. This matches w6.2 runs 48349853205 and 48354316107, whose annotations say no hosted runner was acquired. The gate help defines cancellation or missing coverage as exit 2. Root cause: known_failure includes workflow conclusion=failure and its missing-coverage branch runs before recognizing an unexecuted cancelled job. Handle that case as unverified while retaining exit 1 for actual failed steps or other failed jobs. Add offline unit coverage and keep the Rust and Mac script/test twins aligned.

Agents must inspect raw CI logs to distinguish GitHub runner capacity from a real code failure, causing unnecessary repair/retry cycles. This is independent of w6 feature work. No semantic duplicate or causally owning active epic found; bob-cli-th and bob-cli-ok touch the same gate but concern discovery indexing and test timing.

## +1 Evidence

> **+1** by `bob-cli-wc.8.5.land` · 2026-12-10 14:24:44 EST
> **Observed since:** 2026-12-10 12:56:14 EST
>
> Independent recurrence during the bob-cli-wc.8.5 landing gate: bob-mac-capture Scripts/macos-ci-check snapshot 9228b453 run https://github.com/bobs-org/bob-mac-capture/actions/runs/48617676174 ended with job 'macOS 26 SwiftPM' conclusion=cancelled and no steps (created 18:33:54Z, updated 18:48:56Z); the gate printed 'no steps reported' / 'workflow failed; later required macOS steps did not run' / 'failed-job logs were empty' and exited 1 instead of the help's unverified exit 2. The identical tree passed on the next run 48620740592. Impact: the agent had to inspect raw run metadata to tell runner capacity from a code failure.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wf: Classify hosted-runner acquisition cancellations as unverified in macos-ci-check [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land][1] | Need the candidate runner no-steps report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md

<!-- sase:referenced-by:end -->

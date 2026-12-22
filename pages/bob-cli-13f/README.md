# Bead: bob-cli-13f — Retry bob-cli macOS CI and release train jobs that never got a runner

[Bead Pages](../README.md) / bob-cli-13f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-125.1.land/README.md) · **Size:** large
**Created:** 2026-12-22 14:11:13 EST

## Description

bob-cli's own macOS jobs are not retried when GitHub has no runner for them, so runs end red without testing anything. Proposed by bob-cli-125.1.6 (notes 5 and 6) and triaged by the bob-cli-125.1 land agent.

**Evidence, 2026-12-22**
- `macos.yml` on master: 3 of 9 pushes got no result for this reason (51029130133, 51060897052, 51092541101).
- The release train failed twice, only because `macos / unit` got no runner: 51101403344 (planned 5d634999) and 51126342432 (planned 3505ed06). All six Linux jobs passed in both. The latest release is still v0.10.0 from 2026-12-16.
- `macos.yml` has two macOS jobs where the old layout had one, so a release now needs two runners.

**Constraints found while landing**
- A `retry` job inside `macos.yml`, copied from `mac-build.yml`, does not work. `release.yml` calls `macos.yml` as a reusable workflow, a separately started run cannot turn a Release run green, and the job's `actions: write` exceeds what the caller grants. bob-cli-13b declined that version for the first reason.
- A small separate workflow on `workflow_run` could run `gh run rerun <run> --failed` on the same run. That keeps the planned SHA, and docs/develop/releases/recover-a-failed-release.md already allows it by hand for a missing runner.
- Rerun only when every unsuccessful job was cancelled with no steps and GitHub's annotation confirms the missing runner. Cap the attempts.
- For master pushes, rerun only while the run's SHA is still master's tip. A rerun joins the `macos-master` concurrency group and would otherwise replace a newer waiting run.
- A Release rerun can publish a version. Whether that may happen without a person is Bryan's decision. The daily guard is not evaluated again on a rerun, so also require that no newer Release run exists.
- `.github/workflows/mac-build.yml` says GitHub drops a job after 15 minutes without a runner. The measured median on this day was 45 minutes; correct the comment with this change.

---

\## Feature proposal

Rerun bob-cli macOS jobs that GitHub cancelled for lack of a runner, on master and, if Bryan agrees, in the release train.

The shortage is GitHub's, bob-cli-13b leaves bob-cli's Mac jobs out, and an automatic Release rerun can publish, which needs Bryan's decision.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13f: Retry bob-cli macOS CI and release train jobs that never got a runner [open]"]
```

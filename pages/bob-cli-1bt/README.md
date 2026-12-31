# Bead: bob-cli-1bt — Record that a scheduled release with no free runner reruns itself

[Bead Pages](../README.md) / bob-cli-1bt

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1bs--1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1bs.md) · **Size:** xsmall
**Created:** 2026-12-31 14:30:34 EST

## Description

The behavior is built and documented in docs/develop/ci.md and docs/develop/releases/. Only the decision record is missing. No existing memory bead covers it: bob-cli-12e is about the gotchas note and Mac builds.

---

\## Memory update

- **Path:** `decisions/bob-cli-releases-ride-a-daily-train.md`

Add one decision record, "Missed release runs rerun themselves" (suggested file `decisions/missed-release-runs-rerun-themselves.md`), refining `decisions:bob-cli-releases-ride-a-daily-train`.

- **Claim.** When a scheduled Release run fails only because GitHub had no free runner, `rerun-missed.yml` reruns the missed jobs on the same planned SHA, at most four times. It can publish with nobody watching. It never reruns a job that failed on a runner, a dispatched release, a run that a newer Release run replaces, or anything while `RELEASES_PAUSED` is not `false`.
- **Why.** Bryan chose "Yes, restart releases too" on 2026-12-31 (question gate 915f08c1, bob-cli-13f). 12 of the 17 scheduled attempts checked from 2026-12-21 had a Mac job with no runner; in 7 of those nothing else failed. The alternative was to wait for the next slot or a person.
- **Cost.** The daily guard is not asked again on a rerun, so the rerun tool repeats the pause check and requires that no newer Release run exists.
- **Reopens when.** The train goes live on crates.io, where a version is permanent, or Mac runners stop being scarce.

Also add to `decisions:release-bumps-merge-back`, by a new record or a back-link, that a raced change to `.github/workflows` now fails closed too: GitHub will not let GITHUB_TOKEN tag a commit whose workflow files differ from master's (Release run 53015135364).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1bt: Record that a scheduled release with no free runner reruns itself [open]"]
```

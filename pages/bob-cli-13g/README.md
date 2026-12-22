# Bead: bob-cli-13g — Release preview always fails on ci/release scratch branches that have a version to bump

[Bead Pages](../README.md) / bob-cli-13g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-125.1.land/README.md) · **Size:** small
**Created:** 2026-12-22 14:11:23 EST

## Description

Proposed by bob-cli-125.1.4 (note 8) and triaged by the bob-cli-125.1 land agent. Not caused by that epic.

The `preview` job in `.github/workflows/release.yml` always fails on `ci/release/**` scratch branches when there is a version to bump, so a release workflow rehearsal can never be green.

Root cause: preview ends with `tools/release/integrate_bump.py --dry-run --branch master`, which refuses a planned SHA that is not an ancestor of origin/master. A scratch commit never is. Added by 14d02c19 on 2026-12-06.

Fix: in `preview` only, when the planned SHA is not on origin/master, skip the merge-back check and say so in the run summary. Keep the refusal in `release`, as decisions:release-bumps-merge-back requires. Remove the paragraph about this under "If it goes wrong" in docs/develop/releases/test-release-workflow-changes.md in the same commit.

---

\## Bug

- **Location:** `.github/workflows/release.yml: preview, Preview the next release`

Push any commit that is not on master to ci/release/<name> while a version bump is due. Release run 51009544218 failed this way after every other job passed.

Anyone rehearsing a release workflow change gets a red run and must read the log to see that the change is fine.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13g: Release preview always fails on ci/release scratch branches that have a version to bump [open]"]
```

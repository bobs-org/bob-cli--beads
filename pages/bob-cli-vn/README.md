# Bead: bob-cli-vn — Skip the Refs snapshot refresh after a targeted scan proves no changes

[Bead Pages](../README.md) / bob-cli-vn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-vf.land` · **Size:** medium
**Created:** 2026-12-07 08:14:30 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-u8][1] | Avoiding redundant ref list refresh complements the warm read-lane work |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u8/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

In bob-mac-capture RefsLibrary.runScanPass, skip runPostScanRefresh only when the targeted response proves no note/task/asset/marker changes, no failures requiring refresh, and no watcher event was deferred during the scan. Current 5cdf1490 unconditionally clears deferredWatcherRefresh and calls runPostScanRefresh (around lines 961-963), which starts ref list/plan work even for an unchanged selected PDF. Preserve deferred watcher refreshes, scan outcome publication, and follow-up coalescing. Prove with fake fetcher call counts and concurrent watcher cases. Proposed by bob-cli-vf.3 #3; medium because the known refresh seam requires careful response and watcher predicates.

The full post-scan refresh predates vf; skipping it for targeted no-ops was expressly listed as separate polish in the accepted plan.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vn: Skip the Refs snapshot refresh after a targeted scan proves no changes [ready]"]
```

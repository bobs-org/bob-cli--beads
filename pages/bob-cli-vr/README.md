# Bead: bob-cli-vr — Atomic no-clobber rename installs so fsmonitor can return

[Bead Pages](../README.md) / bob-cli-vr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.land.md) · **Size:** large
**Created:** 2026-12-07 11:32:52 EST

## Description

\## Feature proposal

Replace the no-clobber hard_link(temp,target)+unlink(temp) note installs with atomic
no-clobber rename: renamex_np(RENAME_EXCL) on macOS (highlights_ref/io.rs already
does this) and renameat2(RENAME_NOREPLACE) on Linux. Sites: capture::commit
install_new_file, vault_rewrite install_create, periods/ensure, gmail attach/save,
capture_clip persist. Then rewrite already hard-linked notes before re-enabling
core.fsmonitor.

\## Why out of scope

With fsmonitor off (f0e1dbca, on master) hard-linked installs have no known defect;
the remediation only matters if the project wants macOS fsmonitor back for Mac
speed. It is a cross-platform installer change plus a rewrite of installed notes,
not latency-epic landing work.

---

\## Feature proposal

Replace hard_link+unlink installs with atomic no-clobber rename (renamex_np on macOS, renameat2 on Linux) at capture::commit install_new_file, vault_rewrite install_create, periods/ensure, gmail attach/save, capture_clip persist; rewrite hard-linked notes; re-enable fsmonitor.

With fsmonitor off (f0e1dbca) there is no known defect; only needed if macOS fsmonitor is wanted back for speed. Out of scope for the latency-epic landing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vr: Atomic no-clobber rename installs so fsmonitor can return [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.cdx][1] | Check additional broad-impact candidates before final ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md

<!-- sase:referenced-by:end -->

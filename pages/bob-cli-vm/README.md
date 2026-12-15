# Bead: bob-cli-vm — Refresh the tick refs fingerprint safely after scan-owned PDF writes

[Bead Pages](../README.md) / bob-cli-vm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-vf.land` · **Size:** large
**Created:** 2026-12-07 08:13:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-u9][1] | Tick fingerprint settlement avoids redundant full scans; u9 reduces necessary full-scan work |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u9/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Avoid an unnecessary later refs full scan after a successful writing scan changes its own PDF marker bytes. src/native/tick/run.rs captures refs_pre before launching the refs child and stores that value on success (around lines 330 and 463 at f159d8e1). Design safe post-scan fingerprint settlement that distinguishes scan-owned changes from concurrent user saves; do not blindly bless the latest fingerprint or weaken the six-hour safety scan. Cover marker writes, xlib intake, concurrent edits, failed scans and no-change scans. Also consider successful scans initiated outside tick. Proposed by bob-cli-vf.3 #3; size large because safe cross-process settlement needs design.

This tick gate behavior predates vf and is explicitly deferred polish in its accepted plan. It is distinct from per-PDF caching and reducing work inside a required scan.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vm: Refresh the tick refs fingerprint safely after scan-owned PDF writes [ready]"]
```

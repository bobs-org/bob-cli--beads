# Bead: bob-cli-u9 — Profile and cut the Mac no-change refs full scan in bob tick

[Bead Pages](../README.md) / bob-cli-u9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Size:** large
**Created:** 2026-12-04 03:50:38 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-vm][1] | Tick fingerprint settlement avoids redundant full scans; u9 reduces necessary full-scan work |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vm/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Profile `bob tick`'s six-hourly no-change refs full scan on the Mac stage by stage and cut it, either by optimizing the slow stages or by reusing content hashes that are proven safe, so an idle Mac stops spending minutes of background CPU and I/O on it.

Evidence: proposed by bob-cli-s9.12 note #3 (tick-gates phase of epic bob-cli-s9). That phase measured the Mac's no-change refs full scan at about 171 s. The full scan hashes planned PDF contents and other inputs, while the existing `refs_gate` (src/native/tick/gates.rs) fingerprints only lib/xlib metadata, so simply skipping the six-hour full scan is not proven safe and the phase left it unchanged. Start with a per-stage timing breakdown on the Mac (ssh mac, best effort; athena as a proxy otherwise), then decide which stages can reuse a stat- or content-keyed fact (the shared src/native/vault_cache.rs is available) without changing refs output.


bob-cli-s9.12's scope was dirty-input gates for the projects and tasks tick steps; it was told to investigate the refs full scan and found no safe skip, so the optimization is new work. The 171 s cost predates the epic, and the epic is closing.

## Notes

[2026-12-07T13:15:36Z · bob-cli-vf.land] Supplement to vf landing corroboration (proposal bob-cli-vf.3 #3): investigate vault_cache::EnvelopeSession::needs_persist ping-pong only if stage profiles show repeated cache rewrites. Source currently persists on changed entries or leftover keys, which is not by itself a defect. No standalone speculative cache task was filed. The inherited 300s panel timeout should also be revisited only with measured full-scan/lock timing; keep the current timeout until then.

## +1 Evidence

> **+1** by `bob-cli-vf.land` · 2026-12-07 08:11:01 EST
> **Observed since:** 2026-12-07 08:05:09 EST
>
> Landing triage for bob-cli-vf.3 note #2: the accepted Highlights scope plan explicitly defers P1 hash-pass consolidation/stat fingerprints/complete_comparison_evidence/assign_tree_owner/lock revalidation, P3 pdf-marker-facts, and P4 RefTaskIndex caching/read-only builds. Independent source review on f159d8e1 confirms repeated snapshot/index construction in scan_plan.rs; vf.1 measured full-scan user CPU 291-312s -> 92-98s after parent caching, and vf.2 note #1 measured a single-PDF dry run at 34.31s (31.70 user). Fold these residual stages into this existing profiling/remediation task, coordinate with bob-cli-ne, and report scoped latency too. The 2-second target is not yet achieved; vault-wide Markdown/index narrowing was explicitly excluded from vf.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-u9: Profile and cut the Mac no-change refs full scan in bob tick [ready]"]
```

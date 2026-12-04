# Bead: bob-cli-s9.14 — Plugin startup and background work

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.14

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.14` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-12-02 04:50:47 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

plugin-background: fix the relation index's per-chunk publish storm, route all synchronous config.yml reads through one mtime-keyed loader, stop always-on short timers, and defer refresh lanes while a vault write burst (sync or tick) is in progress.

## Notes

[2026-11-30T16:38:17Z · 1ib--code] GUARD (breakage review): If the shared minute ticker idles while the window is hidden, visibility or focus restoration must fire exactly one immediate catch-up tick. Cover Today, snooze, freshness, and the midnight bob periods ensure with a fake-timer test that hides before midnight and shows after. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

[2026-12-01T21:47:16Z · bob-cli-s9.14] PLANNING CHECKPOINT: inspected clean bob-plugins 52934af1650fbb01060701047cf6e42ec8239ffd and landed s9.2/s9.13 work. The eighteen config reads, per-chunk relation publishes, unconditional command-chip poll, and independent minute timers remain. Read final live-vault profile artifacts; its 1000 ms idle window misses minute timers. Authored and revalidated a seven-phase child epic covering focused baseline, shared config, relation publishing, visibility-aware minute ticker with the mandatory midnight catch-up regression, command-chip lifecycle, burst refreshes, and matched acceptance/deployment. No runtime files changed; phase is not complete. Child epic land must verify evidence and epic-symbol cleanup before closing bob-cli-s9.14, never bob-cli-s9. No --epic-symbol entries currently target this phase.

[2026-12-02T04:45:14Z · bob-cli-s9.14.1.1--b] VERIFIED BACKGROUND BASELINE (fixture date 2026-12-01). Five independent all-enabled background-only samples; exact plugin source e19220198b0eb22c0249e15c070093ab54e7f2d4, clean at run time. Identical build/tool/Bob/Obsidian/config/input provenance and frozen input across samples (input SHA-256 15640fcaab7131e455f20809cedade88bf6c6a055e4140312a03eb9bc5743bd2; 7,728 files; 56,073,429 bytes). Bob 0.6.0; Obsidian 1.15.1; Node v22.14.0. Requested idle: 70,000 ms. The three consecutive one-minute load averages below 5 before runs 1–5 were respectively [4.99, 3.80, 3.12], [3.87, 3.99, 2.83], [3.80, 4.06, 4.16], [3.96, 2.79, 2.57], and [3.79, 2.94, 3.05]. Independent recomputation passed for every aggregate median and nearest-rank p95 (maximum of five); sanitized JSON and Markdown agree.

Raw samples in run order; median; p95:
- coldStartupMs: [5190, 1437, 1537, 1428, 1452]; 1452; 5190.
- startupCpuSelfTimeMs: [5595.761, 5243.493, 5200.274, 5230.229, 5444.535]; 5243.493; 5595.761.
- censusReloadMs: [4415, 4727, 4952, 4514, 4627]; 4627; 4952.
- censusReloadCpuSelfTimeMs: [4302.254, 4611.045, 4818.507, 4403.407, 4474.426]; 4474.426; 4818.507.
- idleWindowRequestedMs: [70000, 70000, 70000, 70000, 70000]; 70000; 70000.
- idleWindowActualMs: [70068, 70076, 70129, 70015, 70073]; 70073; 70129.
- idleCpuSelfTimeMs: [70202.859, 70235.030, 70404.579, 70296.603, 70204.592]; 70235.030; 70404.579.
- idleCpuMsPerActualSecond: [1001.925, 1002.269, 1003.930, 1004.022, 1001.878]; 1002.269; 1004.022.
- longTaskCount: [10, 11, 10, 10, 10]; 10; 11.
- longTaskTotalMs: [1174, 1215, 1328, 1230, 1181]; 1215; 1328.
- longTaskMaxMs: [338, 341, 480, 389, 344]; 344; 480.

Sanitized snapshots: file:explicit:55947a093f169e3f3281f396 (JSON) and file:explicit:74e78d53a5955a2f662289a7 (Markdown). Source JSON/Markdown reports remained private (directory 0700, files 0600); privacy flags confirm no absolute private paths, note names/text, errors, or raw profiles in reports.

[2026-12-02T09:51:23Z · bob-cli-s9.14.1.land] Child epic bob-cli-s9.14.1 closed after land verification plus landing-tale repairs. Phase description delivered: relation-index per-chunk publish storm is one not-ready and one complete publish; all synchronous config.yml reads go through the shared snapshot loader; always-on short timers stopped (one shared minute ticker that sleeps while hidden; status chip polls only while live); refresh lanes deferred during vault write bursts. Binding midnight catch-up guard from note #1 is covered by the real midnight regression: hide before midnight, show after, drives lifecycleMinuteTick plus periodNotesWatchMidnight, Today cache, snooze, and freshness via document.visibilitychange and window focus. Matched 5+5 profiles file:explicit:d8a6346ebaffed387b073e68 and file:explicit:0559841eb81f2f1827dc1de1 (idleCpu:bob-ledger-tools -40.22%, idleCpu:bob-command-mode to 0). sase bead epic-symbols bob-cli-s9.14: no --epic-symbol entries. Idle longTaskCount 10->27 attribution remains a DISCOVERED ISSUE on bob-cli-s9, routed to acceptance phase bob-cli-s9.18. Did not close bob-cli-s9 or bob-cli-s9.18.

## References

- file:explicit:55947a093f169e3f3281f396
- file:explicit:74e78d53a5955a2f662289a7
- file:explicit:d8a6346ebaffed387b073e68
- file:explicit:0559841eb81f2f1827dc1de1

## Dependencies

- **Depends on:** [bob-cli-s9.13](bob-cli-s9.13.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.2](bob-cli-s9.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.md) | [bob-cli-s9.14](bob-cli-s9.14.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check current phase states and required guard-note targets before implementing the approved plan | 4 |
| read-by | [agent:bob-cli-s9.14.1.1--3][2] | Inspect parent epic context before adding baseline summary | 1 |
| read-by | [agent:gm][3] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.1.1.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->

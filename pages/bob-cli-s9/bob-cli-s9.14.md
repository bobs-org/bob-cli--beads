# Bead: bob-cli-s9.14 — Plugin startup and background work

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.14

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.14` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

plugin-background: fix the relation index's per-chunk publish storm, route all synchronous config.yml reads through one mtime-keyed loader, stop always-on short timers, and defer refresh lanes while a vault write burst (sync or tick) is in progress.

## Notes

[2026-11-30T16:38:17Z · 1ib--code] GUARD (breakage review): If the shared minute ticker idles while the window is hidden, visibility or focus restoration must fire exactly one immediate catch-up tick. Cover Today, snooze, freshness, and the midnight bob periods ensure with a fake-timer test that hides before midnight and shows after. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

[2026-12-01T21:47:16Z · bob-cli-s9.14] PLANNING CHECKPOINT: inspected clean bob-plugins 52934af1650fbb01060701047cf6e42ec8239ffd and landed s9.2/s9.13 work. The eighteen config reads, per-chunk relation publishes, unconditional command-chip poll, and independent minute timers remain. Read final live-vault profile artifacts; its 1000 ms idle window misses minute timers. Authored and revalidated a seven-phase child epic covering focused baseline, shared config, relation publishing, visibility-aware minute ticker with the mandatory midnight catch-up regression, command-chip lifecycle, burst refreshes, and matched acceptance/deployment. No runtime files changed; phase is not complete. Child epic land must verify evidence and epic-symbol cleanup before closing bob-cli-s9.14, never bob-cli-s9. No --epic-symbol entries currently target this phase.

## Dependencies

- **Depends on:** [bob-cli-s9.13](bob-cli-s9.13.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30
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

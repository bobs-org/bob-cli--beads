# Bead: bob-cli-s9.12 — Dirty-input gates for no-change tick steps

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.12

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.12` · **Size:** medium
**Created:** 2026-11-30 10:22:04 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

tick-gates: let bob tick skip the projects and tasks steps when their input fingerprint is unchanged and no time boundary they read has passed, with date, config, settings, and a periodic full run invalidating the shortcut, and investigate the no-change refs full scan.

## Notes

[2026-11-30T16:38:12Z · 1ib--code] GUARD (breakage review): task reconcile next_boundary must include each open off-clock Event Task's buffered end (end + after), per decisions:event-buffers-widen-the-span and decisions:ended-off-clock-events-settle. Keep tests/cli/tick_time_boundaries.rs passing unmodified; add a unit test that fails when a reconcile or projects-sync clock read has no matching boundary kind. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

## Dependencies

- **Depends on:** [bob-cli-s9.11](bob-cli-s9.11.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.9](bob-cli-s9.9.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.12/README.md) | [bob-cli-s9.12](bob-cli-s9.12.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check current phase states and required guard-note targets before implementing the approved plan | 4 |
| read-by | [agent:gm][2] | Check phase decisions and scope for breaking-change review | 1 |
| read-by | [agent:gm.f0][3] | Follow-up risk review: check worker notes for new breakage facts | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->

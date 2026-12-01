# Bead: bob-cli-s9.16 — Dependency gestures and the freshness memo

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.16

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.16` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

plugin-gestures: replace the serial full-vault cachedRead loops in dependency-edit gestures with prefiltered warm candidate notes, and make the freshness memo recompute only files that changed.

## Notes

[2026-11-30T16:38:21Z · 1ib--code] GUARD (breakage review): A metadataCache prefilter that finds no candidate for a requested id or block must fall back to the full content read (open buffers, then vault.cachedRead), including the cycler 120/130/135 paths. Test an id present in file content but missing from stale metadataCache and prove the gesture still writes. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

## Dependencies

- **Depends on:** [bob-cli-s9.13](bob-cli-s9.13.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.2](bob-cli-s9.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.16](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.16/README.md) | [bob-cli-s9.16](bob-cli-s9.16.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check guard-note history immediately before adding plan-required notes | 4 |
| read-by | [agent:gm][2] | Map phase dependencies for breaking-change review | 1 |
| read-by | [agent:gm.f0][3] | Follow-up risk review: check worker notes for new breakage facts | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->

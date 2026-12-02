# Bead: bob-cli-t1.9 — Latest-wins lanes, zero-debounce alias handoff, one completion per gesture

[Bead Pages](../README.md) / [bob-cli-t1](README.md) / bob-cli-t1.9

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j0.md) · **Assignee:** `bob-cli-t1.9` · **Size:** medium
**Created:** 2026-12-02 09:13:16 EST
**Plan:** [202612/capture\_panel\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_latency.md)

## Description

mac-lanes: in bob-mac-capture, run lanes latest-wins (no SIGTERM merely because a newer draft exists) and split background completion work off the keystroke lane. Hand sigil-alias rewrites to analysis with zero debounce, fetch the token-start pool once instead of refetching at the ten sites, and queue a fast Return behind the current parse instead of dropping it.

## Notes

[2026-12-02T15:35:11Z · bob-cli-t1.9] PROPOSED FOLLOW-UP: docs-check lint fails on bob-cli master docs/reference/capture-syntax.md over the 6000-word reference/ budget (6056 words). Reproduced with this phase's mac-capture docs mounted; capture-syntax.md is not in bob-mac-capture and was not edited here.

## Dependencies

- **Blocks:** [bob-cli-t1.10](bob-cli-t1.10.md) ◐ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.14](bob-cli-t1.14.md) ◐ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t1.2](bob-cli-t1.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.9.md) | [bob-cli-t1.9](bob-cli-t1.9.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@bb97702`](https://github.com/bobs-org/bob-mac-capture/commit/bb9770227529d69089c93871944d2aeefdc42500) | feat(capture): keep in-flight lanes and fetch one token-start pool | [bob-cli-t1.9](bob-cli-t1.9.md) | 2026-12-02 10:38:52 EST |
| bob-mac-capture | [`bob-mac-capture@1210957`](https://github.com/bobs-org/bob-mac-capture/commit/1210957ed313a212c13e5e5266a33e8428f09d26) | fix(capture): resume cancelled lane waiters and fetch token-start pools once | [bob-cli-t1.9](bob-cli-t1.9.md) | 2026-12-02 11:46:40 EST |

# Bead: bob-cli-ey.6 — bob-plugins drawer promotion parity test and vocabulary

[Bead Pages](../README.md) / [bob-cli-ey](README.md) / bob-cli-ey.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.2x.linker.w0` · **Assignee:** `bob-cli-ey.6` · **Size:** small
**Created:** 2026-10-31 12:52:04 EDT · **Closed:** 2026-11-01 02:53:01 EST
**Plan:** [202610/capture\_drawers\_and\_directives.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/capture_drawers_and_directives.md)

## Description

plugins-parity: pin with a test that a drawer exactly as bob writes it promotes to the expected `## Title Case` section and reverses to the same ALL-CAPS key; rename "section bullet" to "drawer" in plugin docs and comments.

## Notes

[2026-11-01T07:53:01Z · bob-cli-ey.6] Added promotion/reversal parity coverage for Bob's exact drawer bullet format; renamed section-bullet vocabulary in plugin docs/comments. Verified targeted navigation tests (44 passed), plugin build check, docs inventory, and docs-check (447 passed, 1 skipped). bob plugins sync was attempted but refused to overwrite bob-navigation-hotkeys deployed from another workspace's uncommitted build; no force overwrite.

## Dependencies

- **Depends on:** [bob-cli-ey.2](bob-cli-ey.2.md) ✓ · ⧖ 2026-10-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-ey.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ey.6/README.md) | [bob-cli-ey.6](bob-cli-ey.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@bff0345`](https://github.com/bobs-org/bob-plugins/commit/bff0345d521fe864797b492d9e45e0f606e96651) | test(bob-navigation-hotkeys): pin drawer promotion parity | [bob-cli-ey.6](bob-cli-ey.6.md) | 2026-11-01 02:53:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ey.6][1] | Need the phase scope, prior notes, and design file | 2 |
| read-by | [agent:bob-cli-ey.7.land--1][2] | Parent closeout recheck per capture_retype_closeout section 5 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ey.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ey.7.land.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-k7.3 — Keep-moving mark display contract

[Bead Pages](../README.md) / [bob-cli-k7](README.md) / bob-cli-k7.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1b8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1b8.md) · **Assignee:** `bob-cli-k7.3` · **Size:** small
**Created:** 2026-11-11 07:57:57 EST · **Closed:** 2026-11-11 08:55:54 EST
**Plan:** [202611/keep\_moving\_link\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/keep_moving_link_marks.md)

## Description

mark-contract: in bob-cli docs, add docs/keep-moving-marks.md (the authoritative display contract with the KB/KT/KP vectors from this plan), register it, cross-link it from frees-marks and §12.15, and move the off-clock chip contract to side 4.

## Notes

[2026-11-11T13:55:48Z · bob-cli-k7.3] PROPOSED FOLLOW-UP: just docs-check lint has the same six 6000-word reference-budget failures on the clean base (json-outputs.md 6116; capture-panel 6036; capture-previews 6177; keyboard 6060; protocol 6149; bob-navigation-hotkeys 6186). Already tracked by bob-cli-k3.2.1.3 (json-outputs), bob-cli-jz (capture-panel, capture-previews, keyboard, navigation-hotkeys), and bob-cli-h9 (protocol); do not file duplicates.

[2026-11-11T13:55:54Z · bob-cli-k7.3] Added and registered the keep-moving marks contract, aligned frees/off-clock order and §12.15 link; docs-gen passed. docs-check fails identically on clean base for six known reference word-budget issues, recorded above and already tracked by bob-cli-k3.2.1.3, bob-cli-jz, and bob-cli-h9.

## Dependencies

- **Depends on:** [bob-cli-k7.1](bob-cli-k7.1.md) ✓ · ⧖ 2026-11-11
- **Blocks:** [bob-cli-k7.4](bob-cli-k7.4.md) ✓ · ⧖ 2026-11-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-k7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k7.3/README.md) | [bob-cli-k7.3](bob-cli-k7.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`dcc1986`](https://github.com/bobs-org/bob-cli/commit/dcc1986ed8d3725705510f3636e0cee9f05695d8) | docs(keep-moving-marks): add ledger display contract | [bob-cli-k7.3](bob-cli-k7.3.md) | 2026-11-11 08:56:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-k7.3][1] | Need the phase scope, design file, and prior work notes before implementation | 2 |
| read-by | [agent:bob-cli-k7.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k7.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k7.land/README.md

<!-- sase:referenced-by:end -->

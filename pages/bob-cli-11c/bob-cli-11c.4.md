# Bead: bob-cli-11c.4 — Ack session repairs

[Bead Pages](../README.md) / [bob-cli-11c](README.md) / bob-cli-11c.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9v.plan.md) · **Assignee:** `bob-cli-11c.4` · **Size:** small
**Created:** 2026-12-20 10:56:40 EST · **Closed:** 2026-12-20 12:39:12 EST
**Plan:** [202612/gcal\_private\_note\_editing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gcal_private_note_editing.md)

## Description

ack-keys: parse escape sequences so arrows no longer quit bob gcal ack, add b to return to the previous card, a teach line above the Note prompt, and updated keys help and docs.

## Notes

[2026-12-20T17:39:12Z · bob-cli-11c.4] Implemented raw escape-sequence handling for ack session navigation, added b previous-unanswered-card navigation and Note grammar teaching line, updated gcal-acks key docs. cargo fmt and git diff --check pass; epic-symbols reports no leftovers.

## Dependencies

- **Depends on:** [bob-cli-11c.1](bob-cli-11c.1.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [bob-cli-11c.5](bob-cli-11c.5.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11c.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.4/README.md) | [bob-cli-11c.4](bob-cli-11c.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f7a3798`](https://github.com/bobs-org/bob-cli/commit/f7a3798dc2059bf289e59219b3eaf7a7909e52f7) | fix(gcal): repair ack session navigation keys | [bob-cli-11c.4](bob-cli-11c.4.md) | 2026-12-20 12:40:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11c.4][1] | Need the phase scope, design file, and prior notes before completing assigned work | 3 |
| read-by | [agent:bob-cli-11c.7][2] | Check whether ack back-key and teaching hint deviations were already tracked before suggesting follow-up from shared session work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.7/README.md

<!-- sase:referenced-by:end -->

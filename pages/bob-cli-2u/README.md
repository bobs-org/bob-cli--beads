# Bead: bob-cli-2u — Show pomodoro blocks when a toggle moves a Task Link between equal-indent entries

[Bead Pages](../README.md) / bob-cli-2u

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-2r.land` · **Size:** medium
**Created:** 2026-09-30 10:37:10 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-2r][1] | equal-indent Task Link move found by bob-cli-2r and left outside that epic |
| related | [bead:bob-cli-7l][2] | Same pomodoro_blocks tracker: 2u covers a toggle move between entries that goes unreported; 7l covers consumption removals that go unreported |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-2r/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7l/README.md

<!-- sase:links:end -->

## Description

When a capture removes a Task Link line from one Pomodoro and inserts the same bytes under another, show both Pomodoros in `pomodoro_blocks`: the source with that line removed, the destination with it added. The case bob-cli-2r.2 hit is a two-way toggle that moves a link between entries at the same indentation, where the insert and the duplicate removal net to a pure line move.

---

\## Feature proposal

When a capture removes a Task Link line from one Pomodoro and inserts the same bytes under another, show both Pomodoros in `pomodoro_blocks`: the source with that line removed, the destination with it added. The case bob-cli-2r.2 hit is a two-way toggle that moves a link between entries at the same indentation, where the insert and the duplicate removal net to a pure line move.


`blocks_refs` auto-detects toggles and does not plumb refs. `autodetect` in `src/native/capture/pomodoro_blocks.rs` treats a line whose bytes survive unmapped on the other side of the Myers diff as a move and skips it. `assert_pomodoro_blocks_cover_changes` documents that moves never fail the invariant, because whole-item starts relocate entries the same way and must stay exempt. The planned toggle tests cover insert, create, and open-direction removal, not this equal-indent move.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-2u: Show pomodoro blocks when a toggle moves a Task Link between equal-indent entries [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.31.cld][2] | Survey ready beads to assess loopable unattended work for a token-budget research report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.cld/README.md

<!-- sase:referenced-by:end -->

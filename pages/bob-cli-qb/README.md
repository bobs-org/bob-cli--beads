# Bead: bob-cli-qb — Bob Mac Capture: convert a tie (dependency ⇄ plain link) from the relationship pickers

[Bead Pages](../README.md) / bob-cli-qb

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-q8.land` · **Size:** large
**Created:** 2026-11-26 01:53:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-q8.8][1] | The Obsidian ⌃B/⌃⇧B/⌃L/⌃⇧L chord grammar and armed release this would mirror |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-q8/bob-cli-q8.8.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Bob Mac Capture's relationship pickers show each candidate's tie (bob-cli-q8.9: `Prerequisite · ~ needs a label`, `Linked · & replaces the link`, and so on) but have no keys that convert a tie. The Obsidian Task Card stages do (bob-cli-q8.6–q8.8): ⌃B / ⌃⇧B set a dependency (absorbing plain links and reversing an opposite dependency), and ⌃L / ⌃⇧L release a dependency into a plain link after its consequence is on screen. Proposed by bob-cli-q8.9 (PROPOSED FOLLOW-UP #4): give the Mac pickers equivalent convert gestures.

Design constraints the worker must resolve first:
- Mac Capture is a thin client (decisions:mac-capture-is-a-thin-client). Every tie change would need a versioned `bob` subprocess/JSON interface. Today capture can only *add* a dependency (`&`/`*`, which already absorbs), so reversing or releasing needs new bob-cli surface.
- The epic's asymmetry rule (plan:202611/plain_link_dependency_ties.md, "Asymmetry (R3)"; docs/task-relations.md §22) says only an explicit Obsidian stage gesture may release a dependency, because a release can unblock tasks off screen. A Mac release gesture therefore needs an owner decision or a new decisions record, plus a consequence preview at least as explicit as the stage's armed ↵ strip.
- Absorb-only conversions (reversal included) might fit the existing rules without a release; scope those separately from releases.


The bob-cli-q8 plan put Mac-side convert keys out of scope (Phase mac-tie-capsules, step 7) and asked only for this follow-up note. The work needs new bob subprocess/JSON surface and may need a policy change to the release asymmetry, so it can't ride along with the tie epic's landing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qb: Bob Mac Capture: convert a tie (dependency ⇄ plain link) from the relationship pickers [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-q8.land][1] | Lander q8: verify links and status after a timed-out update | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q8.land/README.md

<!-- sase:referenced-by:end -->

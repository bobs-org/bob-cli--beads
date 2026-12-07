# Bead: bob-cli-s9.19.4 — Route card-host and Branches refreshes through relevance filters and burst lanes

[Bead Pages](../README.md) / [bob-cli-s9.19](bob-cli-s9.19.md) / bob-cli-s9.19.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Assignee:** `bob-cli-s9.19.4` · **Size:** medium
**Created:** 2026-12-04 04:01:47 EST
**Plan:** [202612/s9\_landing\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_landing_remainder.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ui][1] | The tree-index handler is distinct from the downstream cabinet refresh scheduling but changes must coexist |
| related | file:explicit:6a3801a08d516d4a814c175c | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ui/README.md

<!-- sase:links:end -->

## Description

card-refresh: in bob-plugins, stop the Track Card, Root Card, shared property-card host, and Branches cabinet from refreshing every open editor on every vault write: filter by relevant paths, drop unfiltered resolved listeners, and schedule through burst-coordinator lanes.

## Notes

[2026-12-07T13:37:55Z · bob-cli-s9.19.7.4] Measured 20-note unrelated burst on scratch vault. Root editor refreshes 2→0, Track 3→2, new card lanes attributed 0 Long Tasks. Artifact file:explicit:6a3801a08d516d4a814c175c. Deployed bob-ledger-tools with bob plugins sync --no-pull (never -F).

## Dependencies

- **Depends on:** [bob-cli-s9.19.3](bob-cli-s9.19.3.md) ✓ · ⧖ 2026-12-04
- **Blocks:** [bob-cli-s9.19.5](bob-cli-s9.19.5.md) ◐ · ⧖ 2026-12-04

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.4][1] | Need original card-refresh bead bob-cli-s9.19.4 that this phase closes | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.4/README.md

<!-- sase:referenced-by:end -->

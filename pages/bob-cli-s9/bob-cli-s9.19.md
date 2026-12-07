# Bead: bob-cli-s9.19 — Land the MacBook latency epic by fixing its regressions and integrating later work

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.19

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Assignee:** `bob-cli-s9.19.land`
**Created:** 2026-12-04 04:01:46 EST · **Closed:** 2026-12-07 11:32:06 EST
**Plan:** [202612/s9\_landing\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_landing_remainder.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/s9_landing_remainder.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_landing_remainder.md

<!-- sase:links:end -->

## Description

Bob stats and periods are no slower than before the latency epic, the burst refresh coordinator no longer merges refresh lanes into long tasks, the editor CPU gate passes on apollo, github.com SSH multiplexing stays on the Mac, and code that landed during the epic uses its cache-write admission, tick time boundaries, burst refresh lanes, and editor CPU gate.

## Notes

[2026-12-07T16:32:06Z · bob-cli-s9.19.7.land] LAND VERIFIED. Phases .1, .2, .3, .6 and child epic .3.1 closed with passing evidence (.3 matched_control 4/4 per s9.19.7 audit); .4, .5, .7 closed this turn with evidence in their close notes. Goal recheck vs plan:213: stats/periods no slower (phases .1/.2 closed), burst coordinator has no lane Long Tasks (matched_control 4/4, lanes 0), editor gate passes on apollo and athena 12/12 with Gaps painter measured (phase .5 note 1), github_mux mac_only implemented (.6 closed), later code uses cache-write admission, tick boundaries, burst lanes, editor gate. Drift recheck: bob-cli HEAD is ref-reparent docs/glossary/memory (no burst/card-host/editor-gate touch); bob-plugins commits after 0fd09b57 are ref-reparent plus editor-gate cb36bb34 plus this tale's gate, consistent with the epic (48c26af1 replaces dead apiBurstRefresh with existing lanes). No epic-symbol entries. just symvision has no recipe in bob-cli (recorded).

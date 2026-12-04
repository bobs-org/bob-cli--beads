# Bead: bob-cli-s9.19 — Land the MacBook latency epic by fixing its regressions and integrating later work

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.19

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Assignee:** `bob-cli-s9.19.land`
**Created:** 2026-12-04 04:01:46 EST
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

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.land/README.md) | [bob-cli-s9.19](bob-cli-s9.19.md) | 0 |

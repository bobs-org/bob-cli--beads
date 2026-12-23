# Bead: bob-cli-13r.1.1 — Shorten long record filenames and stop repeating the title in the index

[Bead Pages](../README.md) / [bob-cli-13r.1](bob-cli-13r.1.md) / bob-cli-13r.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13r.plan.md) · **Assignee:** `bob-cli-13r.1.1` · **Size:** small
**Created:** 2026-12-22 20:33:24 EST · **Closed:** 2026-12-22 21:45:11 EST
**Plan:** [202612/question\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_tasks.md)

## Description

record-names: cap generated record filenames at a word boundary (fixes bob-cli-11w) and drop an index value that only repeats the title.

## Notes

[2026-12-23T02:44:46Z · bob-cli-13r.1.1] For the land agent: (1) bob-cli-11w is noted but still open; close it once this commit is on master. (2) Lane cost, record drafts, base vs new, 15 interleaved runs on a scratch vault clone, p50 ms: capture-parse short 268 vs 264, long title 266 vs 280; dry-run short 269 vs 266, long 257 vs 264; capture-related short 10.7 vs 13.2, long 10.9 vs 11.5. Host load was about 39, so differences are near noise. scripts/dev/bench_capture itself did not finish on the clone within 100 s, so its lanes were not measured. (3) The facet rule applies to every album, so an index row such as a restaurant whose category equals its title loses that value; existing indexes with such rows read as stale until `bob albums sync` runs. (4) Capture withholds the Add to it rewrite when a shortened title collides with a record of a different title, because the rewrite would drop the draft title.

[2026-12-23T02:45:11Z · bob-cli-13r.1.1] Verified: a 450-character title creates a record through `bob records new` and `@album/` capture (CLI tests plus an end-to-end run in a scratch vault; the base binary fails there with os error 36). Stems of 80 bytes or fewer are unchanged; longer ones cut at the last `_` that fits. An explicit stem over 200 characters gets a coded refusal, and a 200-character one writes. A shortened-title collision suggests an explicit stem. A record whose ask equals its title shows it once in the index. Full test suite passed in parts (lib 10876, cli 5461, and the gmail, gcal, gkeep, cache, parity, doctest and assets parts), plus just lint, cargo fmt --check and just docs-check.

## Dependencies

- **Blocks:** [bob-cli-13r.1.5](bob-cli-13r.1.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13r.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.1/README.md) | [bob-cli-13r.1.1](bob-cli-13r.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0fb85ee`](https://github.com/bobs-org/bob-cli/commit/0fb85eef3919c69eddb773346f5ead77585593dc) | fix(records): cap long record filenames and skip repeated titles in the index | [bob-cli-13r.1.1](bob-cli-13r.1.1.md) | 2026-12-22 21:46:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.6][1] | Find the plugin twin phase | 1 |
| read-by | [agent:bob-cli-13r.1.1][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-13r.1.3][3] | Check whether this sibling phase landed before wiring the merge predicate | 3 |
| read-by | [agent:bob-cli-13r.1.5][4] | Learn what earlier phases landed and noted | 1 |
| read-by | [agent:bob-cli-13r.1.7][5] | Prior phase notes for capture-answer | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13p.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.7/README.md

<!-- sase:referenced-by:end -->

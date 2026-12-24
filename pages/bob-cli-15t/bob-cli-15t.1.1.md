# Bead: bob-cli-15t.1.1 — Split REVIEW out of PENDING in bob

[Bead Pages](../README.md) / [bob-cli-15t.1](bob-cli-15t.1.md) / bob-cli-15t.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-15t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-15t.plan.md) · **Assignee:** `bob-cli-15t.1.1` · **Size:** medium
**Created:** 2026-12-24 11:17:31 EST · **Closed:** 2026-12-24 12:58:31 EST
**Plan:** [202612/needs\_review\_lane\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/needs_review_lane_1.md)

## Description

review_rule: share the agent walk's waiting test, add plan.max_review, split the lane in bob plan and bob walks, and publish shared vectors and docs.

## Notes

[2026-12-24T17:58:13Z · bob-cli-15t.1.1] PROPOSED FOLLOW-UP: bob ready still counts returned tasks as pending — the per-note "also here" line (src/native/note_ready/scan.rs) counts every [/] row, so it can disagree with the smaller PENDING in bob plan and bob walks. It was outside this phase.

[2026-12-24T17:58:22Z · bob-cli-15t.1.1] For the plugin phases: the shared vectors are tests/fixtures/walks/review-lane.json (L1-L12). rows = both lanes by path and line, plan = whole-lane bob plan objects, sections = badge/section counts. Lint codes: review_cap_exceeded, and agents_config_invalid when REVIEW is null. walks-agents.json stayed byte-identical because its test vault gained one moving [/] task, so bob-mac-capture needs no fixture copy.

[2026-12-24T17:58:31Z · bob-cli-15t.1.1] Split REVIEW out of PENDING in bob plan, bob walks (w), bob task reconcile, and the ref migration preview; added plan.max_review (default 8). Verified: sase tool run check passed (run 9d46898b7cd6a1af035d992c0f216bea), and after later docs-only edits just docs-check passed. Live vault, read-only: REVIEW 41 + PENDING 16 = old PENDING 57; REVIEW 41 <= agent_walk tasks 41. Timing, 11 interleaved release runs, median before/after: bob plan 956/942 ms, bob walks 1559/1555 ms, so no slowdown. Vectors L1-L12 pass, and REVIEW + PENDING equals the old PENDING over A1-A16.

## Dependencies

- **Blocks:** [bob-cli-15t.1.2](bob-cli-15t.1.2.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15t.1.5](bob-cli-15t.1.5.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-15t.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.1/README.md) | [bob-cli-15t.1.1](bob-cli-15t.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0a33d12`](https://github.com/bobs-org/bob-cli/commit/0a33d1212e89eac2778f66fcaf0a55ea0921eeea) | feat(plan)!: split tasks waiting on Bryan out of PENDING into REVIEW | [bob-cli-15t.1.1](bob-cli-15t.1.1.md) | 2026-12-24 12:59:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15t.1.1][1] | confirm closed | 2 |
| read-by | [agent:bob-cli-15t.1.2][2] | Need the notes from the earlier dependent phase | 1 |
| read-by | [agent:bob-cli-15t.1.4][3] | See what the CLI phase landed | 1 |
| read-by | [agent:bob-cli-15t.1.5][4] | Need notes and outcome of the earlier phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.5/README.md

<!-- sase:referenced-by:end -->

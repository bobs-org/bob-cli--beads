# Bead: bob-cli-15o.1.4 — A complete question files on a bare close

[Bead Pages](../README.md) / [bob-cli-15o.1](bob-cli-15o.1.md) / bob-cli-15o.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15o.plan.md) · **Assignee:** `bob-cli-15o.1.4` · **Size:** medium
**Created:** 2026-12-24 08:42:53 EST · **Closed:** 2026-12-24 10:36:14 EST
**Plan:** [202612/question\_root\_field.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md)

## Description

bare-close: bob-cli. Let a bare `!note:id` file and finish one answered question when nothing is missing, without slowing ordinary closes.

## Notes

[2026-12-24T15:36:07Z · bob-cli-15o.1.4] PROPOSED FOLLOW-UP: one unnamed bob-cli library test failed once in `sase tool run check` — ToolRun be8cdcaecf106edb9ac997ee8830739f ended with "1 target failed: -p bob-obsidian --lib", but its owner log dropped the library section, so the test name is lost. The same tree then passed the whole library binary twice (11,280 tests), and the next full check passed (ToolRun d4157689f08f7f025443c888ab8fb87b). Possibly the known load flake bob-cli-hr; not proven.

[2026-12-24T15:36:14Z · bob-cli-15o.1.4] A bare !note:id now files a complete, unfiled question and finishes it in one write (question_filed). Verified: tests/cli/question_bare_close.rs covers each case in the phase list (filed question plans no filing; two questions refuse with and without bullets; counted, subtask, relation, offer, relate and accept refuse; agent refused; retyped task files nothing), and a library test counts one planned filing per refusal and none for ordinary or filed tasks. sase tool run check passed on the rerun (d4157689f08f7f025443c888ab8fb87b); the first run had one unnamed library failure that did not recur. just docs-check passed. Question, record, album and capture tests also pass on origin/master 2f94598b8. Release A/B: !dev:plain p95 53.8 -> 53.5 ms, inside the 20% gate; refusals and ordinary closes are byte-identical. With topics still in the album, only a question that lost the link to its record has a complete form; root-filing widens that.

## Dependencies

- **Blocks:** [bob-cli-15o.1.5](bob-cli-15o.1.5.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15o.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.4/README.md) | [bob-cli-15o.1.4](bob-cli-15o.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ee3c154`](https://github.com/bobs-org/bob-cli/commit/ee3c154d4df1735763af31717c8379becc2088f7) | feat(capture): file a complete answer on a bare question close | [bob-cli-15o.1.4](bob-cli-15o.1.4.md) | 2026-12-24 10:37:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15o.1.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-15o.1.5][2] | Need what earlier phases landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.5/README.md

<!-- sase:referenced-by:end -->

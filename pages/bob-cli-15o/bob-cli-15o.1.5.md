# Bead: bob-cli-15o.1.5 — Questions file under their task's root

[Bead Pages](../README.md) / [bob-cli-15o.1](bob-cli-15o.1.md) / bob-cli-15o.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15o.plan.md) · **Assignee:** `bob-cli-15o.1.5` · **Size:** medium
**Created:** 2026-12-24 08:42:55 EST · **Closed:** 2026-12-24 14:58:02 EST
**Plan:** [202612/question\_root\_field.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md)

## Description

root-filing: bob-cli. Replace topics with the task's root parent in the form, the CLI, drafts, completion, and docs. A breaking CLI and JSON change.

## Notes

[2026-12-24T19:57:32Z · bob-cli-15o.1.5] PROPOSED FOLLOW-UP: phase switch must move five records, not four — a read-only look at the live question album during this phase found five records, one more than the plan lists; recount them just before the switch.

[2026-12-24T19:57:44Z · bob-cli-15o.1.5] PROPOSED FOLLOW-UP: `bob capture complete --help` captures a task instead of printing help — `complete` is not a subcommand, so the words and the flag become the text "complete --help". This phase hit it by mistake: it added that task to mac_inbox.md in the live vault (vault commit 4797012f5), and the note was put back byte for byte (6814a35e5). A trailing --help could print help or refuse.

[2026-12-24T19:57:50Z · bob-cli-15o.1.5] PROPOSED FOLLOW-UP: `bob records new` and `bob records update` read the whole vault twice on an album with an area or root field — once to check the value and once to plan the index. `PlanVault::holding` (src/native/records/area.rs), added here for filing, would let them share one read; on 3,200 notes each read costs about 50 ms.

[2026-12-24T19:58:02Z · bob-cli-15o.1.5] Filing uses the root of the task (or the named or stored root); topics, -t and -D are gone; -r/--root, '- root::' in drafts, grammar 63, the question-root host probe, docs, the decision record, and the glossary entry are in. Verified: 'sase tool run check' passed on the final code (run 76b2cc824ebb); 'just check-scripts' passed; 111 question CLI tests pass, covering a bare close that files and finishes in one write, the root matrix (area, top project, sub-project, root: true, [root::], archived task, inbox, no area), refiling after a move, --root changing it, and a project moved during a retry. 'just docs-check' fails here on one link in the mounted bob-plugins page agent-walk.md to /plan/#the-review-lane, which origin/master 0a33d1212 adds; it passes on a scratch merge with origin/master fbdcdc1f1, as do the question and plan CLI tests. Release A/B on 3,200 notes: no filing or closing path is slower, and the root:: menu is 114 ms p50 (topic:: was 32 ms), under the 150 ms budget. No live album was switched, so until phase switch a question cannot be filed with this build (filing_gap = pause).

## Dependencies

- **Depends on:** [bob-cli-15o.1.3](bob-cli-15o.1.3.md) ✓ · ⧖ 2026-12-24
- **Depends on:** [bob-cli-15o.1.4](bob-cli-15o.1.4.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15o.1.6](bob-cli-15o.1.6.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15o.1.7](bob-cli-15o.1.7.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15o.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.5/README.md) | [bob-cli-15o.1.5](bob-cli-15o.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5284715`](https://github.com/bobs-org/bob-cli/commit/5284715ec467409d8c5fb539351c567f86afd1a8) | feat(questions)!: file answers under their task's root | [bob-cli-15o.1.5](bob-cli-15o.1.5.md) | 2026-12-24 14:59:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15o.1.5][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-15o.1.6][2] | See what the previous phase delivered | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.6/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-16k.1 — Raise the REVIEW limit, give it a walk group, and split the lane sections

[Bead Pages](../README.md) / [bob-cli-16k](README.md) / bob-cli-16k.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16k.md) · **Assignee:** `bob-cli-16k.1.land`
**Created:** 2026-12-25 08:28:28 EST
**Plan:** [202612/better\_review\_lane.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/better_review_lane.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/better_review_lane.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/better_review_lane.md

<!-- sase:links:end -->

## Description

The REVIEW limit is 13. Tasks waiting on Bryan's review walk together in their own REVIEW group in `]s`. Area and project notes keep Review, In Progress, and Next tasks under three separate headings instead of one. No task line changes, no task becomes due or stops being due, and the new headings can be turned on and off without damaging a note.

## Notes

[2026-12-25T18:12:45Z · bob-cli-15m.1.land] DISCOVERED ISSUE: bob-cli's CI and Release runs fail in the package job since 080a0cad1 (bob-cli-16k.1.2), so no version can ship. Error: 'test-only file included; exclude it in Cargo.toml: src/native/freshness/vector_vault.rs'. That commit added the file as a test-only module, and Cargo.toml's exclude list does not name it. Seen in CI runs 51818103354 (787df3594) and 51820322410 (77eacbfde) and Release run 51821458761. The last green CI was a4f45e78c. Reproduce with: just package-check. Found by the bob-cli-15m.1 land agent.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16k.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.land/README.md) | [bob-cli-16k.1](bob-cli-16k.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16k.1.2][1] | Need epic notes and sibling phase context | 1 |
| read-by | [agent:bob-cli-16k.1.5][2] | Notes from upstream phases for walk_ledger | 1 |
| read-by | [agent:bob-cli-16k.1.6][3] | Need sibling phase states and notes | 1 |
| read-by | [agent:bob-cli-16u.1.10][4] | Check whether a phase already copies the task_settle fixtures to bob-plugins | 2 |
| read-by | [agent:research.bob-cli-16m.final][5] | Check overlap between the in-progress REVIEW lane epic and the Ctrl+Enter review design | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16u.1.10/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.bob-cli-16m.final/README.md

<!-- sase:referenced-by:end -->

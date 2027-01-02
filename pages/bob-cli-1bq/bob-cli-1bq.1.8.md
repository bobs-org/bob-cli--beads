# Bead: bob-cli-1bq.1.8 — Capture pickers and completion

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.8` · **Size:** medium
**Created:** 2026-12-31 13:25:47 EST · **Closed:** 2027-01-01 11:53:36 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

pickers: in bob-cli, list parked tasks under their owner in every capture picker and completion, and prove the capture speed budgets still hold.

## Notes

[2027-01-01T16:53:17Z · bob-cli-1bq.1.8] Mac Capture needs no Swift change: rows already show route and section, and it already dims rows with disabled_reason. Checked by reading the source, not by running the app.

[2027-01-01T16:53:25Z · bob-cli-1bq.1.8] PROPOSED FOLLOW-UP: Let a project note capture move a parked task — `- ^id` under a new project note refuses a task in the idea note with move_task_missing (already so before this phase), so the picker leaves parked tasks out. Documented in docs/idea-notes.md "In the pickers".

[2027-01-01T16:53:36Z · bob-cli-1bq.1.8] Every capture picker, Go To, drawers, task IDs, related tasks and completion list a parked task under its owner (section 'ideas › P1') and insert the owner's name; sase_ideas is never a destination. sase tool run check passed (run eac15c7350bf), docs-check passed. Speed: 47 lanes A/B on a clone of the live vault, a65784419 vs this change on ac3f16561; worst p50 +18% (two lanes under 20 ms), gate 20%. Vault-wide pickers use warm caches only; one-note pickers read one more file. On a 10,000-task scratch vault, a pair vs the same tasks in one note: + 21% and & 19% slower, the rest within 11%. Later merges (65532f75f, 5f7ead601) were tested but not re-benched. Mac and Athena not measured.

## Dependencies

- **Blocks:** [bob-cli-1bq.1.11](bob-cli-1bq.1.11.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.4](bob-cli-1bq.1.4.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.8/README.md) | [bob-cli-1bq.1.8](bob-cli-1bq.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3d9c40b`](https://github.com/bobs-org/bob-cli/commit/3d9c40b610c87f572ba3a6997dd4c1180ccecf0a) | feat(capture): list parked tasks under their owner in every picker | [bob-cli-1bq.1.8](bob-cli-1bq.1.8.md) | 2027-01-01 11:54:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.14][1] | See sibling phase notes before drilling | 2 |
| read-by | [agent:bob-cli-1bq.1.8][2] | Check for changes before closing | 2 |
| read-by | [agent:bob-cli-1bq.1.9][3] | Match the sase › ideas label and ranking of the sibling pickers phase | 1 |
| read-by | [agent:bob-cli-1bq.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.9/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->

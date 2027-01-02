# Bead: bob-cli-1bq.1.7 — Project cancel, reopen, and counts

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.7` · **Size:** medium
**Created:** 2026-12-31 13:25:47 EST · **Closed:** 2027-01-01 09:19:07 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

lifecycle: in bob-cli, include idea-note tasks when a project is canceled or reopened, in its open-task count, and when deciding that a project is empty.

## Notes

[2027-01-01T14:19:07Z · bob-cli-1bq.1.7] Cancel, hand-cancel plus sync, reopen, reconcile hold, and cascade clearing all cover tasks in idea notes, for the project and its sub-projects; reopen restores a task in either note. open/shown/today in bob projects list, the #hide rule, the project_finished offer, cancel/close preview counts, and the merge refusal count parked tasks. Ready cap unchanged (main note only); kept-version counts stay per note. Verified on ac3f16561 plus this change: sase tool run check (1c2344fc) and just docs-check pass; new tests in tests/cli/idea_notes_lifecycle.rs plus unit tests (PP37, hold/closure, offer and cue counts). For the card phase: docs say the Project Card uses the bob projects list counts, so N open now includes parked tasks; the plugin source itself was not opened (clone refused for disk space).

## Dependencies

- **Blocks:** [bob-cli-1bq.1.11](bob-cli-1bq.1.11.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.3](bob-cli-1bq.1.3.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.7/README.md) | [bob-cli-1bq.1.7](bob-cli-1bq.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`65532f7`](https://github.com/bobs-org/bob-cli/commit/65532f75fea41f4b9cd6b796983d7bc0dc0aa36f) | feat(projects): cancel, reopen, and count parked tasks with their project | [bob-cli-1bq.1.7](bob-cli-1bq.1.7.md) | 2027-01-01 09:20:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.14][1] | See sibling phase notes before drilling | 2 |
| read-by | [agent:bob-cli-1bq.1.7][2] | Check for changes before closing | 2 |
| read-by | [agent:bob-cli-1bq.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->

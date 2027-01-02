# Bead: bob-cli-1bq.1.6 — Project rules in the plugins

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.6` · **Size:** medium
**Created:** 2026-12-31 13:25:46 EST · **Closed:** 2027-01-01 04:33:03 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

plugin_projects: in bob-plugins, add the owner lookup twin and use it for project blocking, recovery, keep-moving offers, and link checks.

## Notes

[2027-01-01T09:32:42Z · bob-cli-1bq.1.6] PROPOSED FOLLOW-UP: bob-plugins has 3 unit tests that fail on the clean tree — at 42f138cd: "scope helpers: empty copy, key label, close badges, done/ paths", "closed rows wear close badges and Archived, and stay full contrast", and "the fallback fixture matches bob-cli output for the three-reserved config" (runs into a 300 s limit). They fail the same way with this phase applied.

[2027-01-01T09:32:53Z · bob-cli-1bq.1.6] PROPOSED FOLLOW-UP: navigation still writes a sub-project target of ^prj into [dependsOn::] — docs/task-dependencies.md says a target in any descendant note is never projected, but projectResolvedTargets in bob-plugins 216-project-dependency-stage.js leaves out only the project note and (new here) its own idea note. Found by reading the code; reconcile should repair the field on its next run.

[2027-01-01T09:33:03Z · bob-cli-1bq.1.6] Project rules in bob-plugins now span a project and its idea note. One lookup twin in task-status-cycler, bob-navigation-hotkeys, block-id-prompt and bob-ledger-tools passes the bob-cli owners and idea_notes vectors. Blocking, recovery, offers, keep-moving, schedule and depends-on cascades, picker guards and the link check cover both notes; a ^prj never waits on its own parked task; new block IDs avoid the partner note. Verified: unit suites fail only the 3 tests that also fail on the clean tree, perf suite 75/75, docs checks pass in both repos (BOB_BIN = installed bob, no Rust changed), bob plugins sync deployed. Compared with the blocking phase's (1.3) uncommitted diff and the gates phase's (1.5) rules, neither landed yet.

## Dependencies

- **Depends on:** [bob-cli-1bq.1.2](bob-cli-1bq.1.2.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.9](bob-cli-1bq.1.9.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.6/README.md) | [bob-cli-1bq.1.6](bob-cli-1bq.1.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d94f274`](https://github.com/bobs-org/bob-cli/commit/d94f274551a8cd8ed83b0d90bb3d2b87d6092174) | docs(idea-notes): say how the plugins treat an idea note | [bob-cli-1bq.1.6](bob-cli-1bq.1.6.md) | 2027-01-01 04:34:06 EST |
| bob-plugins | [`bob-plugins@ad97b49`](https://github.com/bobs-org/bob-plugins/commit/ad97b49280c67a615d55648ca092210615f86c9d) | feat(idea-notes): treat a project and its idea note as one project | [bob-cli-1bq.1.6](bob-cli-1bq.1.6.md) | 2027-01-01 04:34:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.14][1] | See sibling phase notes before drilling | 2 |
| read-by | [agent:bob-cli-1bq.1.6][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-1bq.1.8][3] | label and lookup conventions in plugins | 1 |
| read-by | [agent:bob-cli-1bq.1.9][4] | Prior plugin phase notes and API for owner settings | 1 |
| read-by | [agent:bob-cli-1bq.1.land][5] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.8/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.9/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->

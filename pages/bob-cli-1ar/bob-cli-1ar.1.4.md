# Bead: bob-cli-1ar.1.4 — Spotlight, steady hand-off, and the waiting row

[Bead Pages](../README.md) / [bob-cli-1ar.1](bob-cli-1ar.1.md) / bob-cli-1ar.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ar--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.md) · **Assignee:** `bob-cli-1ar.1.4` · **Size:** medium
**Created:** 2026-12-30 01:31:32 EST · **Closed:** 2026-12-31 06:09:33 EST
**Plan:** [202612/capture\_one\_item.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_one_item.md)

## Description

spotlight: in bob-mac-capture, light the aimed item and dim the others, hold the picture steady while one item is sent, show the waiting row when Bob asks something, and add the Edit menu item and docs.

## Notes

[2026-12-31T04:12:57Z · bob-cli-1ar.1.4--3] PROPOSED FOLLOW-UP: bob-mac-capture `just docs-check` runs from two workspaces at once share the cache clone in ~/.cache/bob-mac-capture-docs/bob-cli with no lock, so one run can fail lint on the other checkout's pages. Seen 2026-12-31: "copied page is missing from expanded nav" for duplicate-task.md, a page only the bob-cli_14 workspace had. A rerun passed. A lock or a per-workspace mount directory would fix it.

[2026-12-31T04:13:10Z · bob-cli-1ar.1.4--3] Mac CI run 52888770375 failed only on CaptureNamedTemplateShelfTests.testTheSameKeysOpenTheLastTaskWhenEveryTaskExists. The cause is a race that predates this phase: a template list read begun before Bob's answer about one template could land after it and overwrite it. Fixed in TaskTemplateStore with a new regression test, as part of this phase's change.

[2026-12-31T11:09:33Z · bob-cli-1ar.1.4--a] Landed as bob-mac-capture aff4a3d8 on origin/master. macos-ci-check --landed passed on that exact commit: run 52946876133, every required job and step green, including both test shards, lint, bundle and launch smoke test.

## Dependencies

- **Depends on:** [bob-cli-1ar.1.3](bob-cli-1ar.1.3.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1ar.1.5](bob-cli-1ar.1.5.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ar.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.1.4.md) | [bob-cli-1ar.1.4](bob-cli-1ar.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@aff4a3d`](https://github.com/bobs-org/bob-mac-capture/commit/aff4a3d8d51b94e75df18944a879bee1a9e49a01) | feat(capture): light the item Control-G will send and hold the panel still | [bob-cli-1ar.1.4](bob-cli-1ar.1.4.md) | 2026-12-31 05:19:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ar.1.4--9][1] | Check for new instructions before landing the phase | 1 |
| read-by | [agent:bob-cli-1ar.1.5][2] | Check completed sibling phase notes and commits | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.1.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ar.1.5/README.md

<!-- sase:referenced-by:end -->

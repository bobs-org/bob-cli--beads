# Bead: bob-cli-183.1.1 — The link planner and bob agents today

[Bead Pages](../README.md) / [bob-cli-183.1](bob-cli-183.1.md) / bob-cli-183.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-183.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-183.plan.md) · **Assignee:** `bob-cli-183.1.1` · **Size:** medium
**Created:** 2026-12-26 16:16:11 EST · **Closed:** 2026-12-26 22:32:46 EST
**Plan:** [202612/agent\_task\_today\_links\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_task_today_links_1.md)

## Description

today_links: build the one planner that decides whether and where an agent task links into today, the once-a-day receipt, and the `bob agents today` command.

## Notes

[2026-12-27T01:44:30Z · bob-cli-183.1.1] HANDOFF for pickup_link, capture_link and the plugin phases: the planner is agents::today::plan(&TodayInput) with DayLink::text(written) for the shared words and Standing::of(...) for the Blocked-first check. It only plans: pass one snapshot, then write under snooze shell::acquire/install as agents/today_cli.rs does (one replan, else deferred). The receipt is agents::today_receipt::{had, record}; record only after the vault write lands. Its Recorder has Pickup and Task; the capture phase adds a Capture variant. Vectors to copy: tests/fixtures/agent_today/vectors.json (44 cases). Rule and JSON: docs/agents.md section "Today links" (#today).

[2026-12-27T01:44:41Z · bob-cli-183.1.1] PROPOSED FOLLOW-UP: decide what the today planner says for a task held only by relations.agent_wait_labels — commit f70364193 landed during this phase and lets a label such as "starts after" hold an agent without making the task Blocked. The planner treats such a task as open, so it answers linked, not blocked. bob agents today is unaffected (it lists tasks already picked up), but capture_link could link a held task into today before its agent can start.

[2026-12-27T03:32:32Z · bob-cli-183.1.1] PROPOSED FOLLOW-UP: flaky lib test native::snapshots::keep::tests::an_unrelated_record_edit_keeps_a_version_but_reprints_nothing — failed once in a full `cargo test --lib` under load (reading_copy_failed: "copy PDF /tmp/bob-prose-reading-<pid>-<nanos>/stamped.pdf to temporary file .../xlib/notes/.eat_section_inner_261215.pdf.<pid>.tmp: No such file or directory"), then passed 6 of 6 module reruns and the next full lib run on the unchanged tree. No bead found for it. Not caused by this phase, which does not touch snapshots.

[2026-12-27T03:32:38Z · bob-cli-183.1.1] Known flake seen, already tracked by bob-cli-hr: ref_library extra_pass_and_additive_id_resolution_agree_on_the_fixture failed once under load and passed 5 of 5 alone.

[2026-12-27T03:32:46Z · bob-cli-183.1.1] Added the today planner, the once-a-day receipt, and `bob agents today` (-w, -t, -q, -f json), with 44 shared vectors in tests/fixtures/agent_today/vectors.json, 14 CLI tests, and the "Today links" section in docs/agents.md. Verified: `sase tool run check` passed (run efd6cc419089f50258d4804f026c1efa) on base f70364193. After merging later upstream commits up to c07e05304, the whole lib target (11463 passed, on the third run; two unrelated flakes are in the notes), the whole cli target (5960 passed), just docs-check and cargo fmt passed; clippy and the other test binaries were not rerun on that base. just package-check passed before those merges. On the real vault only the read-only list was run, never -w. bob-cli-181 had not landed, so no rebase on it.

## Dependencies

- **Blocks:** [bob-cli-183.1.2](bob-cli-183.1.2.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-183.1.3](bob-cli-183.1.3.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-183.1.6](bob-cli-183.1.6.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-183.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.1/README.md) | [bob-cli-183.1.1](bob-cli-183.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`72f6cad`](https://github.com/bobs-org/bob-cli/commit/72f6cad1f1fd89ebce3f1633e6ff93a8e9bef790) | feat(agents): list and link the tasks agents picked up today | [bob-cli-183.1.1](bob-cli-183.1.1.md) | 2026-12-26 22:33:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-183.1.1][1] | check notes | 3 |
| read-by | [agent:bob-cli-183.1.2][2] | See what the link planner phase delivered | 1 |
| read-by | [agent:bob-cli-183.1.3][3] | Need what the link planner phase landed | 1 |
| read-by | [agent:bob-cli-183.1.4][4] | Sibling phase notes for capture_home | 1 |
| read-by | [agent:bob-cli-183.1.6][5] | Sibling phase notes for the task_card phase | 1 |
| read-by | [agent:bob-cli-183.1.7][6] | Sibling phase notes for the finish phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.7/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-183.1.3 — Link when Capture adds the tag

[Bead Pages](../README.md) / [bob-cli-183.1](bob-cli-183.1.md) / bob-cli-183.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-183.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-183.plan.md) · **Assignee:** `bob-cli-183.1.3` · **Size:** medium
**Created:** 2026-12-26 16:16:13 EST · **Closed:** 2026-12-27 00:26:01 EST
**Plan:** [202612/agent\_task\_today\_links\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_task_today_links_1.md)

## Description

capture_link: link every task a capture newly tags `#agent` in the same write, and report the outcome in previews, JSON and the terminal.

## Notes

[2026-12-27T05:25:30Z · bob-cli-183.1.3] Bench (release builds, base 72f6cad1f → this phase, p50 / p95 ms, athena under load ~35).
Vault, read-only, 15 runs, small prewarmed cache: dry-run-plain 9.5/11.3 → 10.0/10.5 · routed 9.9/13.0 → 10.5/13.0 · typed 20.0/28.7 → 20.7/22.4 · start 26.4/33.3 → 25.6/31.3 · link 49.8/65.6 → 48.1/51.6 · relation-label 77.8/95.7 → 77.8/82.2.
Throwaway vault, 1,500-line note, 25-30 runs: existing task + %o:agent 59.6/66.0 → 94.5/108.8 · new task + %o:agent 46.2/54.6 → 76.7/88.3 · %o:off 67.1/77.2 → 71.9/87.8 · plain note 63.8/76.8 → 57.4/65.2 · dry-run-note-edit with %o:agent and a note (no day note, so deferred) 69.9/89.3 → 83.3/91.4, without the tag 55.3/63.5 → 57.3/65.2.
Lane cost: only a draft that newly tags #agent pays, about 30-35 ms. That is over 20% for those drafts, because they now also plan a link: a hand link (@work:ship) costs 91.2/105.0 in the same vault. All stay under the 150 ms settled-preview budget; drafts without the tag are level.

[2026-12-27T05:25:42Z · bob-cli-183.1.3] Handoff for capture_home (bob-cli-183.1.4):
- src/native/capture/agent_links.rs is the step. link_tagged_tasks runs in plan.rs after apply_inbox_routes and plan_mention_mirrors, before type agreement. follow_renames then fixes Pomodoro names.
- agent_todos::newly_armed is the shared list of newly tagged tasks; NoteEdit::mentions_agent and adds_agent_line are its cheap gate. planner.task_lineage(draft) can be read mid-plan.
- AgentHandoffJson.needs is a Vec<serde_json::Value> that is always empty. Give it a real type there.
- A tagged task without a block ID gets no day_links row today, and an inbox task is linked by its inbox path unless the same draft moves it.
- GRAMMAR_REVISION is unchanged. The JSON contract is docs/agents.md#today-capture; docs/reference/json-capture.md is at its word cap, so add detail there and not on that page.

[2026-12-27T05:25:48Z · bob-cli-183.1.3] PROPOSED FOLLOW-UP: An inbox move leaves a stale link in today when -b and BOB_DAY_FILE are relative paths — `bob capture -b ./vault -i 1=work -- "@mac_inbox:mv"` moves the task but today keeps [[mac_inbox#^mv]]; absolute paths repair it. Reproduced on the base build (72f6cad1f), so this phase did not cause it. With %o:agent in the same draft it also leads to a second link.

[2026-12-27T05:25:54Z · bob-cli-183.1.3] PROPOSED FOLLOW-UP: scripts/dev/bench_capture copies the whole live Bob cache for each binary — it is 3.3 GB on athena, so a vault run spends minutes copying before it times anything. Workaround: set XDG_CACHE_HOME to a small prewarmed directory. It should copy only what the lanes read.

[2026-12-27T05:26:01Z · bob-cli-183.1.3] Verified: sase tool run check passed (run ced66a0bd58624c41d7e50232bb0198a: fmt, clippy, all tests). After fast-forwarding to 9fa6f6ee0, the tick, agents, capture, snooze, tags, help and docs_reference suites and just docs-check passed again. 18 new CLI tests in tests/cli/capture/agent_links.rs cover new and existing tasks, notes and recipes, own destinations, blocked, snoozed and closed-Pomodoro tasks, untouched edits, the agent refusal, receipts, inbox moves, renames, and that a preview matches its capture. Bench is in the notes.

[2026-12-27T05:26:16Z · bob-cli-183.1.3] Correction to the close note: tests/cli/capture/agent_links.rs has 17 new CLI tests, not 18.

## Dependencies

- **Depends on:** [bob-cli-183.1.1](bob-cli-183.1.1.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-183.1.4](bob-cli-183.1.4.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-183.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.3/README.md) | [bob-cli-183.1.3](bob-cli-183.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d536b97`](https://github.com/bobs-org/bob-cli/commit/d536b97c1725dffa338b5f4d6febf8c8ca66dbeb) | feat(capture): link a task into today when you tag it #agent | [bob-cli-183.1.3](bob-cli-183.1.3.md) | 2026-12-27 00:27:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-183.1.3][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-183.1.4][2] | Need the bench method and numbers the previous phase recorded | 3 |
| read-by | [agent:bob-cli-183.1.6][3] | Sibling phase notes for the task_card phase | 1 |
| read-by | [agent:bob-cli-183.1.7][4] | Sibling phase notes for the finish phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.7/README.md

<!-- sase:referenced-by:end -->

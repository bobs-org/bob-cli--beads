# Bead: bob-cli-183.1.4 — No agent tag without a home and a block ID

[Bead Pages](../README.md) / [bob-cli-183.1](bob-cli-183.1.md) / bob-cli-183.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-183.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-183.plan.md) · **Assignee:** `bob-cli-183.1.4` · **Size:** medium
**Created:** 2026-12-26 16:16:14 EST · **Closed:** 2026-12-27 02:20:54 EST
**Plan:** [202612/agent\_task\_today\_links\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_task_today_links_1.md)

## Description

capture_home: report what a tagged task is missing, refuse the real write until it is answered, and move an inbox task before it is tagged and linked.

## Notes

[2026-12-27T07:19:45Z · bob-cli-183.1.4] Bench (release builds, base d536b97c1 → this phase, dry run, p50 / p95 ms, 25 interleaved runs, athena at load ~15, throwaway vault: 1,500-line work.md, 60-task inbox, 400 other notes).
Without the tag: plain 10.7/12.1 → 10.5/12.1 · routed 24.4/27.8 → 24.5/27.1 · link 42.4/51.2 → 42.6/49.8 · note edit 29.7/32.6 → 30.0/36.1.
With the tag: nothing missing 43.8/48.6 → 49.8/61.3 · existing task 52.0/58.8 → 56.1/66.6 · no home and no name 10.9/12.0 → 12.0/14.2 · no name 28.8/33.8 → 37.8/42.5 · in an inbox list 11.2/14.2 → 11.7/14.7 · task in an inbox 17.6/19.7 → 22.4/27.4.
Lane cost: only a draft that newly tags #agent pays, up to about 9 ms. "No name" (+31%) and "task in an inbox" (+27%) are over 20%: the first reads the note's used IDs and parses the draft again to test the splice, the second lists the destinations. All stay far under the 150 ms settled-preview budget.

[2026-12-27T07:19:52Z · bob-cli-183.1.4] Handoff for mac_card (bob-cli-183.1.5):
- Contract: docs/agents.md#today-capture (needs[], splice), docs/capture.md#agent-homes (rules, order of questions), docs/capture.md#routing-inbox-tasks-out (`required`).
- A dry run lists agent_handoff.needs[]: item, line, title, missing (["home"], ["block_id"], or ["home","block_id"]), home, suggestions, splice {range {start,end} in UTF-8 bytes, before, after}, text (the quiet preview line without its key hint). Every key is always there; home and splice can be null, suggestions can be empty.
- Apply: replace range with before + answer + after. The answer is HOME, BLOCK-ID, or HOME^BLOCK-ID (no @ in front), by what is missing. Ranges are for that draft only: apply one, dry-run again, take the next. In an inbox list the splice covers the whole list, because the task leaves it.
- splice is null for templates, for --route, for a list with a fence in it, and for a subtask whose item sits in an inbox. Show `text` and let Bryan type.
- Names once the home is chosen: suggestions[] is filled only when the home is already known. Otherwise splice HOME^ and ask capture-complete there.
- A real run fails with exit 2, code agent_home_required, and agent_home_required.items[] (same objects). The error text is several lines and ends with the finished command.
- Inbox task: inbox_route.candidates[].required is true and is absent otherwise. "N=" and "keep" fail with inbox_route_refused, in a dry run too. With --require-inbox-route-choice the app still gets inbox_route_choice_required, after the needs are answered. Without it a pending required task gives agent_home_required, and that error carries inbox_route.
- Order: agent_request_refused, agent_home_required, pull-in, inbox, mail, question, TODO.
- GRAMMAR_REVISION is 64. The parser is unchanged.
- Limit: an #agent that only a %c clipboard brings in is not asked about, since the draft does not type it.

[2026-12-27T07:19:57Z · bob-cli-183.1.4] PROPOSED FOLLOW-UP: Suggested block IDs break words at accented letters — 'Répare' suggests ^r-pare instead of ^repare, because suggest_ids drops the letter. It did so before this phase; the new agent card makes these suggestions more visible.

[2026-12-27T07:20:54Z · bob-cli-183.1.4] Verified on the final tree at base d536b97c1: 'sase tool run check' passed (run 44b12cebcb51adfc32f82f810baa39bd), 'just docs-check' passed, and 13 new CLI tests in tests/cli/capture/agent_needs.rs cover each missing home/block ID combination, lists, several items, recipes, template and --route, the inbox move + tag + link in one write, the refused keep, and the order of questions. A probe of about 80 drafts in throwaway vaults found every suggested splice landing correctly and nothing asked twice. Release bench: untagged drafts level with base; newly tagged drafts up to about 9 ms slower (worst p50 56 ms, budget 150 ms). Known limit: an #agent that only a %c clipboard brings in is not asked about.

## Dependencies

- **Depends on:** [bob-cli-183.1.3](bob-cli-183.1.3.md) ✓ · ⧖ 2026-12-26
- **Blocks:** [bob-cli-183.1.5](bob-cli-183.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-183.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.4/README.md) | [bob-cli-183.1.4](bob-cli-183.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ecb4316`](https://github.com/bobs-org/bob-cli/commit/ecb4316d5c2ed0a3b03c43307c6f6513fe970781) | feat(capture)!: ask for a home and a block ID before tagging #agent | [bob-cli-183.1.4](bob-cli-183.1.4.md) | 2026-12-27 02:22:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-183.1.3][1] | See what the next phase needs from this one | 1 |
| read-by | [agent:bob-cli-183.1.4][2] | Confirm nothing changed before closing | 3 |
| read-by | [agent:bob-cli-183.1.6][3] | Sibling phase notes for the task_card phase | 1 |
| read-by | [agent:bob-cli-183.1.7][4] | Sibling phase notes for the finish phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.7/README.md

<!-- sase:referenced-by:end -->

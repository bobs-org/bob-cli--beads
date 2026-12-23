# Bead: bob-cli-13p.6 — Ask before Obsidian arms a task with TODOs

[Bead Pages](../README.md) / [bob-cli-13p](README.md) / bob-cli-13p.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.kg--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.kg.md) · **Assignee:** `bob-cli-13p.6` · **Size:** medium
**Created:** 2026-12-22 16:25:56 EST · **Closed:** 2026-12-22 23:54:53 EST
**Plan:** [202612/task\_todos\_2.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_todos_2.md)

## Description

card: add a reusable confirmation to Bob Navigation Hotkeys, guard Tags and Delegate inside the write, and keep refused Bob Mail drafts editable.

## Notes

[2026-12-23T04:54:00Z · bob-cli-13p.6] HANDOFF: api.agentTodoGuard v1 (bob-navigation-hotkeys 2.124.0) is ready for later phases; docs in bob-plugins docs/develop/plugin-apis.md. Call confirm(request, {openingKeys, recipe}) before the write, then verify(approval, request) on the exact bytes inside the editor transaction or vault.process callback, even when asked is false. Find each task line again for verify; a stale line can point at another task. Pass in openingKeys only the key that is really down: a key listed there is ignored until its keyup. confirmReport(agent_todo report) returns the digest for --agent-todos. gesture is arm or reopen.

[2026-12-23T04:54:15Z · bob-cli-13p.6] PROPOSED FOLLOW-UP: docs lint fails on bob-cli master because docs/reference/configuration.md has 6007 words (cap 6000) — came in with 0fc71094b; reproduces without this phase, stops just docs-check at the lint stage. Every later docs gate passes once that page is a few words shorter (checked in a scratch clone).

[2026-12-23T04:54:27Z · bob-cli-13p.6] PROPOSED FOLLOW-UP: Task Card Tags footer keeps saying "nothing to apply" after a tag is staged — refreshTaskCardTagsStageModel in src/354-picker-task-card-tags-stage.js passes new footerHints only when resultsEl is missing, so the live card never shows "apply 1 change". Seen in real Obsidian; same code on the base (89887cad).

[2026-12-23T04:54:36Z · bob-cli-13p.6] PROPOSED FOLLOW-UP: Mail Close Card treats a bare modifier press as "keep open" — MailCloseCardModal.handleKey (src/062) has no modifier check, so pressing Shift for Y, or Ctrl/Cmd for its open shortcut, closes the card first. Found by reading the code, not reproduced. AgentTodoCardModal (src/065) ignores bare modifiers and can be the model.

[2026-12-23T04:54:44Z · bob-cli-13p.6] PROPOSED FOLLOW-UP: bob-plugins npm run test:perf misses CPU budgets on a busy apollo (load 9-17) — test-editor-update-cpu-performance.cjs fails on the clean base 89887cad too (3 failures there, 1 with this change, same run), including the newer "task TODO marks cost one text check per document version" test; the api.taskLinks and nav tree budgets missed once and passed on rerun. Related: bob-cli-w5, bob-cli-pg, bob-cli-z7.

[2026-12-23T04:54:53Z · bob-cli-13p.6] Tags and Delegate now ask before arming a task with TODOs, and recheck the exact text at the write. Shipped as bob-navigation-hotkeys 2.124.0 (api.agentTodoGuard v1) and bob-mail 0.3.1. Verified on the final build over 89887cad: unit suite 13982 pass, 0 fail, 9 skipped; the cargo-backed task-tags file 17 pass using a prebuilt bob; 14/14 manifests valid; 11/11 real-Obsidian cases on athena (Enter, Esc, q and outside click keep the draft, y arms, one undo, recipe folded in, stale note refused), with light, dark and forced-colors screenshots checked. Bob Mail refusal is covered by a unit test with bob's real refusal text, not in real Obsidian. Docs gate passes except a budget failure already on bob-cli master (noted). test:perf misses CPU budgets under load on the clean base too (noted). bob plugins sync ran without -F and the vault copies match.

## Dependencies

- **Depends on:** [bob-cli-13p.2](bob-cli-13p.2.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13p.4](bob-cli-13p.4.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13p.7](bob-cli-13p.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13p.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md) | [bob-cli-13p.6](bob-cli-13p.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@8d758df`](https://github.com/bobs-org/bob-plugins/commit/8d758df88817dfd327b4ce52857148f5243aaddc) | feat(task-card): ask before arming a task that has TODOs | [bob-cli-13p.6](bob-cli-13p.6.md) | 2026-12-22 23:55:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13p.11][1] | Need sibling phase notes for acceptance | 1 |
| read-by | [agent:bob-cli-13p.5][2] | Check whether the concurrent phase touches the same plugin fragments | 1 |
| read-by | [agent:bob-cli-13p.6][3] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-13p.7][4] | Prior phase notes for context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.7/README.md

<!-- sase:referenced-by:end -->

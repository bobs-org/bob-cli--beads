# Bead: bob-cli-18w.1.9 — Alt+Enter on the Send card

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.9` · **Size:** small
**Created:** 2026-12-27 13:49:18 EST · **Closed:** 2026-12-27 21:35:16 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

## Description

send-demote: let Alt+Enter on a task row of the Ctrl+Shift+M picker demote instead of merge when bob allows it, and say why when it does not. Enter still merges.

## Notes

[2026-12-28T01:24:51Z · bob-cli-18w.1.9] PROPOSED FOLLOW-UP: Keep Obsidian test sockets short on Linux — npm run test:e2e:send-task twice failed to start Obsidian with the long SASE TMPDIR. Chromium logged FATAL process_singleton_posix.cc:337 Socket path too long for scoped_dir…/SingletonSocket. Running just the Obsidian child with TMPDIR=$XDG_RUNTIME_DIR passed twice, keeping the scratch vault and profile on disk. Consider a shared harness fix.

[2026-12-28T01:29:12Z · bob-cli-18w.1.9] PROPOSED FOLLOW-UP: Confirm the #agent tag fallback mismatch on bob-cli-18x — the clean bob-plugins b4bc37c6 export and my tree both fail scripts/test-ledger-tools-task-tags.cjs:180 with the old fallback description versus the current CLI text.

[2026-12-28T01:29:19Z · bob-cli-18w.1.9] PROPOSED FOLLOW-UP: Make the task template watch test wait reliably — scripts/test-task-templates-store.cjs:225 (a config that an editor replaces is noticed) is cancelled with a pending Promise after the event loop drains on both clean bob-plugins b4bc37c6 and my tree with Node 20.19.2.

[2026-12-28T01:32:31Z · bob-cli-18w.1.9] PROPOSED FOLLOW-UP: Add evidence to the plugin CPU budget issues bob-cli-w5 and bob-cli-vi — the synthetic editor typing test exceeded 12.5 ms on both clean b4bc37c6 (12.76 and 13.05 ms) and this branch (14.02 ms). The 8,000-file tree index took 32.27 ms against 30 ms during npm test, then passed in isolation on both trees.

[2026-12-28T01:36:24Z · bob-cli-18w.1.9] PROPOSED FOLLOW-UP: Investigate the intermittent agent-mark viewport timing failure — scripts/test-ledger-tools-task-link-agent-marks-performance.cjs:88 passed on the first full plugin run, missed with a 25.8 ms keystroke rebuild on the second, and passed alone on both the final tree and b4bc37c6. No Ledger Tools code changed.

[2026-12-28T02:35:16Z · bob-cli-18w.1.9] Verified Alt+Enter on one Send task row runs bob task demote --into, previews the ID, drops, renames or refusal, follows the row and undoes both notes. Enter still merges and ineligible rows ignore Alt+Enter. Passed 184 focused tests, real Obsidian scratch-vault Send scenarios in light and dark, npm run docs:check (450 tests), and sase tool run check (34d01a39db013c81073578c5490958ac). Rebuilt and synced bob-navigation-hotkeys, confirmed up to date. Full npm test has only the unrelated clean-base failures and intermittent timing issues recorded above. No epic symbols remain.

## Dependencies

- **Blocks:** [bob-cli-18w.1.11](bob-cli-18w.1.11.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-18w.1.12](bob-cli-18w.1.12.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18w.1.8](bob-cli-18w.1.8.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.9/README.md) | [bob-cli-18w.1.9](bob-cli-18w.1.9.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7475673`](https://github.com/bobs-org/bob-cli/commit/74756731720ac0de9f80b5db054b547463b9425e) | docs(tasks): explain how to choose a requirement owner in the Send card | [bob-cli-18w.1.9](bob-cli-18w.1.9.md) | 2026-12-27 21:36:39 EST |
| bob-plugins | [`bob-plugins@caef84e`](https://github.com/bobs-org/bob-plugins/commit/caef84ee63cef6176569d03c69eb04b3ab082dfa) | feat(navigation): demote one task with Alt+Enter in the Send card | [bob-cli-18w.1.9](bob-cli-18w.1.9.md) | 2026-12-27 21:37:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-18w.1.12][1] | Check prior clean-base evidence for the plugin template watcher test and existing follow-up IDs | 1 |
| read-by | [agent:bob-cli-18w.1.9][2] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.12/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.9/README.md

<!-- sase:referenced-by:end -->

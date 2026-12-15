# Bead: bob-cli-t2.8 — Obsidian post-gesture prompts

[Bead Pages](../README.md) / [bob-cli-t2](README.md) / bob-cli-t2.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j6.md) · **Assignee:** `bob-cli-t2.8` · **Size:** small
**Created:** 2026-12-02 13:32:21 EST · **Closed:** 2026-12-02 17:59:01 EST
**Plan:** [202612/gap\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)

## Description

obsidian_prompts: ask after Ctrl+Enter closes and start snippets via `bob gaps offer`, with dismissal memory and older-bob detection.

## Notes

[2026-12-02T22:58:48Z · bob-cli-t2.8] PROPOSED FOLLOW-UP: bob-plugins docs:check word budgets over cap in docs/reference/configuration.md, json-outputs.md, plugins/bob-ledger-tools.md, plugins/bob-navigation-hotkeys.md, vault-format.md (6044-6117 words vs 6000 cap); pre-existing on the clean base tree, none of these files touched by t2.8

[2026-12-02T22:58:53Z · bob-cli-t2.8] Sync state: task-status-cycler deployed to the vault; bob-ledger-tools deploy refused (workspace 24 agent still running with uncommitted build at 872f2fd, per AGENTS.md no -F). Deployed combo degrades gracefully: cycler requires gapNotes v2 and stays silent on the vaults v1 API. Land agent: re-run bob plugins sync once workspace 24 lands.

[2026-12-02T22:59:01Z · bob-cli-t2.8] Obsidian post-gesture gap-note prompts shipped: BLT gapNotes v2 (offerForLine, per-session dismissal memory with threshold re-offer rule, snippet hook with caret restore) + cycler close hook (save, relocate closed row, offer, open). Tests: 31 pass across 3 files (16 new prompt tests); 188-test neighbor run green; build:check and docs inventory green. Vault: task-status-cycler synced; bob-ledger-tools sync blocked by workspace-24 in-flight deploy (no -F per AGENTS.md), graceful via v2 guard.

## Dependencies

- **Depends on:** [bob-cli-t2.7](bob-cli-t2.7.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t2.9](bob-cli-t2.9.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t2.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.8/README.md) | [bob-cli-t2.8](bob-cli-t2.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@861186f`](https://github.com/bobs-org/bob-plugins/commit/861186f748d39c29ee5331442682c50c03e3bf40) | feat(gaps): offer gap-note prompts on start and late pomodoro close | [bob-cli-t2.8](bob-cli-t2.8.md) | 2026-12-02 18:04:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t2.8][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-t2.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md

<!-- sase:referenced-by:end -->

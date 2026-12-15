# Bead: bob-cli-y6.11.1.1 — Plugin births write created\_at

[Bead Pages](../README.md) / [bob-cli-y6.11.1](bob-cli-y6.11.1.md) / bob-cli-y6.11.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.11.md) · **Assignee:** `bob-cli-y6.11.1.1` · **Size:** medium
**Created:** 2026-12-15 00:53:32 EST · **Closed:** 2026-12-15 01:30:18 EST
**Plan:** [202612/plugin\_instant\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_instant_writers.md)

## Description

plugin-birth-writers: add the shared instant-writer twin and the `api.taskInstants` accessors in the cycler and nav, then write `created_at` from one clock sample at the `O` open line, promote, the `#task` snippet, Task Split, and project seed (child bullets and req seeds), with the reversal per `reversal_minute`; tests, docs, build, deploy.

## Notes

[2026-12-15T06:29:49Z · bob-cli-y6.11.1.1] PROPOSED FOLLOW-UP: Same-note Task Split gesture rolls back after writing — bob-plugins nav `applyTaskSplitSameNote` (653-plugin-task-split.js) takes `stagedTaskText` from `taskSplitLines(after)`, which keeps the trailing `\n`, so `navTaskSettleLineBlockId` returns "" and `resolveNavTaskIdentity` text never matches; the gesture shows "Split task anchor could not be resolved; the split was rolled back". Reproduced on the clean base 0e1378b8 with a passthrough `applyNavSettledEditorWrite` (`- [ ] #task Upgrade … ^upgrade` / `  - Ping Alice …`, cursor line 1). Independent of the birth minute; confirm live in Obsidian and strip the ending before the anchor lookup.

[2026-12-15T06:29:54Z · bob-cli-y6.11.1.1] PROPOSED FOLLOW-UP: Promote stays date-only when the bullet already carries a Tasks field after its text (e.g. `- Pay rent [due:: 2026-12-20]`): per plan the companion rides the single end-of-line `[created::]` edit, which lands inside the Tasks suffix, so the resolver refuses and promotion falls back to date-only (valid, never wrong). Placing `created_at` through `api.taskInstants.place` as a second edit (with cursor mapping) would cover it.

[2026-12-15T06:30:00Z · bob-cli-y6.11.1.1] PROPOSED FOLLOW-UP: bob-plugins docs/bob-ledger-tools.md (~5997 lint words) and docs/bob-navigation-hotkeys.md (~6000) sit at the 6000-word reference cap, so the `#task` snippet, Task Split/carry, and project-seed birth minutes are documented only in bob-cli contracts (docs/task-instants.md §Rollout, docs/task-split.md, docs/task-requirements.md) and docs/task-status-cycler.md; a trim of those two reference pages would let them mention it.

[2026-12-15T06:30:05Z · bob-cli-y6.11.1.1] PROPOSED FOLLOW-UP: Shared fixture READMEs drift (pre-existing, not touched here): bob-cli tests/fixtures/task_cancel/README.md and tests/fixtures/relation_complete/README.md differ from the bob-plugins nav copies (vectors.json identical); task_split, offer_close, mail_close, req_close are byte-identical. The land agent check "every shared fixture byte-identical" will flag these; recopy from bob-cli master.

[2026-12-15T06:30:18Z · bob-cli-y6.11.1.1] Verified: twin task-status-cycler/src/023-task-instant-writers-twin.js copied byte-for-byte to nav 017 (cmp test scripts/test-task-instant-writers-twin.cjs); getTaskInstantsApi (taskInstants v>=1, all members) + overridable getWitnessClock in cycler mixin 199e and nav mixin 689b. created_at written from one clock sample by O (fixed template, caret after '#task ', untouched scaffold still prunes), promote (single created edit, kept only when resolve reads M back), ledger-tools #task snippet (kept only when the resulting line resolves), Task Split + req carry (request.minute + options.taskInstants), project seed (non-task child bullets and req seeds via place); reversal untouched (reversal_minute=date_only). scripts/test-task-instant-birth-writers.cjs (22) + a promotion gesture test assert every written line through the real ledger-tools taskInstants: same-day valid, API missing byte-identical, other-day date-only, recurring no created_at, kept date no companion, caret unchanged. Gates: npm test 12372 pass/0 fail + perf 48/48 (bundle budgets in), npm run docs:check pass, bob-cli just docs-check pass; fragments <=1000 lines; task_split fixture byte-identical to bob-cli master and untouched; bob plugins sync deployed ledger-tools, nav, cycler on athena. bob-cli docs: task-instants witness table (project seed child bullets and req seeds; project->task reversal under reconstructions) and Rollout writers; task-split and task-requirements birth lines. Four PROPOSED FOLLOW-UP notes recorded.

## Dependencies

- **Blocks:** [bob-cli-y6.11.1.2](bob-cli-y6.11.1.2.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.11.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.1/README.md) | [bob-cli-y6.11.1.1](bob-cli-y6.11.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f76b471`](https://github.com/bobs-org/bob-cli/commit/f76b4714c76f514dd6f16bb40495e273f4816138) | docs(task-instants): list the plugin birth writers that stamp created\_at | [bob-cli-y6.11.1.1](bob-cli-y6.11.1.1.md) | 2026-12-15 01:31:26 EST |
| bob-plugins | [`bob-plugins@2908114`](https://github.com/bobs-org/bob-plugins/commit/29081149a6206f73de8394178308ae4bee357de6) | feat(tasks): stamp witnessed birth minutes from plugin task births | [bob-cli-y6.11.1.1](bob-cli-y6.11.1.1.md) | 2026-12-15 01:32:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.11.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.11.1.2][2] | check sibling phase notes and what landed | 2 |
| read-by | [agent:bob-cli-y6.11.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.land/README.md

<!-- sase:referenced-by:end -->

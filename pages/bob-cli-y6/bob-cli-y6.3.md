# Bead: bob-cli-y6.3 — One JS close-field pair helper

[Bead Pages](../README.md) / [bob-cli-y6](README.md) / bob-cli-y6.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6r.plan.md) · **Assignee:** `bob-cli-y6.3` · **Size:** medium
**Created:** 2026-12-14 20:23:41 EST · **Closed:** 2026-12-14 20:44:51 EST
**Plan:** [202612/task\_birth\_close\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)

## Description

js-close-helper: do the same consolidation in bob-plugins for the status-cycler dispatcher, the nav cancel batch, and their removers, byte-identical today.

## Notes

[2026-12-15T01:44:30Z · bob-cli-y6.3] PROPOSED FOLLOW-UP: Cycler Done close loses its completion date on a line holding an unclosed `[cancelled::` — bob-plugins taskCloseSet "x" reappends `[completion:: d]` and then strips `[cancelled::…]` with /[ \t]*\[cancelled::\s*[^\]\n]*\]/, which runs through the new field: `- [ ] #task Unclosed [cancelled:: oops` → `- [x] #task Unclosed` (date and "oops" lost). Pre-existing (old removeCancelledField(addOrReplaceCompletionField(...))), pinned as-is in plugins/task-status-cycler/scripts/fixtures/task_close_fields/vectors.json; fix by stripping cancelled before appending, then update the twin and fixture together.

[2026-12-15T01:44:37Z · bob-cli-y6.3] PROPOSED FOLLOW-UP: Cycler local-fallback Cancel keeps a stale `[completion::]` — rewriteTaskLineForLocalFallback(line, "-") (now taskCloseSet "-") never strips completion, so a Done line cancelled through the local fallback (counted ranges, or when the Tasks command does not apply) becomes `- [-] … [completion:: d1]  [cancelled:: d2]`. Pre-existing and pinned in the task_close_fields vectors ("Both fields" case); decide whether Cancelled should clear completion (and later closed_at) and change twin + fixture together.

[2026-12-15T01:44:51Z · bob-cli-y6.3] bob-plugins: new cycler-owned twin task-close-fields-twin.js (taskCloseSet(line, status, date, minute, {placement}), taskCloseClear(line, statuses), taskCloseDateKey), byte-copied into nav. Cycler rewriteTaskLineForLocalFallback and nav planTaskCancelBatch now write/strip completion/cancelled only through it; old addOrReplace*/remove* helpers removed. minute is reserved (all callers pass null). Byte identity: recorded 30 lines x (7 dispatcher symbols, reappend x/-, upsert -, clear x-/-, cancel batch) from the pre-change bundles; 540/540 matched after the refactor, now pinned in plugins/task-status-cycler/scripts/fixtures/task_close_fields/vectors.json by scripts/test-task-close-fields-twin.cjs (mutation-checked: fails on a 1-space drift). npm test: 12160 pass, 0 fail; docs:check and validate-manifests green; bob plugins sync deployed both plugins. bob-cli: docs/task-relations.md references updated; just docs-check green.

## Dependencies

- **Blocks:** [bob-cli-y6.11](bob-cli-y6.11.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.3/README.md) | [bob-cli-y6.3](bob-cli-y6.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e805ab2`](https://github.com/bobs-org/bob-cli/commit/e805ab23cb1e9ef141a4b79dddfc424f8a2224ff) | docs(relations): name the plugins' close-field twin as the Done writer | [bob-cli-y6.3](bob-cli-y6.3.md) | 2026-12-14 20:45:53 EST |
| bob-plugins | [`bob-plugins@2c8f088`](https://github.com/bobs-org/bob-plugins/commit/2c8f088331c1421847a8ff77b49e736247374ba8) | refactor(plugins): route task close dates through one shared twin | [bob-cli-y6.3](bob-cli-y6.3.md) | 2026-12-14 20:46:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.3][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.3/README.md

<!-- sase:referenced-by:end -->

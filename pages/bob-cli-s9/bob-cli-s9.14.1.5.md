# Bead: bob-cli-s9.14.1.5 — Stop polling an inactive command chip

[Bead Pages](../README.md) / [bob-cli-s9.14.1](bob-cli-s9.14.1.md) / bob-cli-s9.14.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.14](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.14.md) · **Assignee:** `bob-cli-s9.14.1.5` · **Size:** small
**Created:** 2026-12-01 16:48:40 EST · **Closed:** 2026-12-02 00:57:42 EST
**Plan:** [202612/plugin\_background.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_background.md)

## Description

command-chip: use command-run and sequence events to start and stop status-chip polling, preserving background-run progress and terminal settle feedback.

## Notes

[2026-12-02T05:57:27Z · bob-cli-s9.14.1.5] PROPOSED FOLLOW-UP: npm test still fails on the clean base tree because `@codemirror/state` is missing for scripts/test-ledger-tools-daily-context-incremental.cjs and scripts/test-editor-update-cpu-performance.cjs (already tracked on bob-cli-s9.16.1 / bob-cli-s9.16.1.2 / bob-cli-s9.16.1.3); command-mode chip tests and npm run validate passed. BOB_CLI_DIR docs-check also reports out-of-date docs/reference/glossary.md on this checkout (see bob-cli-sa.3).

[2026-12-02T05:57:42Z · bob-cli-s9.14.1.5] Status-chip 250ms interval now arms only from run-started/run-state/run-finished and sequence transitions; idle plugins have zero chip wakeups; background runs still light the bar; settle uses a one-shot expiry. Verified with scripts/test-command-mode-status-chip.cjs (first run, adopted unfinished, progress, overlap, sequence, settle, no sheet, unload/reload) plus related command-mode tests, npm run build, npm run validate, and bob plugins sync of bob-command-mode.

## Dependencies

- **Depends on:** [bob-cli-s9.14.1.4](bob-cli-s9.14.1.4.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.14.1.6](bob-cli-s9.14.1.6.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.14.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.5/README.md) | [bob-cli-s9.14.1.5](bob-cli-s9.14.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@85c49bf`](https://github.com/bobs-org/bob-plugins/commit/85c49bfffb6eaa66401e3d67236400a8b65275fc) | feat(bob-command-mode): poll the status chip only while a run is live | [bob-cli-s9.14.1.5](bob-cli-s9.14.1.5.md) | 2026-12-02 00:58:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.14.1.5][1] | Need the phase scope, design file, notes, and epic DECISIONS | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.14.1.5/README.md

<!-- sase:referenced-by:end -->

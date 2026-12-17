# Bead: bob-cli-109.5.1.1 — Expose a lossless Today snapshot and mirror Took eligibility

[Bead Pages](../README.md) / [bob-cli-109.5.1](bob-cli-109.5.1.md) / bob-cli-109.5.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-109.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.5.md) · **Assignee:** `bob-cli-109.5.1.1` · **Size:** medium
**Created:** 2026-12-17 10:54:10 EST · **Closed:** 2026-12-17 11:24:20 EST
**Plan:** [202612/took\_ctrl\_enter.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_ctrl_enter.md)

## Description

eligibility: add a synchronous ledger-tools snapshot, a cycler predicate and tests against every applicable bob-cli vector.

## Notes

[2026-12-17T16:24:20Z · bob-cli-109.5.1.1] Verified: api.took.snapshot returns frozen {path, day, text} from rebuildTodayCache + pomodoroTaskThemeTodayLedger (null when unready/stale/rollover); checkTookEligibility mirrors Rust check_eligibility on 44/45 shared vectors (skipped rust_only ambiguous-basename-is-unresolved); extra tests cover duplicate links in one entry, childless timers, missing snapshot API; npm run build + build:check, took-card tests, docs:check, and bob plugins sync all passed.

## Dependencies

- **Blocks:** [bob-cli-109.5.1.2](bob-cli-109.5.1.2.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.5.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.1/README.md) | [bob-cli-109.5.1.1](bob-cli-109.5.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@101f5e4`](https://github.com/bobs-org/bob-plugins/commit/101f5e434686f78cc5a2649662e678c765c4f7de) | feat(took): snapshot Today and mirror check\_eligibility in the cycler | [bob-cli-109.5.1.1](bob-cli-109.5.1.1.md) | 2026-12-17 11:25:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-109.5.1.1][1] | Need the phase scope, notes, and design file | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.5.1.1/README.md

<!-- sase:referenced-by:end -->

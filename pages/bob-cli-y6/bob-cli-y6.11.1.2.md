# Bead: bob-cli-y6.11.1.2 — Local close writers write and strip closed\_at

[Bead Pages](../README.md) / [bob-cli-y6.11.1](bob-cli-y6.11.1.md) / bob-cli-y6.11.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.11.md) · **Assignee:** `bob-cli-y6.11.1.2` · **Size:** medium
**Created:** 2026-12-15 00:53:33 EST · **Closed:** 2026-12-15 02:00:07 EST
**Plan:** [202612/plugin\_instant\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_instant_writers.md)

## Description

plugin-local-close-writers: give the close-field twin its `minute` (strip `closed_at` on every set and clear, place it through the injected placer), then thread one clock through the cycler local fallback, transcluded closes, `completeTaskLineText`, offer close, relation complete, and the nav cancel batch and its callers; tests, docs, build, deploy.

## Notes

[2026-12-15T06:59:48Z · bob-cli-y6.11.1.2] PROPOSED FOLLOW-UP: Rust/JS parity for closed_at on close-field writes — the JS twin (cycler 022 / nav 016) strips every stale [closed_at::] on every taskCloseSet and taskCloseClear, then places a witnessed minute through api.taskInstants.place; Rust bob-cli-y6.10 owns place_close_minute/strip_close_minute in src/native/task_close_fields.rs and should strip on every set_close too. No bob-cli-owned shared vector pins closed_at bytes for close writes yet (JS-only minute_cases/minute_clears in plugins/task-status-cycler/scripts/fixtures/task_close_fields/vectors.json); once y6.10 lands, consider promoting them to a shared fixture.

[2026-12-15T06:59:53Z · bob-cli-y6.11.1.2] PROPOSED FOLLOW-UP: Counted-range local closes sample the witness clock per row — setActiveCheckboxStatusLocalWithTaskMetadata (cycler 180) samples getCompletionDateString/getWitnessClock once per row, as the date already did, so an N-row counted close that straddles a minute boundary can stamp rows a minute apart. Low impact; thread one clock from the counted loop (150-plugin-commands.js) if strict one-sample-per-gesture matters (decisions:task-log-entries-are-stamped-at-write).

[2026-12-15T07:00:07Z · bob-cli-y6.11.1.2] Verified: close twin (cycler 022, copied byte for byte to nav 016) strips every [closed_at::] on taskCloseSet and taskCloseClear, then places a witnessed minute (taskInstantWitness on the close date, non-recurring, injected placeInstant) through the bob-ledger-tools taskInstants resolver; a refusal or no placer keeps the date-only bytes. New taskInstantPlacer in the instant-writer twin (023/017), cycler getWitnessedCloseOptions mixin, nav navTaskInstantPlacer. Writers: cycler local fallback (also counted ranges), transcluded closes, completeTaskLineText (minute given / null date-only / absent samples clock), successor-offer Done (minute from the gesture stamp), relation complete (gesture stamp minute) and the nav cancel batch with every caller passing placeInstant (counted/link cancel 550, decay cancel and Drop 540, relation cancel 596 via 594, recommended roll 070 via 560/570, offer-close cancel API 713 via 480). Tests: JS-only minute_cases/minute_clears fixture + twin tests, scripts/test-task-instant-close-writers.cjs (14 tests, real resolver: same-day valid, API missing byte-identical, other-day and recurring date-only, reopen strips, stale minute replaced, cursor unchanged, offer-close afterLine identity, relation post-checks, static check every planTaskCancelBatch caller passes placeInstant). Identity audit: reran offer-close/receipts/mail-close/relation/roll-decay/successor suites with the resolver force-injected; 326/332 pass and the 6 misses are exact date-only byte pins, no success became a refusal or stale verdict. Gates: npm test exit 0 (unit 12389 pass/0 fail, perf 48/48 incl. bundle budgets; cycler 1714577<=1758654, nav 5861969<=6007435, ledger-tools untouched), npm run docs:check pass, bob-cli just docs-check pass; fragments <=1000 lines (594 at 999); shared fixtures byte-identical to bob-cli master; bob plugins sync deployed nav + cycler on athena. Docs: bob-cli task-instants Rollout close writers, task-relations done-vector note; bob-plugins task-status-cycler close minutes + API notes, plugin-apis completeTaskLineText minute and planCancel closed_at. Two PROPOSED FOLLOW-UP notes recorded.

## Dependencies

- **Depends on:** [bob-cli-y6.11.1.1](bob-cli-y6.11.1.1.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-y6.11.1.3](bob-cli-y6.11.1.3.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.11.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.2/README.md) | [bob-cli-y6.11.1.2](bob-cli-y6.11.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`62d3659`](https://github.com/bobs-org/bob-cli/commit/62d36598726aff2f16029ba242f7c71f8a90758f) | docs(task-instants): list the plugin local close writers that stamp closed\_at | [bob-cli-y6.11.1.2](bob-cli-y6.11.1.2.md) | 2026-12-15 02:01:15 EST |
| bob-plugins | [`bob-plugins@ef888b1`](https://github.com/bobs-org/bob-plugins/commit/ef888b18da387851e207cfa608fe908b485dbc8e) | feat(tasks): stamp witnessed close minutes from plugin local close writers | [bob-cli-y6.11.1.2](bob-cli-y6.11.1.2.md) | 2026-12-15 02:02:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.11.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.11.1.3][2] | Need sibling phase notes for local close writers | 1 |
| read-by | [agent:bob-cli-y6.11.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.land/README.md

<!-- sase:referenced-by:end -->

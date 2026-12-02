# Bead: bob-cli-s9.16.1.1 — Measure a real dependency edit and incremental freshness work

[Bead Pages](../README.md) / [bob-cli-s9.16.1](bob-cli-s9.16.1.md) / bob-cli-s9.16.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.16](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.md) · **Assignee:** `bob-cli-s9.16.1.1` · **Size:** medium
**Created:** 2026-12-01 16:45:27 EST
**Plan:** [202612/dependency\_gestures\_incremental\_freshness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/dependency_gestures_incremental_freshness.md)

## Description

baseline: extend the isolated Obsidian profiler with a dependency edit, add deterministic scan and freshness counters, and publish a baseline before production changes.

## Notes

[2026-12-02T00:12:27Z · bob-cli-s9.16.1.1] Harness repair (turn 3, uncommitted at note time; host commits it into bob-plugins on top of 04d79925). Prior monitors never measured: the first failed on the hotkey dispatch, the second never started (malformed command: "verification: not found"). Root causes found with sanitized failure diagnostics: (1) the sandbox wrote an empty Bob config, so the Depends on picker refused with "Bullet property config must define a non-empty properties list"; gesture profiles now write a private config that defines only properties[dependsOn: local_task_id] (fixtureOverrides.bobConfig; background-only keeps {}). (2) Tab marking never registered; the gesture now types the target marker, waits until the selected .bob-cnp-dep-row is the target, and commits with one Return (the Depends-on one-press path). (3) The gesture also writes [id:: profiler-other__profiler-dependency-target] plus a cross-note BLOCKS mirror on the target; the postcondition now requires both in persisted target bytes, and reset restores the canonical target row through vault.process and removes the mirror, so every sample starts from identical bytes. Key diagnostics install in untimed setup only. Verified on synthetic Obsidian: smoke (3 scenarios, runs 1) passes; all-enabled --runs 4 --warmups 2 passed with dependency_edit first-use 1765.5 ms, median 1705.5 ms, p95 1759.2 ms (close_task median 2050.95 ms). Gates on 04d79925 plus these changes: npm test exit 0 (unit 10857 pass of 10861, 0 fail; perf 35/35), npm run validate 12/12, docs:gen and docs:check (BOB_CLI_DIR=bob-cli checkout) pass, bob plugins sync clean (0 copied, 34 unchanged; an earlier bob-ledger-tools refusal was resolved by the documented landed-build fast-forward, no -F). docs/develop/validation.md documents the operation, the scratch overrides, and the synthetic benchmark. The clean-source athena baseline is handed to a monitor that runs after commit.

[2026-12-02T00:12:40Z · bob-cli-s9.16.1.1] PROPOSED FOLLOW-UP: bob-plugins checkouts with node_modules older than 33b4bfe1 fail npm test — test-editor-update-cpu-performance.cjs throws MODULE_NOT_FOUND @codemirror/state until `npm ci` installs the new devDependencies from the added package-lock.json; consider a clearer preflight message or documenting `npm ci` after pulls that change package-lock.json.

## Dependencies

- **Blocks:** [bob-cli-s9.16.1.2](bob-cli-s9.16.1.2.md) ◐ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.16.1.5](bob-cli-s9.16.1.5.md) ◐ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.16.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.1.md) | [bob-cli-s9.16.1.1](bob-cli-s9.16.1.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@362aa66`](https://github.com/bobs-org/bob-plugins/commit/362aa667da0664a21bad56075f2d13bf97dc215c) | test(perf): add dependency edit and freshness baselines | [bob-cli-s9.16.1.1](bob-cli-s9.16.1.1.md) | 2026-12-01 17:16:49 EST |
| bob-plugins | [`bob-plugins@94fb094`](https://github.com/bobs-org/bob-plugins/commit/94fb094736a176ff7e7c8b06078e2b3dfd0a64c5) | fix(perf): dispatch dependency hotkey in isolated profiles | [bob-cli-s9.16.1.1](bob-cli-s9.16.1.1.md) | 2026-12-01 17:30:57 EST |
| bob-plugins | [`bob-plugins@03c68bb`](https://github.com/bobs-org/bob-plugins/commit/03c68bbeaf94b0f3d94d561b2d692fe5796ea6fd) | fix(perf): make the profiler dependency edit open, commit, and reset | [bob-cli-s9.16.1.1](bob-cli-s9.16.1.1.md) | 2026-12-01 19:14:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.16.1.1--1][1] | Need current phase scope, notes, decisions, and prior work before continuing verification | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.1.md

<!-- sase:referenced-by:end -->

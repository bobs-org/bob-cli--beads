# Bead: bob-cli-19n.1.4 — The gateway serves the capacity file

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.4` · **Size:** medium
**Created:** 2026-12-28 15:50:53 EST · **Closed:** 2026-12-28 20:18:52 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

## Description

gateway_route: add GET /api/v1/capacity to sase-core's gateway with its narrow access rule, tests and contract snapshot.

## Notes

[2026-12-28T22:13:32Z · bob-cli-19n.1.4--esc] PROPOSED FOLLOW-UP: sase disk reap managed_tmp_reaper skips all dead-launch and pressure cleanup on Linux when gpg-agent or ssh-agent runs under the same UID — On apollo, sase disk reap -j fails managed_tmp_reaper with "16 required observation(s) incomplete" because non-dumpable same-UID security daemons (gpg-agent and ssh-agent, PR_SET_DUMPABLE=0) return EACCES (Permission denied, os error 13) when reading /proc/<pid>/environ and /proc/<pid>/cwd. Marking procfs liveness observation incomplete across the pass causes managed_tmp_reaper to skip every dead-launch and size-pressure cargo-targets and agent-tmp directory (~15 GB from DONE runs on apollo), allowing ~/.cache/sase/tmp to reach 24.3 GiB and pushing / below the 20 GiB workspace.repo_clone_min_free_bytes floor. Procfs liveness scanning should ignore or safely classify known non-agent non-dumpable processes (or check /proc/<pid>/comm and process ancestry) instead of poisoning all dead-launch reaping.

[2026-12-29T01:18:11Z · bob-cli-19n.1.4--1] For bob_command, capacity_file and rollout: GET /api/v1/capacity is implemented in gh:sase-org/sase-core (crate sase_gateway). 200 returns schema_version, age_seconds, state, used, limit, free, room, queued, summary, warnings. used/limit/free keep the number format of the file (5 stays 5); used, limit, free, room and queued may each be null. 503 capacity_unavailable covers a missing, unreadable, invalid, non-regular or over-64-KiB file, another schema_version, and one edge the plan did not name: computed_at more than 60 seconds ahead of the gateway clock, because its age is then unknowable. Up to 60 seconds ahead reads as age 0. Python must not write NaN or Infinity: the gateway treats such a file as invalid. The flag is --capacity-login LOGIN (-C), repeatable, compared exactly (case-sensitive); an empty value is an argument error. Token reads are audited as usual; login reads are not.

[2026-12-29T01:18:39Z · bob-cli-19n.1.4--1] PROPOSED FOLLOW-UP: sase-core clippy fails on this host with the 1.95.0 toolchain on code nobody changed here — crates/sase_core/src/agent_scan/index/lookup_recovery.rs:310 (nonminimal_bool) and crates/sase_core/src/editor/sase_block/analyze_tests.rs:495 (overly_complex_bool_expr, an assert that ends in "|| true" and so checks nothing). CI on master passes with the same code, so its stable toolchain appears not to flag them. The assert deserves a real condition. The set_var/remove_var errors in the same run are the inherited clippy.toml, already tracked by bob-cli-11l.

[2026-12-29T01:18:52Z · bob-cli-19n.1.4--1] GET /api/v1/capacity and --capacity-login/-C work, with tests, contract snapshot and README. Verified in sase-core: fmt-check, features, script-test and the full workspace test suite pass; clippy -D warnings passes for sase_gateway, sase_core_py and sase_macro_lsp with an empty CLIPPY_CONF_DIR. The wrapped "sase tool run check" did not pass: it stops in clippy on untouched sase_core files (see the follow-up note and bob-cli-11l). Smoke test of the real binary on a scratch home: allowed login 200 with no audit line; no login, two headers and a Funnel request each 401 with one audit line; missing file 503; the login is refused on /api/v1/agents.

[2026-12-29T13:19:32Z · bob-cli-19n.1.4--2] PROPOSED FOLLOW-UP: Escalation fallback falsely fired ("escalation failed: gate follow-up never launched") after the custom-gate follow-up had already launched — In session bob-cli-19n.1.4, escalation successor bob-cli-19n.1.4--esc replaced withheld question staged_id=5a508362-ba08-4954-8f00-165e5ac69dc4 with custom gate custom-f9ee1f77-c01a-4d89-b9a9-8092c2342baa (answered 2026-12-28T22:27:46Z). Gate follow-up bob-cli-19n.1.4--1 launched at 2026-12-28T22:30:02Z (artifacts 20261228173002), landed c24b2d22 on gh:sase-org/sase-core, and closed bob-cli-19n.1.4 at 2026-12-29T01:18:52Z. Yet at 2026-12-28T22:31:27Z (after bob-cli-19n.1.4--1 had already started), 20261228155307/escalation_fallback.json (incident ee2ec97e-d110-480a-abd7-77bec4779910) surfaced the superseded withheld question as gate c758b410-2d6d-56c0-8e84-7ce9e4e6d246 (bob-cli-19n.1.4--gate-0), which stayed open after the bead closed and launched redundant turn bob-cli-19n.1.4--2 when answered at 2026-12-29T13:04:36Z.

## Dependencies

- **Depends on:** [bob-cli-19n.1.2](bob-cli-19n.1.2.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19n.1.6](bob-cli-19n.1.6.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.4.md) | [bob-cli-19n.1.4](bob-cli-19n.1.4.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.3][1] | Verify Contract A field names, types, and --capacity-login flag parity with gateway_route phase | 1 |
| read-by | [agent:bob-cli-19n.1.4--1][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.4.md

<!-- sase:referenced-by:end -->

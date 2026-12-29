# Bead: bob-cli-19n.1.3 — SASE publishes its capacity every 15 seconds

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.3` · **Size:** medium
**Created:** 2026-12-28 15:50:53 EST · **Closed:** 2026-12-28 20:05:42 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

## Description

capacity_file: add a publisher thread to the SASE scheduler that writes a small capacity file, and the gateway setting that names the allowed login.

## Notes

[2026-12-29T01:04:57Z · bob-cli-19n.1.3] PROPOSED FOLLOW-UP: sase git rebase --continue fails under agent-injected GIT_EDITOR=false — During sase tool run check (131135a92ab9c0d6f469fc6beabd8a84 on sase base ca13106c9f), 43 bead/sdd_store/rebase/fakey tests failed because git gives GIT_EDITOR=false precedence over -c core.editor=true; all 43 passed (8/8 + 35/35) immediately when re-run with GIT_EDITOR unset.

[2026-12-29T01:05:08Z · bob-cli-19n.1.3] PROPOSED FOLLOW-UP: tests/test_reboot_claims_cleanup.py::test_a_pinned_claim_stays_and_stays_pinned fails on hosts with uptime > 14 days — Reproduces identically on clean sase base ca13106c9f (apollo uptime 80d > default workspace.held_claim_ttl_days=14) because _reserved_claim_exceeds_ttl() reads real current_boot_time_utc() without stubbing in that test.

[2026-12-29T01:05:17Z · bob-cli-19n.1.3] PROPOSED FOLLOW-UP: Pre-existing sase full-suite failures tracked by bob-cli-jn and bob-cli-ve plus admission timing flake — Reproduced identically on clean sase base ca13106c9f: tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful (tracked by bob-cli-jn) and tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads (tracked by bob-cli-ve); tests/tool/test_admission.py::test_admitted_run_executes_its_child_once passed on immediate rerun.

[2026-12-29T01:05:42Z · bob-cli-19n.1.3] Implemented capacity_file phase in sase (honoring access=login, glance=room, warnings_now=no): (1) added rescan_interval_seconds kwarg (default 120.0s, publisher uses 30.0s) to machine_capacity_report(); (2) added shared default_agent_room() helper (1e-9 float tol, used in both Contract A projection and _verdict()) and atomic 0600 guarded writer in src/sase/core/runner_slots/_capacity_file.py emitting <sase_home>/machine_capacity.json (schema_version=1, computed_at, state, used, limit, free, room, queued, summary, warnings=[]); (3) added MachineCapacityPublisher daemon thread in src/sase/axe/capacity_publisher.py wired into Orchestrator.run() after lifecycle lock ownership (2s initial delay, 15s cadence even when unchanged, skips while code_swap_writer_live(), logs streak first error + recovery, non-blocking stop(), leaves file on exit); (4) added mobile_gateway.capacity_logins (default []) across default_config.yml, sase.schema.json, mobile_gateway.py (--capacity-login LOGIN forwarding, omitted when empty), doctor/checks_integrations.py, and footprint/catalog.jsonl; (5) updated runner-slots, mobile-gateway, and generated config reference docs. Verified: 173/173 targeted pytest tests pass; live scratch Orchestrator published in 2.91s with 15.0s cadence, max age 14.9s (<20s), mode 0600, preserved on SIGTERM, exact parity with sase agent load -j, +24.2 MB RSS; real-scale rescan (171 records) settled at +70.6 MB RSS (<200 MB server budget) with 0.110s max supervisor heartbeat gap and 39.2-49.4 ms warm tick CPU (<100 ms); sase tool run check (131135a92ab9c0d6f469fc6beabd8a84) passed all 21 non-test stages and 72,786 tests, with all 47 failures proven unrelated/clean-base (43 passed with GIT_EDITOR unset, 1 flake passed on rerun, 3 reproduced identically on clean base ca13106c9f and recorded as PROPOSED FOLLOW-UP notes).

## Dependencies

- **Blocks:** [bob-cli-19n.1.6](bob-cli-19n.1.6.md) ◐ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.3/README.md) | [bob-cli-19n.1.3](bob-cli-19n.1.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.3][1] | Verify no new notes or changes before recording follow-ups and closing | 5 |
| read-by | [agent:bob-cli-19n.1.4--1][2] | Align Contract A field shapes and flag usage with the publisher phase | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.4.md

<!-- sase:referenced-by:end -->

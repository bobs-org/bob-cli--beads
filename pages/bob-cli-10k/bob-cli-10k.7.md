# Bead: bob-cli-10k.7 — Verify publication through capture and both reading surfaces

[Bead Pages](../README.md) / [bob-cli-10k](README.md) / bob-cli-10k.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9n.plan.md) · **Assignee:** `bob-cli-10k.7` · **Size:** medium
**Created:** 2026-12-17 10:21:32 EST · **Closed:** 2026-12-17 16:13:41 EST
**Plan:** [202612/ref\_agent\_sidecar\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md)

## Description

acceptance: Add a repeatable scratch-vault acceptance case and verify the integrated behavior and rollout.

## Notes

[2026-12-17T20:48:15Z · bob-cli-10k.7] PROPOSED FOLLOW-UP: bob ref reparent loops 60s on synthetic mac_inbox.md in vaults without mac_inbox.md — src/native/highlights_ref/reparent/plan.rs calls verify_disk_matches_snapshot on every parent_candidates() entry even when the synthetic mac_inbox fallback file does not exist on disk, causing reparent/mod.rs to retry stale_snapshot without sleeping for RETRY_TIMEOUT (60s)

[2026-12-17T20:48:25Z · bob-cli-10k.7] PROPOSED FOLLOW-UP: source_store::write_for_create_reporting ignores BOB_REF_INTAKE_LOCK_WAIT_SECONDS — src/native/highlights_ref/source_store.rs hardcodes Duration::from_secs(60) when acquiring bob_sync.lock during ref create, causing busy-lock create tests to wait 60s and skip saving .bob/ref-sources/

[2026-12-17T21:13:27Z · bob-cli-10k.7] PROPOSED FOLLOW-UP: native::capture::took::assemble::tests::settled_day_survives_production_reconcile_twice flakes on unisolated maintenance.lock — src/native/capture/took/assemble.rs sets BOB_NOW and BOB_DAY_FILE with --retry-timeout 0 without isolating XDG_STATE_HOME, so full-suite --lib runs can exit 1 with another Bob vault maintenance run is already active

[2026-12-17T21:13:41Z · bob-cli-10k.7] Added producer_acceptance Rust suite, scripts/dev/ref_agent_acceptance (--self-test, --with-checkouts, --live-guide), just check-scripts wiring, and docs updates. Verified fmt/clippy/5241 CLI tests (all 3 producer_acceptance tests), check-scripts (13+5+Python), docs-check (449 passed, 1 skipped), and --with-checkouts (5 passed, 0 skipped). Recorded 3 PROPOSED FOLLOW-UP notes (including unrelated --lib maintenance.lock flake in settled_day_survives_production_reconcile_twice); manual UI clicks and host rollout separated in --live-guide.

## Dependencies

- **Depends on:** [bob-cli-10k.4](bob-cli-10k.4.md) ✓ · ⧖ 2026-12-17
- **Depends on:** [bob-cli-10k.6](bob-cli-10k.6.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [bob-cli-10k.8](bob-cli-10k.8.md) ◐ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10k.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.7/README.md) | [bob-cli-10k.7](bob-cli-10k.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7fc57ce`](https://github.com/bobs-org/bob-cli/commit/7fc57ce0a903671cba7d60e9c16ea091c852e85e) | test(ref): add producer attribution acceptance harness and docs | [bob-cli-10k.7](bob-cli-10k.7.md) | 2026-12-17 16:15:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10k.7][1] | Verify current notes and bead state before closing | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.7/README.md

<!-- sase:referenced-by:end -->

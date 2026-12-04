# Bead: bob-cli-s9.12 — Dirty-input gates for no-change tick steps

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.12

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.12` · **Size:** medium
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-11-30 20:29:56 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

tick-gates: let bob tick skip the projects and tasks steps when their input fingerprint is unchanged and no time boundary they read has passed, with date, config, settings, and a periodic full run invalidating the shortcut, and investigate the no-change refs full scan.

## Notes

[2026-11-30T16:38:12Z · 1ib--code] GUARD (breakage review): task reconcile next_boundary must include each open off-clock Event Task's buffered end (end + after), per decisions:event-buffers-widen-the-span and decisions:ended-off-clock-events-settle. Keep tests/cli/tick_time_boundaries.rs passing unmodified; add a unit test that fails when a reconcile or projects-sync clock read has no matching boundary kind. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

[2026-12-01T01:21:04Z · bob-cli-s9.12] PROPOSED FOLLOW-UP: Rebase tick gates on the shared vault-cache inventory. This checkout has no src/native/vault_cache API, so s9.12 uses a direct Markdown stat walk plus config/settings/day/.bob input hashing; preserve conservative invalidation while removing duplicate inventory work.

[2026-12-01T01:21:09Z · bob-cli-s9.12] PROPOSED FOLLOW-UP: Profile the 171 s Mac no-change refs scan by stage and optimize or reuse safe content hashes. The full scan hashes planned PDF contents and other inputs while refs_gate fingerprints only lib/xlib metadata, so skipping the six-hour scan is not proven safe.

[2026-12-01T01:21:13Z · bob-cli-s9.12] PROPOSED FOLLOW-UP: docs-check currently fails the 6,000-word caps for docs/reference/json-outputs.md (6,008), docs/reference/mac-capture/capture-panel.md (6,010), and docs/reference/mac-capture/protocol.md (6,025). These reference pages are unchanged by s9.12.

[2026-12-01T01:29:41Z · bob-cli-s9.12--1] PROPOSED FOLLOW-UP: Remove the unused BTreeSet import in src/native/task_dependencies/moved_tests.rs (committed in a5493a3a). The full just check currently stops on this unchanged compile error before later checks run.

[2026-12-01T01:29:56Z · bob-cli-s9.12--1] Focused phase verification passed: boundary/archive-inventory unit tests, 39 tick CLI tests, 18 projects-sync tests, and docs-gen. Full just check stopped at the unchanged unused BTreeSet import in task_dependencies/moved_tests.rs; recorded as PROPOSED FOLLOW-UP. docs-check's three unchanged reference word-cap failures are also recorded. epic-symbols reported none.

## Dependencies

- **Depends on:** [bob-cli-s9.11](bob-cli-s9.11.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.9](bob-cli-s9.9.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.12](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.12.md) | [bob-cli-s9.12](bob-cli-s9.12.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b54acdd`](https://github.com/bobs-org/bob-cli/commit/b54acddfb8632461d8e71a93548300e0f993deda) | feat(tick): add dirty-input gates to tick commands | [bob-cli-s9.12](bob-cli-s9.12.md) | 2026-11-30 20:31:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check current phase states and required guard-note targets before implementing the approved plan | 4 |
| read-by | [agent:bob-cli-s9.12--1][2] | Need the phase scope, prior notes, and design file before finishing verification | 1 |
| read-by | [agent:gm][3] | Check phase decisions and scope for breaking-change review | 1 |
| read-by | [agent:gm.f0][4] | Follow-up risk review: check worker notes for new breakage facts | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.12.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->

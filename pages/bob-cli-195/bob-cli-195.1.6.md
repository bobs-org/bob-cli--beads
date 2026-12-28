# Bead: bob-cli-195.1.6 — Obsidian pickers, chips, and the Agent Card show the effect

[Bead Pages](../README.md) / [bob-cli-195.1](bob-cli-195.1.md) / bob-cli-195.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-195.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.plan.md) · **Assignee:** `bob-cli-195.1.6` · **Size:** medium
**Created:** 2026-12-27 23:04:03 EST · **Closed:** 2026-12-28 09:57:40 EST
**Plan:** [202612/closed\_after\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/closed_after_links.md)

## Description

labels: show the badge and sentences in the Obsidian label stage, read the link as "closes" on the other task, and tell Bryan on the Agent Card what accepting will also close.

## Notes

[2026-12-28T12:24:25Z · bob-cli-195.1.6] PROPOSED FOLLOW-UP: Editor CPU tests under load, tracked by bob-cli-w5 — scripts/test-editor-update-cpu-performance.cjs:2285 exceeded the 12.5 ms typing limit on apollo in this tree (14.12 ms, repeat 12.89) and clean bob-plugins c03be146 (15.38 ms, repeat 14.78). The TODO marks case at :2045 failed once and passed unchanged on repeat and on the base.

[2026-12-28T12:32:12Z · bob-cli-195.1.6] PROPOSED FOLLOW-UP: Plugin task-tag parity, tracked by bob-cli-10f and bob-cli-18x — scripts/test-ledger-tools-task-tags.cjs:180 hit spawnSync cargo ETIMEDOUT after 300s waiting for compile memory on apollo in the full suite and clean bob-plugins c03be146. Tests, config and fixture are byte-identical. Installed bob tags differs from both fixtures only in the #agent description.

[2026-12-28T14:44:57Z · bob-cli-195.1.6--2] PROPOSED FOLLOW-UP: Stabilize the fallback deadline test under suite load, also reported on bob-cli-195.1.2 #1 and bob-cli-3j #20–21. In monitor w5qy4w9pxj6n (check a72a184aeebd68f23f8d9122c272d9eb), completion::vault::deadline_override_keeps_working alone failed at tests/cli/completion/vault.rs:605 with empty output for deadline 0, which falls back to 150 ms. It passed unchanged in check 9ee0bd554b10a3aec31bebd8ff76d686 with RUST_TEST_THREADS=6. This phase changes neither shell completion nor its deadlines.

[2026-12-28T14:57:40Z · bob-cli-195.1.6--2] Verified the close-after picker badge and explanations, inverse closes chips, nonblocking Agent Card preview and actual close notice. Full sase tool run check 9ee0bd554b10a3aec31bebd8ff76d686 passed unchanged with six test threads, one build job and debug info disabled (18,701 passed, 6 ignored). Eight throwaway-vault bridge cases passed with the built CLI and plugin, including open, replacement, already closed, both ID-less directions, and one, two, five and held-only Accept previews. Notes stayed byte-identical. All 118 focused plugin tests, three bundle budgets, seven strings in simulated light/dark Chromium, build checks, lint, generation, docs inventory and 450 docs tests passed. Plugins synced, all 43 unchanged on repeat. Shared vectors match, both diffs pass checks and there are no epic symbols. Prior plugin baseline failures and the transient Rust deadline failure are documented above. Installed bob 0.10.0+332.gdfed65d lacks accept_message in the same dry run. CLI activation remains with rollout. No live task edits.

## Dependencies

- **Depends on:** [bob-cli-195.1.3](bob-cli-195.1.3.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-195.1.4](bob-cli-195.1.4.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-195.1.5](bob-cli-195.1.5.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [bob-cli-195.1.8](bob-cli-195.1.8.md) ◐ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-195.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.1.6.md) | [bob-cli-195.1.6](bob-cli-195.1.6.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d0d1c4a`](https://github.com/bobs-org/bob-cli/commit/d0d1c4a47ce14a38761eeb158652bc34993b86fb) | feat(tasks): include the Agent Card accept message in close-after dry runs | [bob-cli-195.1.6](bob-cli-195.1.6.md) | 2026-12-28 09:59:24 EST |
| bob-plugins | [`bob-plugins@1054c0d`](https://github.com/bobs-org/bob-plugins/commit/1054c0dfd4aad0c82b46e619f740707d779e1b9c) | feat(plugins): show close-after effects in label pickers, chips and the Agent Card | [bob-cli-195.1.6](bob-cli-195.1.6.md) | 2026-12-28 10:00:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-195.1.6--2][1] | Check phase requirements, open status, and preexisting verification notes before closing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-195.1.6.md

<!-- sase:referenced-by:end -->

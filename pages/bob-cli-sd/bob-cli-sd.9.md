# Bead: bob-cli-sd.9 — Obsidian config, cue, and bob task relate delegation

[Bead Pages](../README.md) / [bob-cli-sd](README.md) / bob-cli-sd.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ic](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ic.md) · **Assignee:** `bob-cli-sd.9` · **Size:** large
**Created:** 2026-11-30 13:04:36 EST · **Closed:** 2026-12-01 21:27:36 EST
**Plan:** [202611/closing\_labels\_move\_dependents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/closing_labels_move_dependents.md)

## Description

plugins-nav: parse long-form labels in nav and cycler, show moves-dependents row meta and consequence strip, and delegate moving closes through a new ledger api.taskRelate with preview, offers, guarded undo, walk settle, and mobile refusal.

## Notes

[2026-12-01T21:39:47Z · bob-cli-sd.9] Planning audit: prerequisites already landed (bob-cli c56a1203 task relate; bob-plugins 9569c9e0 MOVED support). No prior phase notes or epic symbols. Remaining work is split into a validated four-phase child epic: policy, bridge, preview, commit. Source inspection found relate uses applied (not applied_paths) and needs additive planned write scope/image metadata for complete guarded Undo. Parent decisions remain unchanged; no product or memory files edited in this planning turn.

[2026-12-02T01:27:07Z · bob-cli-sd.9.1.land] CHILD LANDING BLOCKED: The bob-cli-sd.9.1 land audit found epic-caused gaps despite its four closed phases: real Rust successor rows are ignored, changed consequences can bypass reconfirmation, invalidated in-flight previews still apply, Undo can pair restore text with a different byte-image hash, a retained authoritative zero can fall to legacy JS, no-op apply settles the walk, and out-of-vault write-scope paths are accepted. See the detailed LAND AUDIT notes on bob-cli-sd.9.1. Focused suites 89/89 and npm run validate (12/12 manifests) pass; just check fails at the phase-.2 rustfmt remainder. A validated medium tale will repair and perform both bob-cli-sd.9.1 closeout and this phase closeout itself. Do not close this phase yet. Intervening clip/type/anatomy/performance changes were reviewed and already coexist. Installed bob on athena currently rejects task relate; outer enable phase bob-cli-sd.10 owns host readiness and must keep its readiness-before-flip gate.

[2026-12-02T02:28:29Z · bob-cli-sd.9.1.land] CHILD EPIC COMPLETE: bob-cli-sd.9.1 closed after landing repairs. Config/cue/delegation/Undo/walk scope is done: long-form moving labels in nav and cycler, ledger api.taskRelate v1, consequence-bound confirmation, real successor offers from relation_completes task_complete buckets, guarded one-image disk Undo, and one walk settle only on applied closes.

Tested revisions: bob-cli 253ea959 plus rustfmt of tests/cli/task_relate.rs; bob-plugins ecefecbd plus landing repairs (nav 2.113.0, ledger 1.184.0). Plugin origin intervening warm-candidate/freshness/editor-facts work preserved via fast-forward 98c03eb4..ecefecbd.

Gates: focused plugin suites 104 pass; real checkout bob 16/16 isolated-vault bridge (cancel, complete-move, recovered none/subset picks, images, reconcile); npm test; validate 12/12; docs:check with BOB_CLI_DIR. just check fmt+clippy green; 12 type-config pomodoro_name_not_configured reds belong to in-progress bob-cli-su, not this phase. Protected deploy 4 copied (no -F), backups 20261201-212400.

epic-symbols bob-cli-sd.9: none. justfile has no symvision recipe. Rustfmt leftover from 9.1.2 is formatted; no separate task. No memory/config enablement here; bob-cli-sd.10 still owns chezmoi flip and host readiness. Containing epic bob-cli-sd and plan 202611/closing_labels_move_dependents.md left open.

## Dependencies

- **Blocks:** [bob-cli-sd.10](bob-cli-sd.10.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.6](bob-cli-sd.6.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-sd.8](bob-cli-sd.8.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.9.md) | [bob-cli-sd.9](bob-cli-sd.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.10][1] | Need to know where plugins-nav changes landed to verify deployed plugins | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.10.md

<!-- sase:referenced-by:end -->

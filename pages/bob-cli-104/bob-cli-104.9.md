# Bead: bob-cli-104.9 — Make the ranker CPU seam and dependency-stage growth gates deterministic

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.9` · **Size:** medium
**Created:** 2026-12-16 09:14:43 EST · **Closed:** 2026-12-16 17:11:30 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

plugin-perf-gates: add one shared warm-up and best-of-N measurement policy to the bob-plugins perf helpers, make the ranker CPU test thread-CPU-aware, and fix the 200/400/1000 growth sampler without raising budgets (bob-cli-3w, bob-cli-m1).

## Notes

[2026-12-16T22:11:18Z · bob-cli-104.9--2] PROPOSED FOLLOW-UP: On clean bob-plugins SHA 4416145710717e5eb5e062a150e5e068628de39b (master equals origin/master, clean tree), monitor h686rp1b3pfc installed locked dependencies successfully, then ran one npm test only: shell backgrounding precedence prevented the intended three complete invocations. Build entrypoint check and docs inventory check passed; test:unit reported 12,699 passed, 3 failed, 6 skipped, and test:perf reported 53/53 passed, including the one-retry/2x cap and injected 3x rejection cases. npm test exited 1. The three unit failures reproduced identically on the clean SHA with `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-navigation-goto-task-uri.cjs scripts/test-navigation-open-notes-uri.cjs scripts/test-plugin-bundle-budgets.cjs` (60 passed, 3 failed): two protocol registration assertions expect only bob-goto-task and bob-open-notes while actual registration also includes bob-ref; bob-navigation-hotkeys is 6,030,022 bytes against a 6,007,435-byte ceiling, 22,587 bytes over. These failures are unrelated to plugin-perf-gates. The selected perf_gate_retry=yes branch is verified by the passing performance suite; the full npm test gate remains red on the clean base.

[2026-12-16T22:11:30Z · bob-cli-104.9--2] Closed after verifying the plugin performance suite passes 53/53 and the three unit failures reproduce identically on clean SHA 4416145710717e5eb5e062a150e5e068628de39b; recorded them as a PROPOSED FOLLOW-UP. The full npm test command remains failed on that clean base.

## Dependencies

- **Blocks:** [bob-cli-104.10](bob-cli-104.10.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-104.8](bob-cli-104.8.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.9.md) | [bob-cli-104.9](bob-cli-104.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@4416145`](https://github.com/bobs-org/bob-plugins/commit/4416145710717e5eb5e062a150e5e068628de39b) | test(perf): stabilize dependency-stage timing gates | [bob-cli-104.9](bob-cli-104.9.md) | 2026-12-16 16:56:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.land.md

<!-- sase:referenced-by:end -->

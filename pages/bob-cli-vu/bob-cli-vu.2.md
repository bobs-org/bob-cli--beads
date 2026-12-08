# Bead: bob-cli-vu.2 — Depends-On and Blocks gestures ask first

[Bead Pages](../README.md) / [bob-cli-vu](README.md) / bob-cli-vu.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1l7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1l7.md) · **Assignee:** `bob-cli-vu.2` · **Size:** medium
**Created:** 2026-12-08 07:14:19 EST · **Closed:** 2026-12-08 08:30:28 EST
**Plan:** [202612/prompt\_before\_minting\_task\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prompt_before_minting_task_ids.md)

## Description

dependency-gestures-prompt: add the picker's mint-confirm stage pre-filled with the SB mint, wire every Depends-On and Blocks gesture to it, prove it in real Obsidian, update the dependency contract docs, and deploy.

## Notes

[2026-12-08T13:29:43Z · bob-cli-vu.2] PROPOSED FOLLOW-UP: copy-card empty-bullet display text — scripts/test-navigation-copy-card-model.cjs expected (empty bullet) for copyCardBulletDisplayText("- [ ] ^empty") but got [ ]; reproduces identically on bob-plugins HEAD cac0be20, not a phase-2 regression

[2026-12-08T13:30:12Z · bob-cli-vu.2] PROPOSED FOLLOW-UP: live vault deploy deferred — bob plugins sync --no-pull refused because vault navigation-hotkeys is a protected uncommitted deploy from concurrent phase bob-cli-vu.3; this phase never uses -F

[2026-12-08T13:30:28Z · bob-cli-vu.2] Mint-confirm picker stage wired for Depends-On/Blocks (batch_accept=each). Prompt unit tests 10/10; writer tests drive confirm. npm run build:check green; npm test only preexisting copy-card fail (HEAD-identical on cac0be20). docs:check green. e2e --self-test green. Live Obsidian e2e passed: New block ID prefilled add-support-new, accept writes DEPENDS ON+BLOCKS in one undo group, Esc writes nothing. epic-symbols clean. Live vault sync deferred (protected uncommitted vu.3 deploy; no -F).

## Dependencies

- **Depends on:** [bob-cli-vu.1](bob-cli-vu.1.md) ✓ · ⧖ 2026-12-08
- **Blocks:** [bob-cli-vu.3](bob-cli-vu.3.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vu.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.2/README.md) | [bob-cli-vu.2](bob-cli-vu.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`aab29d2`](https://github.com/bobs-org/bob-cli/commit/aab29d2a014e5a96c7dc98b5daf3349a2aa3fc7c) | docs(task-dependencies): document mint-confirm for Depends-On and Blocks | [bob-cli-vu.2](bob-cli-vu.2.md) | 2026-12-08 08:31:52 EST |
| bob-plugins | [`bob-plugins@b8ead91`](https://github.com/bobs-org/bob-plugins/commit/b8ead91057723f938a918267e5607425713d1c23) | feat(navigation-hotkeys): prompt before minting ids on Depends-On and Blocks | [bob-cli-vu.2](bob-cli-vu.2.md) | 2026-12-08 08:32:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vu.2][1] | Need the phase scope, design file, and DECISIONS before finishing remaining tests and close | 5 |
| read-by | [agent:bob-cli-vu.3][2] | Check phase 2 landed work and remaining relation seam | 1 |
| read-by | [agent:bob-cli-vu.land--1][3] | Re-read every phase and notes before final epic closeout. | 1 |
| read-by | [agent:bob-cli-vu.land--3][3] | Review every child phase before finishing the mint-confirm epic closeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vu.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vu.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vu.land.md

<!-- sase:referenced-by:end -->

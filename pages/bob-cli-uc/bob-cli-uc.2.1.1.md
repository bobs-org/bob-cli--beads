# Bead: bob-cli-uc.2.1.1 — Split the Track Card host and establish the real Obsidian harness

[Bead Pages](../README.md) / [bob-cli-uc.2.1](bob-cli-uc.2.1.md) / bob-cli-uc.2.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-uc.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.md) · **Assignee:** `bob-cli-uc.2.1.1` · **Size:** medium
**Created:** 2026-12-04 06:24:11 EST · **Closed:** 2026-12-04 06:46:15 EST
**Plan:** [202612/track\_card\_ownership.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card_ownership.md)

## Description

harness-and-split: preserve behavior while splitting the 999-line Track Card host into ordered source fragments, then replace the staged-only e2e runner with an isolated real-bob, real-Obsidian runtime and passing baseline probes. Keep baseline evidence distinct from the ownership acceptance added by subsequent phases.

## Notes

[2026-12-04T11:46:15Z · bob-cli-uc.2.1.1] harness-and-split done. Split 249zf-track-card-host.js (999 lines) into 5 ordered fragments (host 255, build 358, reading 202, editor 117, lifecycle 84 lines) with new Build/Reading/Editor/Lifecycle mixins registered in fragments.json, 310-install-methods.js, 374h exports; build regenerates main.js. Replaced stub realRun with isolated real-bob + real-Obsidian baseline runtime (fresh scratch vault/profile, owned Electron, CDP target verified against fixture vault, trust dialog, both view orders, screenshots, cleanup in finally) reusing smoke-lib helpers; fixtures now cover empty archived track, turn choice in play album, hub-only solo walk, authored quote. Baseline suite passes under xvfb-run -a: 15/15 checks, report suite=baseline, no UNRUN (bob 0.6.0, Obsidian Electron). Verified: full test:unit 11214 pass/0 fail, npm run docs:check and docs:inventory:check pass, bob plugins sync deployed. Baseline evidence stays distinct from mount/ownership acceptance (suites mounts/ownership explicitly unimplemented).

## Dependencies

- **Blocks:** [bob-cli-uc.2.1.2](bob-cli-uc.2.1.2.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uc.2.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.1/README.md) | [bob-cli-uc.2.1.1](bob-cli-uc.2.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b896064`](https://github.com/bobs-org/bob-plugins/commit/b896064b59ebd235da8376c8b3ac42aaffc81150) | feat(track-card): split host into fragments and establish real-Obsidian baseline harness | [bob-cli-uc.2.1.1](bob-cli-uc.2.1.1.md) | 2026-12-04 06:47:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uc.2.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-uc.2.1.land--1][2] | Verify child still closed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.2.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.2.1.land.md

<!-- sase:referenced-by:end -->

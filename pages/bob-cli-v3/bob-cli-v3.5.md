# Bead: bob-cli-v3.5 — bob-plugins Ctrl+Enter claim, Alt+G gap picker, and card fixes

[Bead Pages](../README.md) / [bob-cli-v3](README.md) / bob-cli-v3.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.84.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.84.final.w0.md) · **Assignee:** `bob-cli-v3.5` · **Size:** medium
**Created:** 2026-12-06 13:55:53 EST · **Closed:** 2026-12-06 17:34:46 EST
**Plan:** [202612/empty\_gap\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md)

## Description

plugin-keys: route Ctrl+Enter on a ## Gaps row through task-status-cycler to the Gap Note card, add Alt+G with a keyboard-first gap picker, and fix the card's kicker, prefill, and past-day fill button.

## Notes

[2026-12-06T22:34:19Z · bob-cli-v3.5] PROPOSED FOLLOW-UP: test-ledger-tools-choice-pickers.cjs "Parent action and p key" fails on the clean base too (verified on worktree at f99fe6f1) — pre-existing, unrelated to plugin-keys

[2026-12-06T22:34:46Z · bob-cli-v3.5] plugin-keys done: claimGapRow in api.gapNotes v3, Ctrl+Enter claim in cycler completion+vim with fallback, Alt+G gap picker, card kicker/ribbon/prefill/past-day fill fixes. Verified: 101 targeted tests pass, full unit suite clean except pre-existing choice-pickers failure (recorded as follow-up), build:check, docs inventory, docs-check, bob plugins sync deployed

## Dependencies

- **Depends on:** [bob-cli-v3.4](bob-cli-v3.4.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v3.7](bob-cli-v3.7.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-v3.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.5/README.md) | [bob-cli-v3.5](bob-cli-v3.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@62be652`](https://github.com/bobs-org/bob-plugins/commit/62be6526e97d23daf115a1dd13272d26cf0373ce) | feat(gap-notes): claim gap rows via card API, picker, and Ctrl+Enter | [bob-cli-v3.5](bob-cli-v3.5.md) | 2026-12-06 17:35:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v3.5][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.5/README.md

<!-- sase:referenced-by:end -->

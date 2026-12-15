# Bead: bob-cli-4i.7.4 — Mac Complete picker headers, detail strip, Done capsule, and Bob's text and ledger names

[Bead Pages](../README.md) / [bob-cli-4i.7](bob-cli-4i.7.md) / bob-cli-4i.7.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-4i.land` · **Assignee:** `bob-cli-4i.7.4` · **Size:** medium
**Created:** 2026-10-05 18:10:32 EDT · **Closed:** 2026-10-05 19:29:05 EDT
**Plan:** [202610/bang\_task\_complete\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/bang_task_complete_finish.md)

## Description

mac_followups: in bob-mac-capture, show the filtered Today / All open tasks headers, use `TaskCompletePickerIndex.actionLine` in the detail strip, add the Done capsule, render Bob's `task_complete.text` and `struck_in`/`dropped` ledger names, show Bob's locator in the ID prompt, refresh real-bob fixtures, fill the panel test gaps, then commit and get macOS CI green.

## Notes

[2026-10-05T23:29:05Z · bob-cli-4i.7.4--2] macOS CI green on bob-mac-capture 4344a54 (rerun of run 37387930052): fixed testSubtasksAndLeftOpenRows stale expectations to the refreshed real-bob fixture (!sase:root/Sub one/sub1/Sub two/sub2); verified derivation against fixture JSON. One unrelated StartPending flake seen once, green on rerun.

## Dependencies

- **Depends on:** [bob-cli-4i.7.2](bob-cli-4i.7.2.md) ✓ · ⧖ 2026-10-05
- **Depends on:** [bob-cli-4i.7.3](bob-cli-4i.7.3.md) ✓ · ⧖ 2026-10-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-4i.7.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-4i.7.4/README.md) | [bob-cli-4i.7.4](bob-cli-4i.7.4.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@7877976`](https://github.com/bobs-org/bob-mac-capture/commit/787797674c3f0384ba7eb9a176e321db9336518d) | fix(capture): finish the Complete picker and completion preview | [bob-cli-4i.7.4](bob-cli-4i.7.4.md) | 2026-10-05 19:01:47 EDT |
| bob-mac-capture | [`bob-mac-capture@34b6ff0`](https://github.com/bobs-org/bob-mac-capture/commit/34b6ff07322e4c6d0e3aed8470194b4b436190b1) | fix(capture): finish the Complete picker and completion preview | [bob-cli-4i.7.4](bob-cli-4i.7.4.md) | 2026-10-05 19:15:07 EDT |
| bob-mac-capture | [`bob-mac-capture@4344a54`](https://github.com/bobs-org/bob-mac-capture/commit/4344a542133f9a87046aad498be13b71905de6bc) | fix(capture): finish the Complete picker and completion preview | [bob-cli-4i.7.4](bob-cli-4i.7.4.md) | 2026-10-05 19:20:31 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-4i.7.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-4i.7.4--1][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-4i.7.4--2][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4i.7.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-4i.7.4.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-15o.1.6 — The Answer Card shows a root

[Bead Pages](../README.md) / [bob-cli-15o.1](bob-cli-15o.1.md) / bob-cli-15o.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15o.plan.md) · **Assignee:** `bob-cli-15o.1.6` · **Size:** medium
**Created:** 2026-12-24 08:42:56 EST · **Closed:** 2026-12-24 15:21:22 EST
**Plan:** [202612/question\_root\_field.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md)

## Description

answer-card: bob-plugins. Replace the topic field with a root field that is filled in, can be changed, and creates nothing.

## Notes

[2026-12-24T20:21:22Z · bob-cli-15o.1.6] Root replaces topic on the Answer Card (249zi, 249zj, 249zk; bob-ledger-tools 1.211.0, marker bob-question-root-v1, api.answers stays v2). skip_ready_card = no: the card always opens. Beyond the plan's list: the card reloads, and never files unseen, when the task's root changes or a picked root is refused while it is open. Verified on bob-plugins b5b60dc4 plus this change with a bob built from bob-cli 5284715ec: validate passed; unit 14468 of 14470 passed, 0 failed; real-Obsidian answer-card (answered, no answer, inbox, changed root, two old-bob cases), question-close and record-root runs passed; docs-check and the 66 perf tests passed just before the merge of b5b60dc4. Light and dark screenshots looked at for spacing; contrast measured in light, dark and forced colors. Deployed to athena's vault with bob plugins sync. The installed bob on athena (0.10.0+247.g8054e65) still files by topic, so closing a question in Obsidian says to update bob until phase switch (filing_gap = pause).

## Dependencies

- **Depends on:** [bob-cli-15o.1.5](bob-cli-15o.1.5.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [bob-cli-15o.1.8](bob-cli-15o.1.8.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15o.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.6/README.md) | [bob-cli-15o.1.6](bob-cli-15o.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@074396e`](https://github.com/bobs-org/bob-plugins/commit/074396e4fd7772c26fc9d99e415100954a1b9dfc) | feat(ledger-tools): file answers by root on the Answer Card | [bob-cli-15o.1.6](bob-cli-15o.1.6.md) | 2026-12-24 15:22:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15o.1.6][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.6/README.md

<!-- sase:referenced-by:end -->

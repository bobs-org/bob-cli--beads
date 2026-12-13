# Bead: bob-cli-x9.9 — Subscription suggestions match every payment

[Bead Pages](../README.md) / [bob-cli-x9](README.md) / bob-cli-x9.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6i.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6i.plan.md) · **Assignee:** `bob-cli-x9.9` · **Size:** medium
**Created:** 2026-12-12 10:11:58 EST · **Closed:** 2026-12-12 19:37:39 EST
**Plan:** [202612/ten\_bug\_beads.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md)

## Description

stable-needles: group charges that differ only by a payment code and prove each suggested needle (bob-cli-vx).

## Notes

[2026-12-13T00:37:18Z · bob-cli-x9.9] PROPOSED FOLLOW-UP: A suggested bank needle can still fail once pasted, in two cases that predate this phase. (1) A masked number: monthly charges named ACME HOSTING 48213, 48999, ... suggest match "Acme Hosting ••••". The journal is masked, so bank check matches it, but bank import matches the raw statement text, so the next imported row gets no subscription link. (2) A comma: "Boxwood, Inc Media" is suggested as one match, but bob records new splits list values on commas and writes two, "Boxwood" and "Inc Media". Both were reproduced with a throwaway CLI test. The code is candidate_needle in src/native/bank/check_subscriptions.rs and split_list_members in src/native/records/schema.rs.

[2026-12-13T00:37:23Z · bob-cli-x9.9] PROPOSED FOLLOW-UP: The bob-plugins subscription create form cannot use bank check suggestions properly (found by reading the code, not run in Obsidian). In plugins/bob-ledger-tools/src/248h-plugin-bank-subscription-linker.js, bankSubscriptionCandidateProposal looks for a finding with the path and line of the bank row, but candidate findings always have path .bob/bank and line null, so it never finds one. If it did, bankSubscriptionCreateStageInit would keep only match[0], while a suggestion can now hold several match texts.

[2026-12-13T00:37:28Z · bob-cli-x9.9] Choice for the land agent to check: the plan proves needles only against the journal, and a payment code passes that test for its own single charge. In the state reported in bob-cli-vx (two charges, two months apart) that would still suggest "Google Cloud 4l2t4". So when charges meet the name rules for a merge but fail the timing or amount check, they stay separate and are listed with match null and no rule, following uncertain_needle = omit_needle. Also, every merged charge must fit in one steady run, and each last word must appear on only one charge, so a stray or repeating product name never joins.

[2026-12-13T00:37:39Z · bob-cli-x9.9] Verified: the four new regression tests failed before the fix and pass after it. Four monthly Google Cloud charges with different codes in both spellings give one suggestion matching all four, and a CLI test runs that suggested command and confirms the record owns all four. Merchants sharing two words, all-letter endings, and repeating product names never merge. Ordinary candidates are unchanged: bank check findings on the real vault were identical before and after. docs/bank.md is updated. just check and just docs-check pass. No epic-symbol entries. Closed bob-cli-vx.

## Dependencies

- **Blocks:** [bob-cli-x9.10](bob-cli-x9.10.md) ✓ · ⧖ 2026-12-12
- **Depends on:** [bob-cli-x9.8](bob-cli-x9.8.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-x9.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.9/README.md) | [bob-cli-x9.9](bob-cli-x9.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7b47613`](https://github.com/bobs-org/bob-cli/commit/7b4761352ea29558e88d76e9bdd33989b522acc7) | fix(bank): suggest match text that survives payment codes | [bob-cli-x9.9](bob-cli-x9.9.md) | 2026-12-12 19:38:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.9][1] | Confirm the close landed | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.9/README.md

<!-- sase:referenced-by:end -->

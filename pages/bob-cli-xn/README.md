# Bead: bob-cli-xn — Bank subscription create form never finds its candidate and keeps only one match text

[Bead Pages](../README.md) / bob-cli-xn

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** medium
**Created:** 2026-12-12 20:16:16 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-xm][1] | The create form shows the match text that bank check suggests |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xm/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-x9.9 (PROPOSED FOLLOW-UP note #2), confirmed in source and triaged by the bob-cli-x9 land agent; not run in Obsidian. Repo: bob-plugins (linked).

**Root cause.** In `plugins/bob-ledger-tools/src/248h-plugin-bank-subscription-linker.js`:

1. `bankSubscriptionCandidateProposal` looks for a `bank_subscription_candidate` finding whose `path` and `line` equal the bank row's. `bob bank check` always reports those findings with path `.bob/bank` and line `null`, so it never finds one, and the create form always starts from the row's payee alone.
2. `bankSubscriptionCreateStageInit` keeps only `proposalMatches[0]`. Since bob-cli 7b476135 a suggestion can hold several texts, one per statement spelling, and all of them are needed to match every charge.

The unit test hides the first problem: its fixture invents `path: "bank/2026-11.md", line: 2`.

**Fix.** Find the proposal by matching its `match` texts against the row with the same folded test bob uses (or have bob add the candidate's row locations as an additive field, which is sturdier). Keep every match text in the form and pass them all to `bob records new`. Replace the test fixture with real `bob bank check -f json` output. Handle `match: null`.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/248h-plugin-bank-subscription-linker.js bankSubscriptionCandidateProposal, bankSubscriptionCreateStageInit
`

Compare `item.path === path && Number(item.line) === line` in `bankSubscriptionCandidateProposal` with the finding built in bob-cli `append_candidate_findings` (`path: ".bob/bank"`, `line: None`). Number(null) is 0, which is never a bank row line.


The Obsidian create form never offers the title, cadence, amount, or match text that bank check worked out, so a record made there can miss later charges.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xn: Bank subscription create form never finds its candidate and keeps only one match text [ready]"]
```

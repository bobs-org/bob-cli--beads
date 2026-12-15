# Bead: bob-cli-m5 — + Rule from the bank Category card through the guarded rule.add writer

[Bead Pages](../README.md) / bob-cli-m5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-lt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lt.land.md) · **Size:** medium
**Created:** 2026-11-15 23:14:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-m3][1] | Both add rule.add-backed gestures to the Category card; coordinate keys and staging code |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m3/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add a `+ Rule` stage to the bank Category card (bob-plugins `247`/`248g` pattern). While filing a waiting row, one gesture opens an inline stage pre-filled from the row: Match is bob's suggested statement needle for the row's description, Category is the highlighted tile, and Payee is the row's cleaned payee. The stage dry-runs `rule.add` through the existing plugin config-update service and shared guarded session (`248d`/`248e`/`242aa`), paints bob's consequence line ("adds rule N: VENMO → ↔️ Transfer · future imports and hints; filed rows don't change", plus any read-time-dead warning), and Enter applies it as one `bank.md` commit before filing the row as a hotkey does.

bob may need to expose the suggested needle for a row (for example on `bob bank list` rows, or by reusing `check_subscriptions` `candidate_needle`) so the plugin never derives match patterns itself. The key must not collide with category letters/digits or the existing `+`/`=` New category opener.


Proposed by the plan:202611/bank_setup_render_and_edit.md "Integration and land-agent acceptance" item 4 ("the optional `+ Rule` from the Category card") and triaged by the bob-cli-lt land agent. The epic lists "`+ Rule` from the Category card" as out of scope by design: rules are added from the Bank Setup card's Rules section today. Related but distinct: bob-cli-m3 adds a rule-backed "Not a subscription" dismissal in the same Category card; coordinate key bindings and the rule.add staging code with it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-m5: + Rule from the bank Category card through the guarded rule.add writer [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-lt.land][1] | Verify links and status after timed-out update | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lt.land.md

<!-- sase:referenced-by:end -->

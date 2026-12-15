# Bead: bob-cli-m3 — Dismiss a subscription candidate from the Category card through the guarded bank rule.add writer

[Bead Pages](../README.md) / bob-cli-m3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ls.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ls.land.md) · **Size:** medium
**Created:** 2026-11-15 22:53:25 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ls][1] | Subscriptions album epic: owns candidate findings, the proposal JSON, and the Category-card linker this action extends |
| related | [bead:bob-cli-lt][2] | Bank setup epic: owns the guarded rule.add op and the plugin config-update service this action would call |
| related | [bead:bob-cli-m5][3] | Both add rule.add-backed gestures to the Category card; coordinate keys and staging code |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ls/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lt/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m5/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add a one-gesture "Not a subscription" dismissal for `bank_subscription_candidate` rows. It writes the dismissal `bank.rules` entry through bob-cli-lt's guarded `bob bank config update` `rule.add` op, so nobody hand-edits bank.md YAML.

Today:
- `bob bank check` candidate hints end with "or add this bank.rules entry: `{ match: …, payee: …, cat: … }`" (`src/native/bank/check_subscriptions.rs` `dismissal_rule`). The plugin's candidate ghost chip (`⟳ subscription?`) opens the Category-card subscription linker (bob-plugins `248h-plugin-bank-subscription-linker.js`). The linker offers only "link to a record" or "+ New subscription…".
- Under the bob-cli-ls plan (design call 2: "A bank rule is a candidate's dismissal"), dismissing a false candidate still means pasting YAML into bank.md.

bob-cli-lt then shipped:
- a guarded `rule.add` op (`src/native/bank/config_update/protocol.rs` `parse_rule_add`: `match`, `payee`, `cat`, `link`, `position`) with a fingerprint check, preview, and an inverse restore;
- the plugin config-update service (bob-plugins `248d`/`248e`).

Sketch:
1. bob-cli: add an optional `dismissal` object to each candidate finding's JSON `proposal`, shaped as a ready `rule.add` op (`{op: "rule.add", match, payee, cat}`). Reuse `dismissal_rule`'s needle, title, and category so the CLI hint and JSON agree.
2. bob-plugins: in the linker (on candidate rows and in the context strip), add a "Not a subscription" action. It previews and applies that op through the existing config-update service, then refreshes. The row stops being a candidate because a rule now matches.

Tests use fictional merchants only.


bob-cli-ls (the subscriptions album) was planned before bob-cli-lt's guarded bank-config writer existed. Its approved scope is a paste-ready rule hint, with no dismiss action in the Category card. bob-cli-lt owns the bank: writer and the Setup card, not subscription candidates. Neither epic's plan includes this gesture, so it is a new cross-feature capability. It is not a defect in either epic.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-m3: Dismiss a subscription candidate from the Category card through the guarded bank rule.add writer [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-lt.land][1] | Candidate duplicate for bob-cli-lt follow-up triage | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lt.land.md

<!-- sase:referenced-by:end -->

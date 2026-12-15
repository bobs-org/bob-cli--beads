# Bead: bob-cli-q6 — Bank as a proper property card: folded Setup, hidden native Properties, and the \`\_\` fold key

[Bead Pages](../README.md) / bob-cli-q6

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1g2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1g2.md) · **Assignee:** `bob-cli-q6.land`
**Created:** 2026-11-25 12:49:31 EST · **Closed:** 2026-11-26 08:34:46 EST
**Plan:** [202611/bank\_property\_card\_fold.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bank_property_card_fold.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/bank_property_card_fold.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bank_property_card_fold.md

<!-- sase:links:end -->

## Description

The bank card on bank.md owns the note top as a title-slot property card whose Setup folds by default (problems stay visible), native Obsidian Properties hide behind the fail-open coordinator, and a guarded bare `_` folds the card's own section on bank, album, record, area, and project cards.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-q6.1](bob-cli-q6.1.md) | Shared fold kit, the \`\_\` key, the command, and album Schema | ✓ closed | medium | 2026-11-25 | 1 | 2 |
| [bob-cli-q6.2](bob-cli-q6.2.md) | Setup collapses by default and the folded card stays honest | ✓ closed | medium | 2026-11-25 | 1 | 1 |
| [bob-cli-q6.3](bob-cli-q6.3.md) | The bank card moves into the title slot and owns the title | ✓ closed | medium | 2026-11-25 | 1 | 1 |
| [bob-cli-q6.4](bob-cli-q6.4.md) | Hide native Properties on bank.md behind the fail-open gate | ✓ closed | medium | 2026-11-25 | 1 | 7 |
| [bob-cli-q6.5](bob-cli-q6.5.md) | The \`\_\` key reaches record, area, and project folds | ✓ closed | medium | 2026-11-25 | 1 | 1 |
| [bob-cli-q6.6](bob-cli-q6.6.md) | Area strip, screenshot review, and passive-rendering proof | ✓ closed | small | 2026-11-25 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-q6: Bank as a proper property card: folded Setup, hidden native Properties, and the `_` fold key [closed]"]
    n1["bob-cli-q6.1: Shared fold kit, the `_` key, the command, and album Schema [closed]"]
    n2["bob-cli-q6.2: Setup collapses by default and the folded card stays honest [closed]"]
    n3["bob-cli-q6.3: The bank card moves into the title slot and owns the title [closed]"]
    n4["bob-cli-q6.4: Hide native Properties on bank.md behind the fail-open gate [closed]"]
    n5["bob-cli-q6.5: The `_` key reaches record, area, and project folds [closed]"]
    n6["bob-cli-q6.6: Area strip, screenshot review, and passive-rendering proof [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n5
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-q6.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q6.1.md) | [bob-cli-q6.1](bob-cli-q6.1.md) | 2 |
| [bbugyi200.athena.bob-cli-q6.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q6.2/README.md) | [bob-cli-q6.2](bob-cli-q6.2.md) | 1 |
| [bbugyi200.athena.bob-cli-q6.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q6.3/README.md) | [bob-cli-q6.3](bob-cli-q6.3.md) | 1 |
| [bbugyi200.athena.bob-cli-q6.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q6.4.md) | [bob-cli-q6.4](bob-cli-q6.4.md) | 7 |
| [bbugyi200.athena.bob-cli-q6.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q6.5/README.md) | [bob-cli-q6.5](bob-cli-q6.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@1ff10aa`](https://github.com/bobs-org/bob-plugins/commit/1ff10aa40e7f0b5a1c290bbdfb1897466168fcd3) | feat(bob-ledger-tools): add shared property-card folding | [bob-cli-q6.1](bob-cli-q6.1.md) | 2026-11-25 13:59:27 EST |
| bob-plugins | [`bob-plugins@bdb85e3`](https://github.com/bobs-org/bob-plugins/commit/bdb85e34dca948c36e547937d45df3caabb5d50a) | fix(plugins): refine album schema and rebuild bundles | [bob-cli-q6.1](bob-cli-q6.1.md) | 2026-11-25 16:05:52 EST |
| bob-plugins | [`bob-plugins@fbe5fd8`](https://github.com/bobs-org/bob-plugins/commit/fbe5fd864f9c2c5c78ed32fcf2a912661a75d06b) | feat(bob-ledger-tools): fold bank Setup by default with honest attention | [bob-cli-q6.2](bob-cli-q6.2.md) | 2026-11-25 16:27:05 EST |
| bob-plugins | [`bob-plugins@a71a59d`](https://github.com/bobs-org/bob-plugins/commit/a71a59dba5f13bb4831af19bb336a60b77c7654f) | feat(bob-ledger-tools): fold record, area, and project details with \_ | [bob-cli-q6.5](bob-cli-q6.5.md) | 2026-11-25 16:40:42 EST |
| bob-plugins | [`bob-plugins@7d53d18`](https://github.com/bobs-org/bob-plugins/commit/7d53d18912f386472f9d87f00d32c6d38111ab93) | feat(bank): bank card owns note top with kit title block | [bob-cli-q6.3](bob-cli-q6.3.md) | 2026-11-25 17:15:17 EST |
| bob-cli | [`1ca74ec`](https://github.com/bobs-org/bob-cli/commit/1ca74ece68165cc6fc07af59fe4e2bedf7519f4f) | docs(bank): document evidence-gated Properties | [bob-cli-q6.4](bob-cli-q6.4.md) | 2026-11-25 18:24:50 EST |
| bob-plugins | [`bob-plugins@b2e6ea1`](https://github.com/bobs-org/bob-plugins/commit/b2e6ea1f02e1510df1c8dece7e034c32adf2101e) | feat(property-card): gate Properties takeover on evidence | [bob-cli-q6.4](bob-cli-q6.4.md) | 2026-11-25 18:29:15 EST |
| bob-plugins | [`bob-plugins@4c32842`](https://github.com/bobs-org/bob-plugins/commit/4c328428bcfbcde8943088347c04100cec78860b) | test(frontmatter): correct bank takeover matrix expectations | [bob-cli-q6.4](bob-cli-q6.4.md) | 2026-11-25 18:55:00 EST |
| bob-plugins | [`bob-plugins@13b936e`](https://github.com/bobs-org/bob-plugins/commit/13b936ea96fd36fd01735243754aefe082867a57) | fix(e2e): use active note path in bank gate probe | [bob-cli-q6.4](bob-cli-q6.4.md) | 2026-11-25 19:29:09 EST |
| bob-plugins | [`bob-plugins@996c718`](https://github.com/bobs-org/bob-plugins/commit/996c718f534801371e3601bac110a80917d3e268) | fix(bob-ledger-tools): restore bank ownership after eligibility changes | [bob-cli-q6.4](bob-cli-q6.4.md) | 2026-11-25 20:16:02 EST |
| bob-plugins | [`bob-plugins@3f9b8af`](https://github.com/bobs-org/bob-plugins/commit/3f9b8af2786efa0584f9da192d3739b4428ad757) | fix(ledger-tools): reacquire bank ownership after title mount | [bob-cli-q6.4](bob-cli-q6.4.md) | 2026-11-25 20:42:12 EST |
| bob-plugins | [`bob-plugins@dc6c76f`](https://github.com/bobs-org/bob-plugins/commit/dc6c76f4336d20482aa45a45dda97710ee8aa6e9) | fix(ledger-tools): defer bank ownership until mount settles | [bob-cli-q6.4](bob-cli-q6.4.md) | 2026-11-25 21:07:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6h.cdx][1] | Inspect canceled property-card epic | 1 |
| read-by | [agent:research.6h.cld][2] | Research canceled epic to plan bank.md area-note removal | 1 |
| read-by | [agent:research.6h.gem][3] | Inspect canceled epic bob-cli-q6 for bank.md research | 1 |
| read-by | [agent:research.6h.grk][4] | Need the canceled bank property card epic scope, close reason, and remaining work | 1 |
| read-by | [agent:research.6h.mus][5] | Research bank.md area-note removal and property card impact | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6h.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6h.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6h.gem/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6h.grk/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6h.mus/README.md

<!-- sase:referenced-by:end -->

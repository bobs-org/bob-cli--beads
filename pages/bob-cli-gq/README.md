# Bead: bob-cli-gq — Opt-in backfill of the period-note tree for 2023-2025 dailies (bob periods migrate -s 2023-01-02)

[Bead Pages](../README.md) / bob-cli-gq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-gh.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gh.land/README.md) · **Size:** medium
**Created:** 2026-11-03 17:32:43 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gh][1] | Proposed by bob-cli-gh.9 rollout; extends bob periods migrate beyond the ISO-2026 tree |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gh/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Extend the period-note tree back to the 2023-2025 daily notes on Bryan's explicit opt-in: run `bob periods migrate -s 2023-01-02` as a dry run, review what it would create, adopt, and re-parent (including the existing zorg-index year notes 2024.md and 2025.md, which `bob periods list -p` currently reports as unscaffolded or stale-instructions info rows), then apply it with `-a` as one verified vault_rewrite commit and confirm `bob periods list -p` shows no dangling_daily_parent or missing_period_note rows for those years. Ledger data starts 2026-05-28, so backfilled weeks render as not tracked rather than zero. Proposed by bob-cli-gh.9 (PROPOSED FOLLOW-UP #2).


The bob-cli-gh plan scoped migration to the ISO-2026 tree and made older backfill opt-in; rewriting about three years of daily-note parents is a vault-wide change Bryan has to choose explicitly.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gq: Opt-in backfill of the period-note tree for 2023-2025 dailies (bob periods migrate -s 2023-01-02) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3b.cld][1] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->

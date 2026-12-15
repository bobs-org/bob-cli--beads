# Bead: bob-cli-fr — Stats human output prints journal\_gap warnings twice

[Bead Pages](../README.md) / bob-cli-fr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fl.3.1.land` · **Size:** small
**Created:** 2026-11-02 04:06:50 EST

## Description

Deduplicate human warnings without losing distinct warnings. compute.rs deduplicates metric warnings into report.warnings, but render.rs::warning_lines then appends all metric.warnings again. The function is unchanged since 9be32d97. The current clean-vault golden in tests/cli/stats_clock.rs repeats journal_gap twice. A pre-clock workspace binary independently prints it twice on the isolated stats fixture. Add a regression for overview/detail showing one copy, retain distinct warning identities, and update the affected human golden.

---

\## Bug

- **Location:** `src/native/stats/render.rs::warning_lines`

Use an isolated copy of tests/fixtures/stats/vault with BOB_NOW=2026-10-11 12:00:00 and NO_COLOR=1; bob stats -r 2026-10-08..2026-10-11 prints the identical Oct 9 journal_gap warning twice. tests/cli/stats_clock.rs::clean_vault_keeps_default_human_output_and_numbers currently pins both copies.

Every metric-level diagnostic is repeated in human reports, adding noise and implying multiple faults.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fr: Stats human output prints journal_gap warnings twice [ready]"]
```

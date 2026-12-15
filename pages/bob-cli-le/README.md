# Bead: bob-cli-le — Bank UI e2e chip-today fails: FIXTURE\_TODAY is hard-coded to 2026-11-12, so the daily chip omits waiting

[Bead Pages](../README.md) / bob-cli-le

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-lc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lc.land.md) · **Size:** small
**Created:** 2026-11-13 15:57:06 EST · **Closed:** 2026-11-27 10:07:41 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-m7][1] | same existing bank UI e2e script; chip-today did not fail this run |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m7/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-lc.7 (note #1, PROPOSED FOLLOW-UP) and triaged by the bob-cli-lc land agent.

\## What fails

`scripts/obsidian-bank-ui-e2e.cjs` (bob-plugins, real Obsidian under xvfb) records
`chip-today` as FAIL with reason `today chip missing waiting`. bob-cli-lc.7 saw it red on
2026-11-13 on a tree where it was already red before that phase's changes; the Category
card work never touched the daily chip (`241n-plugin-bank-daily-chip.js`) or its model.

\## Root cause (read from source, bob-plugins master b2a77a7)

- `scripts/obsidian-bank-ui-e2e-lib.cjs:9` hard-codes `const FIXTURE_TODAY = "2026-11-12";`
  and the e2e opens that day's daily note, then asserts the chip text contains `waiting`
  (`assertChip(..., { waiting: true })`, lib line ~854).
- `plugins/bob-ledger-tools/src/241l-plugin-bank-cards-model.js:289` sets
  `waitingAll` only when `date === today` (the plugin's clock date). On any real date after
  2026-11-12 the fixture "today" is a past day, so `waitingAll` is `null` and the chip
  (`241n-plugin-bank-daily-chip.js:209`) omits the `· N waiting` suffix.

So the assertion is a time bomb that went red the day after the fixture was written.

\## Fix direction

Derive the fixture's today from the clock the plugin uses (or pin the plugin's clock in
the e2e the way other real-Obsidian e2e scripts pin time), keep the historical-day chip
assertion (`waiting: false`) on a genuinely past day, and rerun the full bank UI e2e.

---

\## CI failure

- **Node:** `scripts/obsidian-bank-ui-e2e.cjs chip-today`

Deterministic: the e2e asserts waiting on a hard-coded 2026-11-12 'today' while the model only reports waiting when the note date equals the clock date, so it fails on every date after 2026-11-12.

## Notes

[2026-11-27T15:07:41Z · 1h4] Triage 2026-11-27: bob-plugins 008700bd replaced the daily chip with the Bank Badge; badge-today gates waiting on report.waiting.period (241n-plugin-bank-badge-model.js:139,307-324), not date===today. Checked from source; real-Obsidian e2e not rerun.

## +1 Evidence

> **+1** by `bob-cli-lc.land` · 2026-11-13 16:43:44 EST
> **Observed since:** 2026-11-13 16:05:19 EST
>
> Independent repro: scripts/obsidian-bank-ui-e2e.cjs still fails only chip-today after Category-card landing-fixes; walk-card-layout, walk-learn-coffee, and walk-learn-accept pass.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-le: Bank UI e2e chip-today fails: FIXTURE_TODAY is hard-coded to 2026-11-12, so the daily chip omits waiting [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-lt.land][1] | Pre-existing bank e2e failure the landing tale will hit | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lt.land.md

<!-- sase:referenced-by:end -->

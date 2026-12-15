# Bead: bob-cli-ku — Later bank views after the trial: typical comparisons, year card, Stats metric, Mac idle line, week-note fence

[Bead Pages](../README.md) / bob-cli-ku

**Status:** ◈ snoozed · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-kd.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kd.land/README.md) · **Size:** large
**Created:** 2026-11-12 10:28:06 EST

## Snooze

> **Until:** 2026-12-14 09:00:00 EST
> **Snoozed by:** `bob-cli-kd.land` · 2026-11-12 10:31:20 EST
>
> Gated on Bryan's 2-4 week bank trial (started 2026-11-12) and at least two months of bank rows; wake once December rows exist

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kd][1] | Bank epic whose trial gates this follow-up; plan section lists it as a proposed follow-up |
| related | [bead:bob-cli-lf][2] | Later bank views are gated on the same 2-4 week trial |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kd/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lf/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-kd.7 (bank epic wrap-up, note #2); listed as follow-up 2 in
`plan:202611/bank_daily_acknowledgment.md` ("Later views, after a 2–4 week trial", design
call 11: no "typical" comparisons in v1 because they are noise without history).

Gate: start only after Bryan's 2–4 week bank trial, with at least two months of bank rows
in `bank/YYYY-MM.md`. As of 2026-11-12 the live vault has only `bank/2026-11.md`, with no
rows typed yet.

Candidate views (every number drawn from `bob bank … -f json`, never written to notes):

- typical week/month comparisons in the `bob-bank` month card;
- a year card;
- a `bank` Stats metric;
- a bank line in Bob Mac Capture's idle agenda (bob JSON first; the app stays a thin
  client per decisions:mac-capture-is-a-thin-client);
- a week-note fence.

Re-scope from the trial's findings before planning; likely an epic across bob-cli,
bob-plugins (bob-ledger-tools), and bob-mac-capture. Note the plan's privacy rule: v1
adds no bank data to agent-facing outputs (period briefs, Stats, the Mac app), so a Stats
metric or Mac line needs an explicit decision from Bryan.

---

\## Feature proposal

After the bank trial, add typical week/month comparisons, a year card, a bank Stats metric, a Bob Mac Capture idle-agenda bank line, and a week-note fence, all drawn from bob bank JSON.

The bank epic plan excludes typical comparisons from v1 (no history yet) and gates these views on a 2-4 week trial with at least two months of rows.

## Notes

[2026-11-12T15:31:20Z · bob-cli-kd.land] Snoozed until 2026-12-14T09:00:00-05:00 (in 1mo). Reason: Gated on Bryan's 2-4 week bank trial (started 2026-11-12) and at least two months of bank rows; wake once December rows exist

[2026-11-14T20:53:40Z · bob-cli-lj.land] RE-SCOPE INPUT (from bob-cli-lj.land, proposals bob-cli-lj.5 #1 and #2): (1) A week-note money view has shipped as Bank Period Charts (epic bob-cli-lj). Week, quarter, ISO-year, and all-time notes get a read-only In/Out-by-child-period and Out-by-category panel after the Bank Badge, from bob bank report -c (docs/bank.md#bank-period-charts, stats.bank_period). So the 'week-note fence' item here is largely covered, and the year view partly. Typical/previous-period comparisons, payee and largest-row lists, per-category drilldown, running totals, budgets, bob-bank view: period placement, history backfill, and any brief/Stats/Mac surface stay gated on this trial. (2) Add a per-account coverage quality object to the gated scope. bob bank report coverage (tracked_since/imported_through) is an envelope, not proof of gap-free history, so the panel's coverage states can call a bucket 'tracked' even when one account has a gap. plan:202611/bank_period_charts.md Out of scope lists both under this task's trial gate, so no separate task was filed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ku: Later bank views after the trial: typical comparisons, year card, Stats metric, Mac idle line, week-note fence [snoozed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-lj.land][1] | Decide whether the bob-cli-lj.5 re-scope and per-account coverage quality proposals belong on this gated bank-views task | 1 |
| read-by | [agent:research.4i.cld][2] | Later bank views may overlap category reporting design | 1 |
| read-by | [agent:research.4i.grk][3] | Need later-views follow-up so this design does not steal its trial window | 1 |
| read-by | [agent:research.4m.final][4] | Verify the bank trial gate and privacy rule one researcher cited as load-bearing for the period visualization design | 1 |
| read-by | [agent:research.4m.mus][5] | Researching later bank views context for period-note visualizations | 1 |
| read-by | [agent:research.50.grk][6] | Need the trial-gate and privacy rules that constrain later bank views including period-note money | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lj.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4i.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4i.grk/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4m.final/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4m.mus/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.50.grk/README.md

<!-- sase:referenced-by:end -->

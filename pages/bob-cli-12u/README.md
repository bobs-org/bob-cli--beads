# Bead: bob-cli-12u — Bank month day headings always say 'nothing posted': marks read state.report, but the bank service sends state.results\[key\].report

[Bead Pages](../README.md) / bob-cli-12u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-12t](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12t/README.md) · **Size:** small
**Created:** 2026-12-22 08:20:29 EST

## Description

Found while planning bob-cli-12t (Fix bank row flags). In the attached recording every day heading in `bank/2026-12.md` reads "nothing posted", including days with posted rows (Dec 17, Dec 18, Dec 21), while `bob bank report -m 2026-12 -f json` returns correct totals for those days.

Cause: `bankMountState()` in `plugins/bob-ledger-tools/src/241j-plugin-bank-data.js` hands subscribers `{ results: { [key]: { report } }, stale, error, generation, today }`. Both subscribers in `241p-plugin-bank-marks.js` (`bankMarkWatchActiveMonth`, `bankMarkEnsureMonthSubscription`) read `state.report`, which never exists, so `bankMarkReport` stays null and `bankMarkReports` stays empty. `bankHeadingPresentation(heading, null)` then labels the day "nothing posted".

The same missing month report means flag and subscription chips on months other than the current one never see bob's `flag_tasks` / `subscription` data and use only the metadata-cache fallback. The current month is covered by `bankMarkCatalogs()`.

The unit tests hide it: `scripts/test-ledger-tools-bank-marks.cjs` stubs `apiBankSubscribe` with `subscriber({ report, ... })`, a shape the real service never sends.

Suggested fix: read the report from `state.results[key]`, as `241m-plugin-bank-cards.js` does, make the stubs send the real shape, and separate "report not loaded" from "nothing posted" in the heading label.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/241p-plugin-bank-marks.js (bankMarkWatchActiveMonth, bankMarkEnsureMonthSubscription) vs 241j-plugin-bank-data.js (bankMountState)`

Open bank/2026-12.md in Live Preview with bank marks on. Every day heading shows 'nothing posted', while bob bank report -m 2026-12 -f json gives non-zero out_cents for Dec 17, 18 and 21.

Bryan's bank month notes show wrong day totals, and flag and subscription chips on past months miss bob's resolved status.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12u: Bank month day headings always say 'nothing posted': marks read state.report, but the bank service sends state.results[key].report [open]"]
```

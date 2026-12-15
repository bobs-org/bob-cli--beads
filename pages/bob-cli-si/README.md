# Bead: bob-cli-si — Delete the one-time 'Properties moved to -0' bare-\_ hint once the -0 habit has settled

[Bead Pages](../README.md) / bob-cli-si

**Status:** ◈ snoozed · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-sa.land` · **Size:** small
**Created:** 2026-11-30 20:30:34 EST

## Snooze

> **Until:** 2026-12-15 09:00:00 EST
> **Snoozed by:** `bob-cli-sa.land` · 2026-11-30 20:30:53 EST
>
> The hint exists to ease the week-old _ habit after bob-cli-sa shipped -0 on 2026-11-30; removing it is only useful once that transition has passed.

## Description

Planned by epic bob-cli-sa (plan 202611/cabinet_minus_zero_dash_ladder.md, decision `underscore_hint = yes`): "The `minus-switch` worker records a `PROPOSED FOLLOW-UP:` to delete it after the transition." bob-cli-sa.3 never recorded that note, so the bob-cli-sa land agent files it here.

\## What to remove (bob-plugins, bob-ledger-tools)

The epic moved Properties from bare `_` to `-0` and added a one-time per-session footer hint, `Properties moved to -0`, on the first bare `_` in Live Preview Vim normal mode on a view with a mounted Properties foot. Once Bryan's `_` habit has faded, delete it:

- `src/248m-plugin-schema-double-equals.js`: `schemaDoubleEqualsUnderscoreHintEligible`, `schemaDoubleEqualsShowUnderscoreHint`, the `PROPERTY_CARD_UNDERSCORE_HINT_DURATION_MS` constant, the `propertyCardUnderscoreHint{Shown,Timer,Token}` fields and their teardown, and the `key === "_"` branch in `handleSchemaDoubleEqualsKeydown`.
- `src/240wm-plugin-cabinet-pick.js`: the `event.__bobCabinetWasArmed` marker set on `_` while a pick is armed (it exists only to suppress the hint).
- Tests: the hint cases in `scripts/test-ledger-tools-schema-double-equals.cjs` and `scripts/test-ledger-tools-cabinets-keys.cjs`; keep coverage that bare `_` and `-_` reach Vim unconsumed.
- Docs: the hint sentences in `docs/cabinets.md` and `docs/develop/architecture.md`.

Then `npm run build`, `npm test` (or the focused cabinets-keys, schema-double-equals, walker-footer suites plus `npm run build:check`), `npm run docs:check`, and `bob plugins sync`. No memory strand mentions the hint.

---

\## Feature proposal

Remove the transitional 'Properties moved to -0' footer hint and its plumbing from bob-ledger-tools, keeping bare _ as a pure Vim motion.

The bob-cli-sa plan shipped the hint deliberately for the transition and scheduled its removal as a later follow-up; deleting it now, the same day the grammar changed, would defeat the hint's purpose.

## Notes

[2026-12-01T01:30:53Z · bob-cli-sa.land] Snoozed until 2026-12-15T09:00:00-05:00 (in 15d). Reason: The hint exists to ease the week-old _ habit after bob-cli-sa shipped -0 on 2026-11-30; removing it is only useful once that transition has passed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-si: Delete the one-time 'Properties moved to -0' bare-_ hint once the -0 habit has settled [snoozed]"]
```

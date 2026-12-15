# Bead: bob-cli-ny — Retire the intentions legacy fallback readers and one-release Headline aliases

[Bead Pages](../README.md) / bob-cli-ny

**Status:** ◈ snoozed · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nh.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.land.md) · **Size:** large
**Created:** 2026-11-20 10:51:51 EST

## Snooze

> **Until:** 2026-11-27 09:00:00 EST
> **Snoozed by:** `bob-cli-nh.land` · 2026-11-20 10:58:36 EST
>
> Plan says retire the legacy fallbacks after one release; let the 2026-11-20 adoption and host bob updates soak for a week first.

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-nz][1] | Sibling retirement deferred by the same plan; both touch period scaffolds, migrate steps, and docs/periods.md. |
| related | [bead:bob-cli-o0][2] | Retiring the derived capture-pomodoros headline key must coordinate with the Mac intentions panel, a consumer of that JSON. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-nz/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-o0/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Retire the one-release legacy fallback readers that bob-cli-nh (Intentions, summary, and reflection) kept so un-migrated notes still read. Today `src/native/intentions/fields.rs::read` falls back through `src/native/intentions/legacy.rs` (daily `**Headline:**`/`**Reflection**:` preamble via `parse_daily_headline`/`opening_headline`, week `## Intentions`, quarter `## Outcomes`, year `## Theme` + `## Outcomes`, period `## Reflection`, and the Review opener paragraph) whenever a frontmatter field is absent, with `FieldProvenance::Legacy`/`LegacyReview`. The `missing_headline` alias and `**Headline:**` Review-opener acceptance in `bob periods draft` are documented as one-release aliases in docs/periods.md, and the capture-pomodoros JSON still emits the derived `headline` key.

Proposed scope: remove the read-time fallbacks and the one-release aliases, keep (or deliberately retire) the `bob periods migrate` intentions step that still needs the legacy shape parsers, drop the `legacy_period_text` finding or keep it as a pure detector, update docs/periods.md, docs/capture.md, and the CLI/golden tests. Decide the fate of the `headline` JSON key with Bob Mac Capture (it is a contract consumer).

Evidence the precondition holds: bob-cli-nh.8 migrated the live vault on 2026-11-20 (vault commits b52e6eb07 and db9299154) and `bob periods list -p` now reports zero `legacy_period_text` (rechecked by the bob-cli-nh land agent on 2026-11-20: only the pre-existing 2024.md/2025.md `unscaffolded` errors remain).


The approved plan plan:202611/period_intentions.md lists "Retiring the period callouts and the legacy fallback" under Out of scope and asks the adopt phase to record "retire the legacy fallback readers after one release" as a follow-up: the fallbacks had to ship so hosts and notes could migrate safely, and retiring them before a release has soaked would strand any host or note still on the old shapes. Proposed by bob-cli-nh.8 note #2; triaged by the bob-cli-nh land agent.

## Notes

[2026-11-20T15:58:36Z · bob-cli-nh.land] Snoozed until 2026-11-27T09:00:00-05:00 (in 7d). Reason: Plan says retire the legacy fallbacks after one release; let the 2026-11-20 adoption and host bob updates soak for a week first.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ny: Retire the intentions legacy fallback readers and one-release Headline aliases [snoozed]"]
```

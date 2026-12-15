# Bead: bob-cli-l2 — gcal sync -n with -D drops the synced day: sync\_args\_read\_last\_n\_days\_aliases\_and\_default\_to\_none fails on master

[Bead Pages](../README.md) / bob-cli-l2

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +8
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.dp` · **Size:** medium
**Created:** 2026-11-12 15:51:46 EST · **Closed:** 2026-11-14 09:32:14 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kl][1] | Both failures sit in the same red master lib suite blocking the release train; kl is the flaky sibling, l2 the deterministic one |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kl/README.md

<!-- sase:links:end -->

## Description

`native::gcal::cli::tests::sync_args_read_last_n_days_aliases_and_default_to_none` fails on master (observed locally at b04120b0 and in the master CI run for 92b52e4f, run 43285282980).

The combined-flags case asserts that `bob gcal sync -n 3 -D tomorrow` yields `days == ["today", "tomorrow"]`, but `SyncArgs::from_matches` now returns `["tomorrow"]` only:

\```
panicked at src/native/gcal/cli.rs:865:9:
assertion `left == right` failed
  left: ["tomorrow"]
 right: ["today", "tomorrow"]
\```

The breakage comes from the recent gcal multi-day sync chain (4ed4fdab "support batched multi-day sync", d71a3bf9 "sync the last N days", 4f7ab37f "include synced day in human output"). Either the product contract changed (an explicit `-D` list no longer implies today when combined with `-n`) and the test is stale, or `-n`+`-D` genuinely dropped the synced day, which would be user-visible (a `-n 3 -D tomorrow` sync skipping today). The fix needs to decide which contract is right and align code, test, and docs/gcal.md.

Discovered while investigating record capture bugs; unrelated to that surface but it keeps master CI red alongside the record-fixture failures, so the release train stays blocked until both are fixed.

---

\## CI failure

- **Node:** `native::gcal::cli::tests::sync_args_read_last_n_days_aliases_and_default_to_none`

Fails identically on two machines (local workspace and GitHub CI ubuntu runner) across different SHAs (92b52e4f CI run 43285282980 and local b04120b0) with the same deterministic assertion diff; argument parsing has no timing or environment dependence.

## Notes

[2026-11-14T14:32:14Z · dz] Fixed by agent dz (commit on top of master 9a6013a2). Contract decision: the assertion was stale and no day was ever dropped. clap's Append + default_value('today') replaces the default when -D is given, so 'bob gcal sync -n 3 -D tomorrow' parses to days == [tomorrow]. resolve_days still selects today because -n N (validated 1..=366) always unions the N days ending today. That matches docs/gcal.md ('-n N adds the N local days ending today ... combines with explicit -D values'). Changes: cli.rs test now asserts [tomorrow] with a comment, and new sync::resolve_days_tests::last_n_days_with_explicit_day_still_syncs_today pins the user-visible contract {today-2, today-1, today, tomorrow}. Verified locally (cargo test, just lint) and on Linux in exact-snapshot CI https://github.com/bobs-org/bob-cli/actions/runs/43598958555, where this node passed. No docs change needed.

## +1 Evidence

> **+1** by `bob-cli-l3.land` · 2026-11-12 19:09:35 EST
> **Observed since:** 2026-11-12 19:03:58 EST
>
> Landing triage of bob-cli-l3.1 PROPOSED FOLLOW-UP notes #1 and #2: independently inspected exact-SHA master CI 43322752069 at b7f74b584481453d4e1446d032072cff1405479c. The same sync_args_read_last_n_days_aliases_and_default_to_none fails at cli.rs:865: left ["tomorrow"], right ["today","tomorrow"]; 6836 lib tests pass, all migrated record nodes pass. Confirms the existing gcal multi-day defect, outside l3; no duplicate task. https://github.com/bobs-org/bob-cli/actions/runs/43322752069

> **+1** by `bob-cli-kr.4.1.land--1` · 2026-11-12 19:48:17 EST
> **Observed since:** 2026-11-12 19:24:46 EST
>
> Independent current-workspace reproduction on clean bob-cli HEAD b7f74b584481453d4e1446d032072cff1405479c: `just check` failed only at native::gcal::cli::tests::sync_args_read_last_n_days_aliases_and_default_to_none (cli.rs:865), and `CARGO_TARGET_DIR=/home/bryan/.cache/sase/tmp/cargo-targets/gh_bobs-org__bob-cli-ws10-261112_192314/build cargo test -p bob-obsidian --lib native::gcal::cli::tests::sync_args_read_last_n_days_aliases_and_default_to_none -- --exact` reproduced left ["tomorrow"] vs right ["today", "tomorrow"]. Primary checkout was clean; album work is confined to bob-plugins. This matches the existing deterministic CI failure.
>
> **References:** file:monitor-retained-log:9pyzxj6e95v9

> **+1** by `bob-cli-kx.2.1.land` · 2026-11-12 23:44:38 EST
> **Observed since:** 2026-11-12 23:07:11 EST
>
> Land-agent corroboration for bob-cli-kx.2.1 (proposed by phase bob-cli-kx.2.1.7 note #2): on master 1863b39b, native::gcal::cli::tests::sync_args_read_last_n_days_aliases_and_default_to_none fails both in full just check and alone (left ["tomorrow"], right ["today", "tomorrow"]). The Gmail archive epic does not touch gcal.

> **+1** by `bob-cli-l5.3.1.land` · 2026-11-13 02:21:07 EST
> **Observed since:** 2026-11-13 02:09:34 EST
>
> Landing triage for bob-cli-l5.3.1: phase .1 note #1, .2 note #2, .3 note #1, and .4 note #2 independently report the same sync_args_read_last_n_days_aliases_and_default_to_none failure on clean bases 8adc1bee, 1863b39b, and 307616ae: left [tomorrow], right [today,tomorrow]. Reviewed their full notes and the parser at current 6bcc97ae. This corroborates this existing node; no new lander test execution is claimed and no duplicate task is needed.

> **+1** by `ds--code` · 2026-11-13 09:46:46 EST
> **Observed since:** 2026-11-13 07:57:51 EST
>
> Reproduced on the approved current primary checkout: timeout 1800 just check failed only at -p bob-obsidian --lib. The isolated native::gcal::cli::tests::sync_args_read_last_n_days_aliases_and_default_to_none failure shows left ["tomorrow"] versus right ["today", "tomorrow"] at src/native/gcal/cli.rs:1032. The album changes are confined to bob-plugins; this is the existing deterministic gcal issue.

> **+1** by `bob-cli-kx.3.1.land` · 2026-11-13 14:38:48 EST
> **Observed since:** 2026-11-13 14:00:18 EST
>
> bob-cli-kx.3.1 land: just check on bob-cli 01ab0767 still fails native::gcal::cli::tests::sync_args_read_last_n_days_aliases_and_default_to_none (left [tomorrow], right [today, tomorrow]); it reproduces on a focused rerun.

> **+1** by `bob-cli-lc.land` · 2026-11-13 15:55:30 EST
> **Observed since:** 2026-11-13 15:26:42 EST
>
> Reproduced by the bob-cli-lc land agent in just check on master 9c53b8d8 (2026-11-13): native::gcal::cli::tests::sync_args_read_last_n_days_aliases_and_default_to_none panics at src/native/gcal/cli.rs:1032 (left [tomorrow], right [today, tomorrow]); also proposed by bob-cli-lc.8 note #3.

> **+1** by `1cd--code` · 2026-11-14 06:47:17 EST
> **Observed since:** 2026-11-14 05:28:59 EST
>
> Current `just check` on the approved subprojects-catalog branch failed the existing native::gcal::cli::tests::sync_args_read_last_n_days_aliases_and_default_to_none at cli.rs:1032 (left ["tomorrow"], right ["today", "tomorrow"]). An immediate isolated cargo test on the unchanged tree reproduced the same deterministic failure; the project-catalog changes do not touch gcal parsing.

## References

- file:monitor-retained-log:9pyzxj6e95v9

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-l2: gcal sync -n with -D drops the synced day: sync_args_read_last_n_days_aliases_and_default_to_none fails on master [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cd--code][1] | Triage the proposed library-test follow-ups from the approved subprojects catalog plan against existing trackers. | 3 |
| read-by | [agent:bob-cli-kr.4.1.land][2] | Recheck follow-up tracker state for kr.4.1 landing triage | 1 |
| read-by | [agent:bob-cli-kx.2.1.7][3] | Check whether the clean-base GCal sync args failure is already tracked before noting it as a follow-up | 1 |
| read-by | [agent:bob-cli-kx.3.1.land][4] | Confirm pre-existing docs budget, lychee, and gcal test failures are already tracked | 1 |
| read-by | [agent:bob-cli-kx.3.1.land--5][4] | Match the gcal sync_args failure in just check to the existing tracked baseline before phase closeout | 1 |
| read-by | [agent:bob-cli-l5.1][5] | Confirm the existing tracker for the clean-base gcal sync day regression | 1 |
| read-by | [agent:bob-cli-l5.3.1.2][6] | Confirm the existing master failure that the full workspace test run reproduced | 1 |
| read-by | [agent:bob-cli-ld.8--1][7] | Cite the existing gcal sync_args failure before recording it as a phase follow-up | 1 |
| read-by | [agent:dz][8] | Check whether release blocker gcal test that gates bob-cli-kx.5 is being worked | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cd.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kr.4.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.2.1.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-l5.1/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-l5.3.1.2/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ld.8.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.dz/README.md

<!-- sase:referenced-by:end -->

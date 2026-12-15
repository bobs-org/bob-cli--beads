# Bead: bob-cli-hf — Pin the captured timestamp in highlights ingest mode-equivalence test

[Bead Pages](../README.md) / bob-cli-hf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ha.land` · **Size:** small
**Created:** 2026-11-05 11:27:20 EST · **Closed:** 2026-11-17 11:06:30 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-h6][1] | Both concern captured timestamps, but hf is an ingest minute-rollover equality flake and h6 is deterministic overwrite timezone coverage |
| related | file:explicit:8631991b3f782cb93e3bff02 | attached via sase artifact create --bead |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-h6/README.md

<!-- sase:links:end -->

## Description

Proposing bead: bob-cli-ha.3 note #2 (2026-11-05). tests/cli/highlights/ingest.rs::create_keeps_intake_for_flag_config_env_and_dry_run saves legacy_output from --keep, then compares entire stdout from config-disabled and env-disabled invocations at lines 409 and 429. The captured timestamp is minute precision and those invocations can straddle a minute boundary. Reported failure compared 15:43 against 15:44; isolated rerun passed. Pin a supported deterministic clock consistently across these invocations, or compare stable output separately while explicitly checking captured timestamp semantics. Preserve mode-equivalence coverage and verify the focused test plus just check. This is distinct from bob-cli-h6 / h8.6 timezone assertions in overwrite_local.rs; no glued-timing code is involved. No same-tree reproduction was attempted by the lander; fail/pass provenance is the proposing phase note.

---

\## Flake report

- **Test:** `highlights::ingest::create_keeps_intake_for_flag_config_env_and_dry_run`
- **Repro:** `just check; cargo test --test cli highlights::ingest::create_keeps_intake_for_flag_config_env_and_dry_run -- --exact`

Phase bob-cli-ha.3 note #2 records one full-suite failure at ingest.rs:429 (15:43 vs 15:44) and one isolated pass on the unchanged tree. Frequency and serial recurrence are unknown. Source review confirms successive real-clock stdout equality comparisons.

## Notes

[2026-11-17T16:06:30Z · 1dh] Obsolete: d48e5466 (2026-11-07, after the last +1) pins BOB_NOW in create_command, used by all three invocations in the highlights ingest mode-equivalence test; test passes at f6924787. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-he.land` · 2026-11-05 16:56:11 EST
> **Observed since:** 2026-11-05 15:12:32 EST
>
> Independent CI reproduction by bob-cli-he.land: precommit snapshot run 42106421875 (bob-cli master 16c6356d plus he landing edits, which touch no highlights code) failed test (ubuntu-latest) only on highlights::ingest::create_keeps_intake_for_flag_config_env_and_dry_run at tests/cli/highlights/ingest.rs:429 — expected 'captured: 2026-11-05T20:50+0000', got '...20:51+0000' (minute boundary between the --keep and env-disabled runs); the same test passed in this workspace's local full cargo test run minutes earlier. Every other ubuntu test passed (3177 passed, 1 failed).

> **+1** by `bob-cli-hc.land` · 2026-11-05 17:23:05 EST
> **Observed since:** 2026-11-05 13:10:58 EST
>
> Independent repro while landing bob-cli-hc on 2026-11-05: full cargo test --workspace on bfd7b005 failed highlights::ingest::create_keeps_intake_for_flag_config_env_and_dry_run at tests/cli/highlights/ingest.rs:429 with captured 18:42 vs 18:41 (minute boundary); the focused rerun passed.

> **+1** by `bob-cli-hg.14--3` · 2026-11-06 11:16:52 EST
> **Observed since:** 2026-11-06 08:37:16 EST
>
> Independent local reproduction: ToolRun 1fff8d6a4352304ae5446a9f46e5f8ab failed tests/cli/highlights/ingest.rs::create_keeps_intake_for_flag_config_env_and_dry_run at line 429 with captured output expected at 16:05 and got 16:06 across successive subprocesses. Immediate focused rerun on unchanged test code (cargo test --test cli highlights::ingest::create_keeps_intake_for_flag_config_env_and_dry_run -- --exact) passed 1/1 in 8.71s; a full-suite rerun also passed. Two full checks failed across three attempts; the focused serial rerun passed, with no serial recurrence observed. The test source snapshot is attached.
>
> **References:** file:explicit:8631991b3f782cb93e3bff02

## References

- [bead:bob-cli-ha.3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ha/bob-cli-ha.3.md)
- file:explicit:8631991b3f782cb93e3bff02

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-hf: Pin the captured timestamp in highlights ingest mode-equivalence test [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-hc.land][1] | Check whether the highlights ingest minute-boundary failure I saw is this flake | 1 |
| read-by | [agent:bob-cli-he.land][2] | Need the candidate report for the highlights ingest minute-boundary flake | 1 |
| read-by | [agent:bob-cli-hg.14--3][3] | Check whether this existing flake bead covers the timestamp-boundary failure reproduced during required verification. | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hc.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-he.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hg.14.md

<!-- sase:referenced-by:end -->

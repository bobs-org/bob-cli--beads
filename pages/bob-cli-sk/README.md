# Bead: bob-cli-sk — Pin BOB\_NOW in reconcile alias parity test

[Bead Pages](../README.md) / bob-cli-sk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-s8.8--7` · **Size:** small
**Created:** 2026-12-01 02:03:10 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:29cfab766b589c8781157e36 | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/cli/main.rs::aliases::reconcile_aliases_match_canonical_dry_run_json_and_live_write`
- **Repro:** `cargo test --test cli aliases::reconcile_aliases_match_canonical_dry_run_json_and_live_write -- --exact`

The full `just check` run 0fb069c942caf8f1274dd7f3d476aafc failed 1 of 4420 tests (4419 passed). The failure occurred when one live reconcile crossed a real wall-clock minute boundary, logged `planning clock crossed a minute or day boundary`, retried successfully, and produced output different from its alias peer. The exact test rerun immediately passed 1/1 on the unchanged tree; it did not reproduce serially.

---

\## Flake report

- **Test:** `tests/cli/main.rs::aliases::reconcile_aliases_match_canonical_dry_run_json_and_live_write`
- **Repro:** `cargo test --test cli aliases::reconcile_aliases_match_canonical_dry_run_json_and_live_write -- --exact`

Full just check failed 1/4420 tests; the exact serial rerun passed 1/1 unchanged. The full suite race logged a successful retry after crossing an actual minute boundary. Not reproduced serially.

## +1 Evidence

> **+1** by `bob-cli-s9.13.1.land--6` · 2026-12-01 05:30:26 EST
> **Observed since:** 2026-12-01 05:13:13 EST
>
> Independent reproduction during requested just check on 2026-12-01: the full check failed aliases::reconcile_aliases_match_canonical_dry_run_json_and_live_write when a live write crossed the real minute boundary, printed the vault_changed retry diagnostic, and then succeeded. Unchanged-tree exact serial rerun passed 1/1. Sanitized evidence: file:explicit:29cfab766b589c8781157e36.
>
> **References:** file:explicit:29cfab766b589c8781157e36

## References

- file:explicit:29cfab766b589c8781157e36

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sk: Pin BOB_NOW in reconcile alias parity test [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.8--7][1] | Confirm the flaky-test follow-up was recorded with its evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s8.8.md

<!-- sase:referenced-by:end -->

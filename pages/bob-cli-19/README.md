# Bead: bob-cli-19 — Weekly Cargo target sweep guardrail is a silent no-op because cargo-sweep is not installed

[Bead Pages](../README.md) / bob-cli-19

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15.land/README.md) · **Size:** small
**Created:** 2026-08-26 10:20:18 EDT · **Closed:** 2026-09-18 12:13:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1b][1] | Counterpart guardrail: bob-cli-19 adds the recurring age-based sweep for the shared /mnt/poseidon/cargo-target that these orphaned per-workspace copies were redirected to. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1b/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** ``disk_guardrail_cargo_target_sweep()` in `/home/bryan/Sync/bin/cron.jobs/cron.weekly/weekly_jobs`
`

\## Repro

\```bash
command -v cargo-sweep   # -> not found
\```

The weekly guardrail added by epic bob-cli-15.7 guards on that exact check:

\```bash
if ! command -v cargo-sweep >/dev/null 2>&1; then
    printf "cargo-sweep not found; skipping Cargo target sweep\n"
    return 0
fi
\```

so every weekly run prints the skip message and returns 0. The sibling guardrails in the
same file (`disk_guardrail_docker_prune`, `disk_guardrail_apt_clean`,
`disk_guardrail_uv_cache_prune`) all have their tools installed and do real work.

Either install `cargo-sweep` (`cargo install cargo-sweep`) or replace the call with a
supported target-prune command.


\## Impact

`/mnt/poseidon/cargo-target` — the shared `CARGO_TARGET_DIR` that epic bob-cli-15.4
redirected every Rust build to — has no age-based pruning at all, so it grows without
bound. It is only 754M today, which is why this is not urgent, but the 229G volume was
chosen precisely because the previous unbounded `target/` sprawl reached 125G on `/`.

Proposed by bob-cli-15.7 as a `PROPOSED FOLLOW-UP:` note; filed by the bob-cli-15 land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19: Weekly Cargo target sweep guardrail is a silent no-op because cargo-sweep is not installed [closed]"]
```

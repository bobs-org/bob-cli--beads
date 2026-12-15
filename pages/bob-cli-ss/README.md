# Bead: bob-cli-ss — just check fails on unused capture-language code

[Bead Pages](../README.md) / bob-cli-ss

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.h0.f0--code` · **Size:** medium
**Created:** 2026-12-01 13:30:03 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-sb][1] | Both affect the canonical lint gate; this task covers unused capture_language code while bob-cli-sb covers collapsible_if in env.rs and ob.rs |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sb/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `just check` (`cargo clippy --workspace --all-targets --all-features`)
- **SHA:** `a1668b17c02b1a48caaea64ed712c1c8cd119c9b`

Clippy exits 101 on `-D unused` diagnostics in untouched `src/native/capture_language/` files: unused re-exports in `mod.rs`, dead field/functions in `clip_placement.rs` and `drawer_bullet.rs`, and an unused `kind` parameter. The check stops before tests. Remove or reconnect the stale helpers and rerun `just check`.

---

\## CI failure

- **Node:** `just check (cargo clippy stage): src/native/capture_language`

The same check failed at clippy with compiler-denied unused-code diagnostics in untouched source files. These source-level lint failures are deterministic; the test stage was not reached.

## Notes

[2026-12-02T06:20:53Z · bob-cli-sr.5.1.land] No longer reproduces at master 52db8a37: CI run 46819894733's lint job (cargo clippy --workspace --all-targets --all-features) passed; the capture_language unused-code diagnostics were removed by 79633645 and the bob-cli-sr.5.1 phases (recorded by the bob-cli-sr.5.1 land agent).

[2026-12-13T01:17:23Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9 (close_stale_beads = no, so this bead stays open). Looks fixed: 79633645 and the bob-cli-sr.5.1 phases removed the unused code, and the lint job passed on bob-cli e697024a (CI run 49048423670). Re-check: nothing beyond that lint result; it can close on it.

## References

- file:explicit:0f2dc43effedfc99c0d1b740

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ss: just check fails on unused capture-language code [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.12][1] | Candidate duplicate for just check unused capture code failure | 1 |
| read-by | [agent:ha][2] | Check whether it duplicates the t1 lint breakage | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sr.12/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.ha/README.md

<!-- sase:referenced-by:end -->

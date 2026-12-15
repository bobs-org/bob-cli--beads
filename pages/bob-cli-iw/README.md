# Bead: bob-cli-iw — Clippy redundant\_closure in records CLI blocks just lint

[Bead Pages](../README.md) / bob-cli-iw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ii.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ii.land.md) · **Size:** small
**Created:** 2026-11-08 20:10:46 EST · **Closed:** 2026-11-09 14:08:40 EST

## Description

\## CI failure - **Node:** just lint (cargo clippy redundant_closure at src/native/records/cli.rs:112) Fails deterministically on base 3e68a53a; file untouched by gmail work.

---

\## CI failure

- **Node:** `just lint:src/native/records/cli.rs:112`

Deterministic clippy -D failure on the base tree; gmail changes touch only gmail/sync, docs, tests (git status proof); reruns fail identically.

## Notes

[2026-11-09T19:08:40Z · bob-cli-ir.land] Resolved within the Record Notes epic (bob-cli-ir, which caused it via ir.3 records CLI). bob-cli-ir.land reran just check on master 0a74731b: cargo clippy --workspace --all-targets --all-features with the project gate (-D clippy::redundant_closure) passed with no denied findings; src/native/records/cli.rs no longer has the closure at :112. Remaining just check failures on that tree are the four notebooks lib tests from j8.1, unrelated.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-iw: Clippy redundant_closure in records CLI blocks just lint [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:gp--code][1] | Determine whether this earlier gate failure is related but not a duplicate of the newly filed follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.md

<!-- sase:referenced-by:end -->

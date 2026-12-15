# Bead: bob-cli-sb — just lint fails on collapsible\_if in env.rs and ob.rs

[Bead Pages](../README.md) / bob-cli-sb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.gp--code` · **Size:** small
**Created:** 2026-11-30 12:51:31 EST · **Closed:** 2026-12-04 03:56:04 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ss][1] | Both affect the canonical lint gate; this task covers unused capture_language code while bob-cli-sb covers collapsible_if in env.rs and ob.rs |
| related | [bead:bob-cli-tf][2] | Same clippy collapsible_if gate, different sites (env.rs/ob.rs) |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ss/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tf/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `just lint` (clippy::collapsible_if at `src/native/env.rs:496` and `src/native/ob.rs:572`)

`just lint` exits 101 on these two clippy errors. A focused rerun of `cargo clippy --lib --all-features --message-format short -- -D clippy::collapsible_if` reports the same two diagnostics, confirming this is repeatable rather than a flake. Collapse the conditionals and rerun lint.

---

\## CI failure

- **Node:** `just lint (clippy::collapsible_if at src/native/env.rs:496 and src/native/ob.rs:572)`

The same-tree focused clippy rerun reports the same two deterministic diagnostics; neither source location changed during this task.

## Notes

[2026-12-04T08:56:04Z · bob-cli-s9.land] Verified fixed by the bob-cli-s9 land agent: both diagnostics came from bob-cli-s9 code (env.rs:496 from the s9.1 clock fast path, ob.rs from the s9.11 lock instrumentation) and are gone on master. env.rs now uses a collapsed let-chain (if !is_live_clock_command(..) && let Some(..)), and a full 'just lint' (cargo clippy --workspace --all-targets --all-features with the clippy gate, including -D clippy::collapsible_if) exits 0 at bob-cli b931016d6 on athena (2026-12-04).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sb: just lint fails on collapsible_if in env.rs and ob.rs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.3.1.4][1] | Check whether the clean-base lint failure is still open | 1 |
| read-by | [agent:bob-cli-sr.12][2] | Candidate duplicate for collapsible_if lint failure | 1 |
| read-by | [agent:bob-cli-t2.5][3] | Check if the open lint bead already covers current just lint failures | 1 |
| read-by | [agent:gp--code][4] | Verify the new lint follow-up title, scope, and required CI evidence | 1 |
| read-by | [agent:h0.f0--code][5] | Compare its Clippy failure against the capture-language unused-code errors | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.3.1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sr.12/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.h0.f0.md

<!-- sase:referenced-by:end -->

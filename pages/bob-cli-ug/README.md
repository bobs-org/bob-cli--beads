# Bead: bob-cli-ug — Investigate stale Rust release binaries across benchmark worktrees

[Bead Pages](../README.md) / bob-cli-ug

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-uf.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uf.land.md) · **Size:** large
**Created:** 2026-12-04 14:46:42 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ww][1] | Both undermine bench_capture A/B fidelity for fresh binaries: ug is stale shared build output, this is cold per-build snapshot caches |
| related | [bead:bob-cli-yf][2] | Stale shared release binaries also skew bench_capture A/B numbers |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ww/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yf/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-uf.1 note #1 during the item-start alias benchmark. The phase reported a pristine-base release build completing in 0.16 seconds and producing bytes identical to the changed tree, implicating sase-rustc-wrapper/sccache or shared Cargo target freshness. Baseline was bob-cli 2448cc67 (parent of b6c3fdbb); changed tree was b6c3fdbb. That pair is behaviorally distinguishable: capture-rewrite -c 1 -f json -- . returns # on base and @ after the change. The phase bypassed the wrapper for its final benchmark. Landing review confirmed the source/commit distinction, but did not independently reproduce the cache failure or establish its exact root cause. Investigate with distinct worktree and target identities, record compiler invocation/cache diagnostics and binary hashes, then fix the responsible build/cache layer and add a regression preventing a baseline from silently measuring the changed implementation. Size large because attribution between wrapper caching and Cargo shared-output freshness remains unresolved. Same-type and all-type searches plus the one-week task sweep found no duplicate; no active epic has a credible causal link.

---

\## Bug

- **Location:** `sase-rustc-wrapper/sccache and Cargo release output isolation during bob-cli benchmark A/B`

Reported by bob-cli-uf.1 note #1: build changed bob-cli b6c3fdbb, then build pristine parent 2448cc67 in a baseline worktree under the normal wrapper configuration; baseline completed in 0.16s and was byte-identical to changed output. Check SHA256 and capture-rewrite dot result; repeat with RUSTC_WRAPPER unset and isolated CARGO_TARGET_DIR to distinguish cache versus Cargo freshness.

A/B capture performance results can compare the same changed binary twice and falsely certify no regression.

## References

- [bead:bob-cli-uf.1](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uf/bob-cli-uf.1.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ug: Investigate stale Rust release binaries across benchmark worktrees [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wm.land][1] | Candidate duplicate for wm.1 bench cold-cache follow-up | 1 |
| read-by | [agent:research.6i.cdx][2] | Compare candidate impact, known evidence, and scope for ranked bug research | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wm.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md

<!-- sase:referenced-by:end -->

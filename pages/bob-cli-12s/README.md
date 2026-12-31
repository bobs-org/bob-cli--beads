# Bead: bob-cli-12s — bob-mac-capture docs-check.sh builds bob-cli master into the caller's CARGO\_TARGET\_DIR, so the caller's tests run a stale bob

[Bead Pages](../README.md) / bob-cli-12s

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.land--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.land.md) · **Size:** small
**Created:** 2026-12-22 07:54:44 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-wx][1] | Same defect in bob-plugins docs-check.sh; its CARGO_BUILD_BUILD_DIR fix is the one to port |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wx/README.md

<!-- sase:links:end -->

## Description

bob-mac-capture `Scripts/docs-check.sh` runs bob-cli's `just docs-check` from its cache clone of bob-cli `master` (`~/.cache/bob-mac-capture-docs/bob-cli`). `tools/docs/bob_docs/sandbox.py` then runs `cargo build --bin bob` there. The clone inherits the caller's `CARGO_TARGET_DIR`, and Cargo's freshness data is relative to the workspace, so the `master` build lands in the caller's target directory and looks fresh to the caller's own checkout.

This is the defect that bob-cli-wx fixed in bob-plugins' `scripts/docs-check.sh`, by giving the cache clone its own `CARGO_BUILD_BUILD_DIR`. The Mac script never got that change.

Fix: port the bob-plugins isolation to the Mac script, only for the cache clone, and cover it in `Scripts/test_docs_scripts.py`.

---

\## Bug

- **Location:** `bob-mac-capture Scripts/docs-check.sh (cache clone run of bob-cli just docs-check)`

In a bob-cli workspace with uncommitted src/ changes and their tests already built, run just docs-check in the linked bob-mac-capture checkout, then just check in bob-cli. On 2026-12-22 at 07:36 the docs check wrote master's bob to $CARGO_TARGET_DIR/debug/bob; the later check did not rebuild it, and 4 of 5,389 tests in tests/cli failed with master's behaviour. Touching src/lib.rs and src/main.rs forces the rebuild.

Any agent that changes both repositories: false failures, or tests that pass against master instead of the change.

## +1 Evidence

> **+1** by `bob-cli-1b0--2` · 2026-12-31 03:28:24 EST
> **Observed since:** 2026-12-31 03:09:18 EST
>
> Hit again on 2026-12-31 while finishing bob-cli-1b0. just docs-check in bob-mac-capture, run in the agent's shell, built bob from the cache clone of master into the shared CARGO_TARGET_DIR at 01:10. The bob-cli sources were last written at 01:07, so Cargo treated that library as fresh and sase tool run check linked its test bob from it (dep-info of libbob_cli lacked the new source file). Eight new CLI tests failed with missing JSON fields (ToolRun c92827f658f0372576e5f8f2c6b825e5), costing one full check cycle. All eight pass on a clean target directory. Workaround: BOB_CLI_DIR=<bob-cli checkout> just docs-check.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12s: bob-mac-capture docs-check.sh builds bob-cli master into the caller's CARGO_TARGET_DIR, so the caller's tests run a stale bob [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.land--code][1] | Confirm link and status | 1 |
| read-by | [agent:bob-cli-13d.1.land][2] | Candidate related to docs:check cold build timeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13d.1.land/README.md

<!-- sase:referenced-by:end -->

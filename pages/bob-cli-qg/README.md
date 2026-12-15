# Bead: bob-cli-qg — bob --version reports its build commit so host-currency gates can check ancestry

[Bead Pages](../README.md) / bob-cli-qg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ph.land` · **Size:** medium
**Created:** 2026-11-26 07:31:05 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ph.3][1] | Proposing phase; built bob-host-currency probes because --version cannot show master builds |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ph/bob-cli-ph.3.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Make `bob --version` identify the exact build, not only the Cargo version. Every Bob host (athena, apollo, mac) installs bob with `cargo install --path` from a master checkout, so `bob --version` prints `bob 0.6.0` whatever commit it was built from. Embed the git commit (and a dirty flag) at build time (for example a `build.rs` that reads `git rev-parse HEAD` and `git status --porcelain`, falling back cleanly for crates.io/tarball builds without `.git`), print it in `--version` (and any JSON version output), and teach `scripts/dev/bob-host-currency` to check `git merge-base --is-ancestor <commit> <host-build>` directly. That would retire the per-feature behavior probes (`--probe bold-drawer-read`) that bob-cli-ph.3 had to invent because release rows cannot see master installs (option B in research drawer_reader_gate_without_release, file:explicit:561d0b66f8faf13282515d16). Changing `--version` output is a CLI contract change (mark it `!` if any consumer parses it; check bob-mac-capture's version handshake and install-all digests first).


Proposed by bob-cli-ph.3 note #12 (PROPOSED FOLLOW-UP) and triaged by the bob-cli-ph land agent. The true-case drawer epic only needed a host-currency gate, which the bold-drawer-read probe already satisfied on all three hosts; build provenance in --version is a general tooling capability that changes the version output contract and needs its own design.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qg: bob --version reports its build commit so host-currency gates can check ancestry [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ph.land][1] | Confirm ready status and single related link | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ph.land/README.md

<!-- sase:referenced-by:end -->

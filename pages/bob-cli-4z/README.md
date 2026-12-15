# Bead: bob-cli-4z — Bare bob ref shows the reading queue instead of help

[Bead Pages](../README.md) / bob-cli-4z

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-4w.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-4w.land.md) · **Size:** small
**Created:** 2026-10-07 00:29:47 EDT

## Description

\## Feature proposal

Make bare `bob ref` (no subcommand) show the reading queue, as `bob ref list` does, instead of printing help. Proposed by phase bob-cli-4w.11 (note #5) of epic bob-cli-4w, recorded by bob-cli-4w.land.

Epic bob-cli-4w's design decision 1 kept "Bare `bob ref` keeps printing help" (`src/native/highlights_ref/cli.rs` `build_cli()` / `highlights_ref::run` dispatch). Defaulting to `list` would match the "what am I reading?" use and other default-run groups like `bob vault-sync` (default: run). It needs a decision on the parent `-n/--no-hooks` option and on whether `bob highlights` / `bob highlights-ref` (permanent argv-prefix aliases in `src/runner.rs` `ALIASES`) should also change, since external callers (cron, hooks) invoke those aliases.


It reverses an explicit epic bob-cli-4w design decision (bare `bob ref` prints help), so it needs Bryan's call rather than a land-time change.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4z: Bare bob ref shows the reading queue instead of help [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.0e.cdx][2] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][3] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.mus][4] | research audit for impact ranking | 1 |
| read-by | [agent:research.3b.cld][5] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->

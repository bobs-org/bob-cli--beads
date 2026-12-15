# Bead: bob-cli-4c — Render Bob hand-parsed leaf help in the shared clap style

[Bead Pages](../README.md) / bob-cli-4c

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-46.land` · **Size:** medium
**Created:** 2026-10-04 09:48:08 EDT

## Description

Proposed by bob-cli-46.3 note #4; explicitly deferred in plan:202610/bob_command_tree.md. nightly, pomodoro status/tmux/notify, and task archive retain hand-written usage/Optional Arguments help with dash underlines, while root and runner groups use clap sections and styles. Reuse the existing completion descriptors or shared presentation to align native help with clap-rendered help and cli_styles. Preserve parsing, defaults, exit codes, canonical diagnostics, legacy alias parity, and embedded fallback script behavior. Update existing help assertions/snapshots and inspect color/NO_COLOR output. The root cause is duplicate hand-written help renderers in nightly.rs, pomodoro.rs, notify.rs, and collect_done/mod.rs, so this is bounded medium presentation work.

---

\## Feature proposal

Restyle native hand-parsed help for nightly, pomodoro status/tmux/notify, and task archive to match the shared clap-rendered help.

The command-tree epic made routing and names canonical; its plan explicitly deferred full hand-parsed-help restyling as an R8 feature.

## References

- [bead:bob-cli-46.3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-46/bob-cli-46.3.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4c: Render Bob hand-parsed leaf help in the shared clap style [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->

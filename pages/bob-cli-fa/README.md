# Bead: bob-cli-fa — Bob Mac Capture: dangling - \* Work Log pending copy and protocol.md mention

[Bead Pages](../README.md) / bob-cli-fa

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bw--code` · **Size:** small
**Created:** 2026-11-01 12:15:40 EST

## Description

\## Feature proposal

Repo: bob-mac-capture (linked). After bob-cli ships `- * <text>` Work Log star bullets, a dangling `x` plus `- *` reaches CapturePanelModel's pending row with separator `*`, so it currently reads `Type a task number after *`. Change that pending copy to `Type the Work Log entry for the remaining tasks`. Also mention `- *` in the Mac `docs/protocol.md` close-log paragraph. Nothing else in the app needs to change: the `*` chip reuses `pomodoro_close_log_index`, extra JSON keys decode harmlessly, and the close card previews star entries through the dry run's per-row `typed_work_log`.

plan:202611/close_log_star_bullet.md implements the bob-cli lexer, resolver, JSON/human output, tests, and docs. It explicitly files this Mac copy-plus-docs change as a follow-up and forbids editing mounted `docs/reference/mac-capture/*`.

---

\## Feature proposal

Repo: bob-mac-capture (linked). After bob-cli ships `- * <text>` Work Log star bullets, a dangling `x` plus `- *` reaches CapturePanelModel's pending row with separator `*`, so it currently reads `Type a task number after *`. Change that pending copy to `Type the Work Log entry for the remaining tasks`. Also mention `- *` in the Mac `docs/protocol.md` close-log paragraph. Nothing else in the app needs to change: the `*` chip reuses `pomodoro_close_log_index`, extra JSON keys decode harmlessly, and the close card previews star entries through the dry run's per-row `typed_work_log`.


plan:202611/close_log_star_bullet.md implements the bob-cli lexer, resolver, JSON/human output, tests, and docs. It explicitly files this Mac copy-plus-docs change as a follow-up and forbids editing mounted `docs/reference/mac-capture/*`.

## References

- [plan:202611/close\_log\_star\_bullet.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/close_log_star_bullet.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fa: Bob Mac Capture: dangling - * Work Log pending copy and protocol.md mention [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:gp.f0--code][1] | Need candidate report for mac pending star | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.f0.md

<!-- sase:referenced-by:end -->

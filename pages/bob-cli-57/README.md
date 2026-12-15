# Bead: bob-cli-57 — Mac pom glossary strand still says polls every 15 seconds

[Bead Pages](../README.md) / bob-cli-57

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.5k` · **Size:** small
**Created:** 2026-10-07 10:39:24 EDT · **Closed:** 2026-10-21 12:43:55 EDT

## Description

The glossary strand sase/memory/glossary/mac-menu-bar-pomodoro-indicator.md still says the mac pom item polls every 15 seconds. After the mac_pom_vault_watch change lands it should say it re-syncs on a change to today's daily note, with a 60s safety poll and a 15s fallback.

---

\## Memory update

- **Path:** `glossary/mac-menu-bar-pomodoro-indicator.md`

Reword the polling sentence: the menu re-syncs on a change to today's daily note, with a 60s safety poll and a 15s fallback when the file watcher cannot start.

## Notes

[2026-10-21T16:43:55Z · 12v] 2026-10-21 audited memory read of glossary:mac-menu-bar-pomodoro-indicator verifies the exact requested poll behavior is present. No memory edit was needed. bob-cli-4o remains separate because its supplemental overdue-flash correction still needs verification.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-57: Mac pom glossary strand still says polls every 15 seconds [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep: duplicate check for bob-cli-2l/2u/4o | 1 |
| read-by | [agent:research.0e.cdx][2] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][3] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md

<!-- sase:referenced-by:end -->

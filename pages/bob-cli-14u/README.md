# Bead: bob-cli-14u — Raise the contrast of the \[\[ link list's title, count, folder and match text

[Bead Pages](../README.md) / bob-cli-14u

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13r.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 12:42:11 EST

## Description

Proposed by bob-cli-13r.1.9 (note 2), triaged by the bob-cli-13r.1 land agent. Measured in the Answer Card e2e: title, count and folder are 2.30:1 in light and 2.97:1 in dark, and match is 3.83 to 4.26:1 in light. The rules use --text-faint and --text-accent. The Answer Card e2e leaves this list out of its contrast check; drop that exception with the fix.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/styles.css .bob-link-band-title, -count, -folder, -match`

Type [[ in a prose field such as the Answer Card's answer and measure the list's text contrast in both themes.

The link list under every prose field is hard to read.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14u: Raise the contrast of the [[ link list's title, count, folder and match text [open]"]
```

# Bead: bob-cli-iy — bob periods brief closed-period No-linked-minutes list is unfiltered first-7 by path with no tail

[Bead Pages](../README.md) / bob-cli-iy

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.d2--code` · **Size:** large
**Created:** 2026-11-09 05:45:05 EST · **Closed:** 2026-11-17 11:07:31 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gu][1] | Both edit still_open_section in brief.rs; gu fixed as-of-date, this covers lane filter and cap tail |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gu/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/periods/brief.rs`, past branch of `still_open_section` (and `docs/periods.md` §Agent briefs item 7 documents the behaviour)

For a closed period, `bob periods brief <week> -f md` builds Still open → "No linked minutes" by sorting every open task with a block id and no linked minutes by source path, then cutting to the first 7 rows with no `+N more` tail, with no Next/WIP lane filter.

Repro: `bob periods brief 2026-W45 -f md` (week closed, review empty). The "No linked minutes" list is the first 7 `bob.md` tasks alphabetically (`ch-jumper-keymaps`, `ctrl-l-keymap`, `mac-cmd`, `bob-sync`, `better-roadmaps`, `magic-char-glossary-term`, `work-log-keymap`), not stalled Next or WIP tasks, with no count behind the cap.

Impact: the weekly v1 callout asks for stalled Next or WIP tasks, so drafts cannot use this list and must omit it (as the 2026-W45 draft does). Fixing it (keep a usable lane snapshot vs. change the list or callout wording) is a design choice.

---

\## Bug

- **Location:** `src/native/periods/brief.rs, past branch of still_open_section`

bob periods brief 2026-W45 -f md: Still open No linked minutes shows first 7 bob.md tasks by source path, no +N more, no lane filter

Weekly Review drafts cannot use the list for stalled Next/WIP tasks and must omit it

## Notes

[2026-11-17T16:07:31Z · 1dh] Obsolete: 4c09fac4 (commit body cites bob-cli-iy) reports zero_minute: null for closed periods and lane-filters the open-period list with a +N more tail (src/native/periods/brief.rs:1397-1404, docs/periods.md:553-560). Verified during 2026-11-17 bead triage.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-iy: bob periods brief closed-period No-linked-minutes list is unfiltered first-7 by path with no tail [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ac][1] | Report C4 says to land this bead as part of brief v2 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ac.md

<!-- sase:referenced-by:end -->

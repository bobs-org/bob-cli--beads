# Bead: bob-cli-il — Restore editing headroom in the bob-ledger-tools reference page

[Bead Pages](../README.md) / bob-cli-il

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +12 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ij.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ij.land/README.md) · **Size:** small
**Created:** 2026-11-07 18:56:38 EST · **Closed:** 2026-11-27 12:21:20 EST

## Previously Closed

> ↺ Closed 2026-11-14T11:26:08Z · done
>
> The approved page budget is restored.
>
> Reopened 2026-11-15T22:01:52Z by a +1 from @bob-cli-ls.2.1.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bh][1] | Prior reference-page budget cleanup provides precedent; distinct source page |
| related | [bead:bob-cli-h9][2] | Same documentation budget pressure on a different mounted reference page; distinct source and remediation |
| related | [bead:bob-cli-ma][3] | Same docs-cap headroom remediation pattern on a different mounted reference page (bob-ledger-tools) |
| related | [bead:bob-cli-ob][4] | Precedent headroom task for another bob-plugins reference page; same docs_headroom routing |

_Plus 28 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bh/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-h9/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ma/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ob/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-ij.2 note #1. In bob-plugins docs/bob-ledger-tools.md, bob_docs.markdown.count_words reports 6000 words at 59df267^ and 5999 at 59df267; the mounted reference cap is 6000 (bob-cli tools/docs/bob_docs/lint.py). This is a capacity improvement, not a currently failing gate. Condense duplicated prose or extract one coherent section under the docs routing rules to leave meaningful editing headroom (target at least 300 words) without losing behavior, defaults, keybindings, or contract links and without raising the cap. Preserve inbound anchors or update their callers if a section moves. Use sase_repo for bob-plugins, read docs memory before editing, regenerate inventory if required, run npm run docs:check with explicit local mounts, and sync plugins per AGENTS.md. Size small: the cause and remedy are confined to an existing reference page and its links. Same-type/all-type searches and last-week sweeps found no duplicate; h9 and bh concern different Mac pages. Active epic scopes do not own this pre-existing documentation capacity problem.

---

\## Feature proposal

Give the bob-ledger-tools reference page meaningful room for future documented features through a bounded prose cleanup or coherent section split.

The page already consumed all 6000 words before bob-cli-ij; this epic reduced it by one word and its documentation passes. Broader reference maintenance is independent of nearest-note colors.

## Notes

[2026-11-08T13:26:24Z · bryanbugyi34@gmail.com] The 202611/gmail_sync_threads_list.md plan in the plans repo may describe a related fix, which has already likely been applied. The epic lander agent should ensure this was the right fix if it really was related.

[2026-11-08T13:45:32Z · bryanbugyi34@gmail.com] Disregard the previous note, which was meant for a different bead.

[2026-11-11T00:14:19Z · bob-cli-jt.land] Resolution evidence for proposed follow-up bob-cli-jt.1 note #5: current linked bob-ledger-tools.md measures 5997 words using bob_docs.markdown.count_words, and just docs-check on bob-cli 4c1f7dde no longer reports that page. The historical over-cap failure is resolved; this task remains valid for its requested 300-word editing headroom. No new task or stale-failure +1.

[2026-11-11T22:37:22Z · bob-cli-k3.5.1.land] Landing triage for bob-cli-k3.5.1.1 #1, bob-cli-k3.5.1.2 #3, and bob-cli-k3.5.1.3 #1: just docs-check on bc3983d3 reports only the five mounted pages tracked by h9/jz, and no longer flags bob-ledger-tools. Declined a new task or stale-failure +1; this existing editing-headroom task remains valid.

[2026-11-12T13:09:34Z · bob-cli-kd.6.1.land] Supplementary evidence from the bob-cli-kd.6.1 land agent (2026-11-12): bob-plugins d2e4137 (bank-ui-proof docs) landed on top of the album commit bd6fc41 and put docs/bob-ledger-tools.md at 6012 words (lint error, cap 6000); bd6fc41 alone passed lint. The lander trimmed the bank section prose back under the cap without dropping any contract. The page is at the edge again, so this headroom task is still needed; any new ledger-tools docs will keep hitting the cap until it lands.

[2026-11-14T11:26:08Z · 1cd--code] Closed after the source reference measured 5,546 words against the 5,700-word cap; plugin docs check passes.

[2026-11-16T01:20:52Z · 1cv--1] Further kr control: stashed all plugin edits, confirmed clean 1caabb8, and npm run docs:check reproduced the identical 6146/6000-word failure (file:explicit:a72b2f0a2eb5e358d609bd56). Restored all closeout edits afterward.

[2026-11-27T17:21:20Z · bob-cli-r7.4--1] Verified the requested documentation gates. Counts: navigation 5638/6000; ledger 5688/6000; plugin-apis 7524/8000 (the 4dd95d52 upstream docs edit adds 14 words and remains under cap).\n\nGate 1 passed: BOB_CLI_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16 npm --prefix /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/sase/repos/linked/bob-plugins run docs:check\n\nGate 2 passed: BOB_DOCS_BOB_PLUGINS_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/sase/repos/linked/bob-plugins just docs-check

## +1 Evidence

> **+1** by `bob-cli-ii.land` · 2026-11-08 19:32:32 EST
> **Observed since:** 2026-11-08 19:05:59 EST
>
> Independent report from bob-cli-ii.6 note #1 (PROPOSED FOLLOW-UP), triaged by the bob-cli-ii land agent: the awaiting-mark first draft of bob-plugins docs/bob-ledger-tools.md hit 6019 words and failed npm run docs:check, so the phase had to trim to fit. Remeasured on bob-plugins master d962fb1 (after the bob-cli-ii.7 signals prose): bob_docs.markdown.count_words = 5998 of the 6000 reference cap, so every Ledger Tools feature doc edit still has to trim first.

> **+1** by `bob-cli-js.land` · 2026-11-10 15:13:40 EST
> **Observed since:** 2026-11-10 14:53:59 EST
>
> Triaged by the bob-cli-js land agent from bob-cli-js.4 note #2 and bob-cli-js.5 note #3. The page is no longer just short on headroom: it now fails just docs-check. Measured with bob_docs.markdown.count_words on bob-plugins docs/bob-ledger-tools.md: 6047 words before epic bob-cli-js (1fcbc82^, already over the 6000 cap), 6114 after 12e6e72 (bob-cli-js.4), 6196 after 0fd19de (bob-cli-js.5). bob-cli just docs-check on 947f24ff reports reference/plugins/bob-ledger-tools.md over budget at 6196 words. The bob-cli-js landing tale will condense the period-strip paragraph to bring the page back to 6000 or below; the 300-word headroom this task asks for remains open.

> **+1** by `bob-cli-k7.land` · 2026-11-11 12:22:08 EST
> **Observed since:** 2026-11-11 11:52:41 EST
>
> Independent report from bob-cli-k7.5 note #1 (PROPOSED FOLLOW-UP), triaged by the bob-cli-k7 land agent: the keep-moving marks docs pushed bob-plugins docs/bob-ledger-tools.md from 5997 to 6101 words and failed npm run docs:check / bob-cli just docs-check. The k7 landing condensed the frees/keep-moving bullets and merged their session-toggle paragraphs to bring it to 5995 words, which leaves only 5 words of headroom. The page still needs this bead's 300-word headroom.

> **+1** by `bob-cli-kc.land` · 2026-11-11 17:14:50 EST
> **Observed since:** 2026-11-11 17:00:29 EST
>
> Landing triage of bob-cli-kc.2 note #1 and bob-cli-kc.4 note #1: their historical ledger-tools 6101-word overage was fixed by Keep-moving landing 4e1f377, which measures 5995 with canonical count_words. Fresh count at plugin 934bbbb is 6020: 3423ba6 prj/hide docs grew it by 25; subsequent c35662b bank command inventory made no net word-count change. Copy card never edits this page. The recurrence reinforces this existing headroom remediation; do not treat the original 6101 report as still-unfixed or file a duplicate.

> **+1** by `bob-cli-ld.6` · 2026-11-13 13:32:15 EST
> **Observed since:** 2026-11-13 13:03:26 EST
>
> Reproduced on 2026-11-13: just docs-check reports docs/reference/plugins/bob-ledger-tools.md at 6136 words against the 6000 cap. This phase does not edit that reference page; the existing headroom task remains the matching tracker.

> **+1** by `bob-cli-kx.3.1.land` · 2026-11-13 14:37:50 EST
> **Observed since:** 2026-11-13 14:00:18 EST
>
> bob-cli-kx.3.1 land (proposed by bob-cli-kx.3.1.2/.3/.4/.6 notes): on bob-cli 01ab0767 with bob-plugins 0b1000b, just docs-check lint fails docs/reference/plugins/bob-ledger-tools.md at 6115 words (cap 6000). Already over budget (6136) before bob-cli-kx.3.1.6 added its ~60-word Gmail archive receipts section, so that removal alone would not clear it.

> **+1** by `bob-cli-lc.land` · 2026-11-13 15:55:19 EST
> **Observed since:** 2026-11-13 15:26:42 EST
>
> Proposed by bob-cli-lc.2 (note #1), lc.3 (#2), lc.6 (#1), lc.8 (#3): just docs-check on clean base 2026-11-13 reports the mounted plugins bob-ledger-tools reference page over the 6000-word cap (6136, then 6115 words), blocking docs-check for every bank phase of bob-cli-lc.

> **+1** by `bob-cli-ls.2.1.land` · 2026-11-15 17:01:52 EST
> **Observed since:** 2026-11-15 17:01:52 EST
>
> Triaged proposal from bob-cli-ls.2.1.3 note #1. Independent canonical bob_docs.markdown.count_words audit on the opened bob-plugins checkout: current 63ff165 docs/bob-ledger-tools.md is 6055 words, mounted copy also 6055, over the 6000 reference cap. The close is present in this history (61c506d: 5546 words). Immediate pre-regression f72bd4e is 6000; 63ff165 from bob-cli-lt.3 adds the Setup header and reaches 6055. This is a new post-close budget regression, not stale mounted output. Its causally responsible active epic bob-cli-lt receives a DISCOVERED ISSUE note; no duplicate task is created.

> **+1** by `1cv--1` · 2026-11-15 20:13:24 EST
> **Observed since:** 2026-11-15 20:09:07 EST
>
> kr closeout reproduces clean-base docs overage at 1caabb8: ledger-tools reference 6146 words vs 6000 cap. No docs changed in this closeout. The active Bank Setup epic lt already owns this recurrence from its Setup header additions; recording fresh impact.
>
> **References:** file:explicit:97b1d98e440b37caf15a9dc2

> **+1** by `bob-cli-o6.6.1.land` · 2026-11-21 14:54:27 EST
> **Observed since:** 2026-11-21 14:43:11 EST
>
> bob-cli-o6.6.1 land agent: the page is over its hard cap again, not just short on headroom. bob-cli dfe20ca3 + bob-plugins e6d7aed: bob-docs lint exits 1 with 'docs/reference/plugins/bob-ledger-tools.md:1: budget: over budget at 6042 words (cap 6000 for reference/)'. Cause: bob-plugins d9fe19d (bob-cli-oo.2) added the bank row note caption sentence (wc 6580 -> 6627). At 238fa91 the page was under the cap. Routed as DISCOVERED ISSUE to active epic bob-cli-oo.

> **+1** by `bob-cli-ph.6.1.land` · 2026-11-25 17:32:12 EST
> **Observed since:** 2026-11-25 16:47:26 EST
>
> bob-cli-ph.6.1 landing triage of PROPOSED FOLLOW-UP bob-cli-ph.6.1.5 #1: independent just docs-check at bob-cli d67a5b7b (2026-11-25) fails lint on unchanged mounted docs/reference/plugins/bob-ledger-tools.md, now 6040/6000 (6002 when ph.6.1.5 measured it hours earlier, so it is still growing). The ph.6.1 drawer epic never edits that page.

> **+1** by `bob-cli-pl.6.1.land` · 2026-11-25 18:08:55 EST
> **Observed since:** 2026-11-25 17:42:46 EST
>
> Landing bob-cli-pl.6.1 (proposed by phases bob-cli-pl.6.1.5 notes #1/#4 and 6.1.2-6.1.4): bob-cli just docs-check at bob-cli 9dd67c62 with linked bob-plugins aecff7d2 reports docs/reference/plugins/bob-ledger-tools.md over budget at 6040 words (cap 6000). Epic bob-cli-pl.6.1 never edited bob-plugins docs/bob-ledger-tools.md (its docs edits were property-editor.md, area-and-project-cards.md, develop/architecture.md, develop/validation.md), so not caused by it; still blocks a green docs-check.

## References

- file:explicit:1c8217323da9a411f1ee5770
- file:explicit:97b1d98e440b37caf15a9dc2

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-il: Restore editing headroom in the bob-ledger-tools reference page [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cd--code][1] | Triage catalog epic follow-ups and record verified implementation evidence | 3 |
| read-by | [agent:1cv--1][2] | Check exact duplicate failures and causal subscription epic scope before recording verification failures | 2 |
| read-by | [agent:bob-cli-ij.land][3] | Confirm follow-up is ready with evidence and links | 1 |
| read-by | [agent:bob-cli-ir.2.1.land][4] | Need the candidate report for mounted mac-capture page budget | 1 |
| read-by | [agent:bob-cli-j5.1][5] | Check if this already tracks the mac-capture docs word-budget follow-up | 1 |
| read-by | [agent:bob-cli-j8.10][6] | Need whether json-outputs word budget is already a task | 1 |
| read-by | [agent:bob-cli-k3.5.1.3][7] | Identify existing tasks for the baseline docs-check word-budget failures before recording this phase follow-up | 1 |
| read-by | [agent:bob-cli-k7.land][8] | Check overlap with the ledger-tools docs budget overage fixed in this landing | 1 |
| read-by | [agent:bob-cli-kc.4][9] | Need whether bob-ledger-tools word-budget overage is already tracked | 1 |
| read-by | [agent:bob-cli-kd.6.1.land][10] | Check scope of bob-ledger-tools reference headroom task before adding bank-section evidence | 1 |
| read-by | [agent:bob-cli-kd.land][11] | Triage bob-cli-kd follow-ups against existing beads | 1 |
| read-by | [agent:bob-cli-kx.3.1.land][12] | Confirm pre-existing docs budget, lychee, and gcal test failures are already tracked | 1 |
| read-by | [agent:bob-cli-lc.6][13] | Check whether the existing reference docs budget task covers the docs:check failure surfaced by bank category UI documentation | 1 |
| read-by | [agent:bob-cli-ld.2][14] | Need to identify the existing ledger-tools reference word-budget tracking | 1 |
| read-by | [agent:bob-cli-ls.7][15] | Cite the existing ledger-tools reference word-budget bead in this phase follow-up | 1 |
| read-by | [agent:bob-cli-lt.land][16] | Check docs budget recurrence bead for bank setup epic docs trim | 2 |
| read-by | [agent:bob-cli-ly.2][17] | Confirm this open bead already tracks the ledger-tools reference word-budget overage | 1 |
| read-by | [agent:bob-cli-ly.land][18] | Check remaining +1 reporters for ledger-tools cap | 3 |
| read-by | [agent:bob-cli-mx.land][19] | Check C follow-up duplicate (ledger-tools docs word budget) | 1 |
| read-by | [agent:bob-cli-o6.6.1.land][20] | Need the candidate report | 2 |
| read-by | [agent:bob-cli-om.10][21] | Check for an active ledger-tools docs budget task related to the current lint failures | 2 |
| read-by | [agent:bob-cli-oo.4][22] | Check whether the docs word-cap headroom task already covers bob-ledger-tools.md trimming | 1 |
| read-by | [agent:bob-cli-oo.land][23] | Check standing docs headroom task status for the bob-ledger-tools page over budget | 1 |
| read-by | [agent:bob-cli-ph.6.1.land][24] | Candidate duplicate for bob-ledger-tools.md word budget follow-up | 1 |
| read-by | [agent:bob-cli-pl.6.1.5--2][25] | Confirm docs budget follow-up tracker; do not create or modify other beads | 1 |
| read-by | [agent:bob-cli-pl.6.1.land][26] | Candidate duplicate for docs word-budget follow-ups proposed by bob-cli-pl.6.1 phases | 1 |
| read-by | [agent:bob-cli-r7.land][27] | Confirm close note carries verification evidence | 2 |
| read-by | [agent:bob-cli-t2.13][28] | Check whether this docs-check word-budget failure is already tracked before recording a phase follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cd.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cv.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ij.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ir.2.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j5.1/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j8.10/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k3.5.1.3/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k7.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kc.4/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kd.6.1.land.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kd.land/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.land.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lc.6/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.2/README.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ls.7/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lt.land.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ly.2/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ly.land/README.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mx.land/README.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.land/README.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-om.10/README.md
[22]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oo.4/README.md
[23]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oo.land/README.md
[24]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ph.6.1.land/README.md
[25]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-pl.6.1.5.md
[26]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pl.6.1.land/README.md
[27]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r7.land.md
[28]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.13/README.md

<!-- sase:referenced-by:end -->

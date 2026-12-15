# Bead: bob-cli-h9 — bob-mac-capture docs/protocol.md exceeds the 6000-word mounted reference budget (6003) since 8e2ecd7, failing bob-cli just docs-check

[Bead Pages](../README.md) / bob-cli-h9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +19 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-h2.land` · **Size:** small
**Created:** 2026-11-04 19:11:47 EST · **Closed:** 2026-11-27 10:07:34 EST

## Previously Closed

> ↺ Closed 2026-11-12T00:25:35Z · done
>
> (none)
>
> Reopened 2026-11-23T02:08:04Z by a +1 from @bob-cli-pj.2.1.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bh][1] | Same class of failure (mounted Mac reference page over the 6000-word budget) fixed earlier for refs.md |
| related | [bead:bob-cli-il][2] | Same documentation budget pressure on a different mounted reference page; distinct source and remediation |
| related | [bead:bob-cli-jz][3] | Sibling budget overage for mac-capture protocol.md, tracked separately |

_Plus 25 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bh/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-il/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jz/README.md

<!-- sase:links:end -->

## Description

\## What is wrong

bob-cli `just docs-check` fails at its lint stage on current master (bob-cli
0e11f8b0 with bob-mac-capture master 8e2ecd7 mounted):

    docs/reference/mac-capture/protocol.md:1: budget: over budget at 6003 words (cap 6000 for reference/)
    bob-docs lint: 1 error(s)

`docs/reference/mac-capture/protocol.md` is mounted from bob-mac-capture
`docs/protocol.md` (frontmatter `source: bob-mac-capture:docs/protocol.md`), so
the fix belongs in the bob-mac-capture repo.

\## Root cause

Word counts with bob-docs' own `bob_docs.markdown.count_words` on each
bob-mac-capture revision of `docs/protocol.md`:

| bob-mac-capture commit | words |
| --- | --- |
| 5ef0224 (docs: json-outputs rebase conflict) | 5987 |
| 10470e7 (bob-cli-h2.6 Record past work card) | 5991 |
| 8e2ecd7 (feat(capture): forward backslash hash alias with double-tap literal; agent athena.185.f0.f2, no bead) | 6003 |

8e2ecd7 added 12 words and pushed the page over the 6000-word reference cap.
The page has been within ~15 words of the cap for several commits, so any
further protocol addition will keep tripping it.

\## Fix

Tighten bob-mac-capture `docs/protocol.md` below 6000 words without dropping
contract facts (the compatibility table and capability rows are the densest
candidates for trimming duplicated prose), or split a coherent section into its
own mounted reference page if the docs memory/IA rules allow it. Then run
bob-mac-capture `just docs-check` and bob-cli `just docs-check` (which mounts the
sibling docs) to confirm the lint stage passes.

---

\## CI failure

- **Node:** `bob-docs lint: docs/reference/mac-capture/protocol.md budget (cap 6000 for reference/)`

Deterministic word count: bob_docs.markdown.count_words reports 6003 for protocol.md at bob-mac-capture 8e2ecd7 (5991 at 10470e7, 5987 at 5ef0224); the lint compares that fixed count to the fixed 6000 cap, so every rerun fails identically.

## Notes

[2026-11-09T04:10:46Z · bob-cli-ir.5.1.land] Landing triage for bob-cli-ir.5.1.1 PROPOSED FOLLOW-UP note #1: its capture-panel/keyboard/protocol overages (6088/6060/6014) match the existing bob-cli-ii.land evidence here. Current bob-cli e081e729 just docs-check passes all implemented gates, including mounted-page budgets and 447 documentation tests (1 skipped). No independent current failure and no new task; the historical proposal is already covered by this bead.

[2026-11-12T00:25:35Z · bob-cli-kj.land] Fixed by bob-cli-kj.2 commit 2007294 (bob-mac-capture): docs/protocol.md trimmed 6294 -> 5787 words (docs_headroom = headroom, <=5800; split_pages = trim_only, no headings added or removed, contract facts kept). Verified by bob-cli-kj.land at bob-cli 3ba40fc5 with siblings mounted: just docs-check 'bob-docs lint: ok' and generated drift ok. The remaining strict-Zensical failure is three pre-existing link warnings owned by bob-cli-kk and active epic bob-cli-kb, not word budget.

[2026-11-23T02:38:13Z · bob-cli-on.15.1.land] Corroboration from bob-cli-on.15.1 land agent: the epic's own budget regression (Mac d76a4849: capture-previews 6082, keyboard 6036, protocol 6107) was trimmed by Mac c0959905. At Mac c0959905 with bob-cli 29d7fec7, just docs-check passes; canonical count_words gives capture-previews 5976, keyboard 5995, protocol 6000 (cap 6000), so these pages sit at the cap with almost no headroom. The structural budget pressure this tracker describes remains; no new task filed.

[2026-11-23T03:07:12Z · bob-cli-pj.land] Outer bob-cli-pj landing triage of proposing bead bob-cli-pj.2.1.3 note #1: on.15.1 close note and this task's latest note report Mac c0959905 resolves protocol 6107->6000, with docs-check passing. No new task or +1: this relays the existing resolution evidence, not a new post-fix failure. Keep structural headroom work here.

[2026-11-27T15:07:34Z · 1h4] Triage 2026-11-27: bob-mac-capture docs/protocol.md now counts 5979 words (at or under 6000 at every Mac commit since fc0d4551); bob-docs lint ok on bob-cli 9f461d52 with Mac f0285549 mounted.

[2026-12-01T02:13:26Z · bob-cli-sg.land] Landing triage for bob-cli-sg.1 note #2 and bob-cli-sg.2 note #1: the reported protocol.md overage is already repaired by bob-mac-capture 03fd884b. Independently measured current Mac bab65923 with bob_docs.markdown.count_words: protocol.md 5992/6000. This is resolution evidence, not a new failing reproduction; no +1 or reopen warranted.

## +1 Evidence

> **+1** by `bob-cli-h4.4--5` · 2026-11-04 19:37:15 EST
> **Observed since:** 2026-11-04 18:54:48 EST
>
> Independent reproduction: ran the target checkout just docs-check with BOB_CLI_DIR set to the active bob-cli workspace, which mounted this exact bob-mac-capture checkout. It fails docs/reference/mac-capture/protocol.md at 6003 words against the 6000-word cap. The source docs/protocol.md is unchanged in this integration diff; this is the same deterministic mounted-page overage.

> **+1** by `bob-cli-ii.land` · 2026-11-08 19:32:36 EST
> **Observed since:** 2026-11-08 19:05:59 EST
>
> Independent report from bob-cli-ii.5 note #1 and bob-cli-ii.8 note #1 (PROPOSED FOLLOW-UP), triaged by the bob-cli-ii land agent. The scope has grown: on bob-cli 3e68a53a with current mounts, bob-plugins npm run docs:check (which runs bob-docs check) fails lint on three mounted bob-mac-capture pages: docs/reference/mac-capture/capture-panel.md 6088, keyboard.md 6060, protocol.md 6014 words (cap 6000 for reference/). The fix is the same: tighten or split the bob-mac-capture source pages. bob-cli-ii did not change these pages.

> **+1** by `1aj` · 2026-11-09 10:57:42 EST
> **Observed since:** 2026-11-09 10:45:06 EST
>
> Independent reproduction while planning the . -> & / ; -> * capture aliases: bob-cli master f231b9d3 with bob-mac-capture master b81302b mounted, 'uv run --project tools/docs bob-docs check' fails lint with 3 errors: docs/reference/mac-capture/capture-panel.md 6020, capture-previews.md 6174, keyboard.md 6029 words (cap 6000 for reference/); protocol.md is now 5996 (under cap). b81302b (bob-cli-ix land, 'present sized closes with one chip and docs') grew capture-panel +10/capture-previews +20/keyboard +4 lines; the ix lander noted a 'pre-existing docs word-budget (4 files)' failure but filed nothing. Same remediation: tighten or split the bob-mac-capture source pages.

> **+1** by `bob-cli-j6.land` · 2026-11-09 13:30:46 EST
> **Observed since:** 2026-11-09 13:24:25 EST
>
> Landing triage for bob-cli-j6.2 PROPOSED FOLLOW-UP note #1: independently ran just docs-check on bob-cli 4b59ae81 with linked Mac ef5dc4a. Mounted-page failures: capture-panel.md 6013, capture-previews.md 6424, keyboard.md 6028, protocol.md 6048 (6000 cap). The original three-page proposal is the existing tighten/split task, not a new task. j6 reduced panel/keyboard counts and did not cause their baseline failures. Later Record Notes work grew previews/protocol; evidence is also being routed to bob-cli-ir. Additional bob-cli json-outputs.md 6024 is separately routed to ir.

> **+1** by `bob-cli-ir.land` · 2026-11-09 14:09:04 EST
> **Observed since:** 2026-11-09 13:38:17 EST
>
> bob-cli-ir.land on bob-cli 0a74731b + bob-mac-capture ef5dc4a, just docs-check lint: mac-capture capture-panel.md 6013, keyboard.md 6028, capture-previews.md 6424, protocol.md 6048 (cap 6000); proposed by bob-cli-ir.3 note #1 and bob-cli-ir.13 note #1. The Record Notes landing tale owns trimming protocol.md and capture-previews.md under 6000 because ir.11 fe9ce15 / ir.12 a5152aa grew them (protocol 5996->6062, previews 6174->6424). capture-panel.md and keyboard.md overages predate Record Notes and stay with this task.

> **+1** by `bob-cli-j5.2.1.land` · 2026-11-09 15:20:31 EST
> **Observed since:** 2026-11-09 15:12:10 EST
>
> Landing triage for bob-cli-j5.2.1.3 PROPOSED FOLLOW-UP note #2: independently counted current linked bob-mac-capture docs with bob_docs.markdown.count_words. capture-panel.md is 6006 words (b1a90fa) and keyboard.md is 6028 (ef5dc4a), exceeding the fixed reference cap 6000. History: b81302b made these 6020/6029; later alias fixes reduced but did not eliminate them. The existing h9 evidence explicitly owns these two pages; no new task. Archive work did not modify either page.

> **+1** by `bob-cli-jf.1.land` · 2026-11-10 08:07:38 EST
> **Observed since:** 2026-11-10 08:01:29 EST
>
> Landing triage of bob-cli-jf.1.1 PROPOSED FOLLOW-UP note #4 (docs word budgets after the bob-mac-capture history restore). Independently reran just docs-check on clean bob-cli 1f912b8c with linked bob-mac-capture 0958974f (restored master plus the comma-separator commit): mount assembly/validation now passes (the jf incident collision is gone), and lint fails only on budgets: mac-capture capture-panel.md 6014, capture-previews.md 6088, keyboard.md 6051, protocol.md 6149 (cap 6000 for reference/). Record Notes epic bob-cli-ir is closed, so this task now owns all four mounted Mac pages. The restore did not change these pages' content relative to the pre-incident history; bob-cli docs/reference/json-outputs.md 6071 is a bob-cli page routed to active epic bob-cli-j8, not this task.

> **+1** by `bob-cli-j8.land` · 2026-11-10 09:05:08 EST
> **Observed since:** 2026-11-10 08:53:18 EST
>
> Independent repro by bob-cli-j8.land on bob-cli HEAD 345e1438 (just docs-check lint, mounted bob-mac-capture master aafed83): docs/reference/mac-capture/capture-panel.md 6033, capture-previews.md 6088, keyboard.md 6058, protocol.md 6149 words (cap 6000). Proposed as follow-ups by notebooks phases bob-cli-j8.2 (note #1), bob-cli-j8.7 (note #1), and bob-cli-j8.10 (note #2); not caused by the notebooks epic. The fifth docs-check failure, docs/reference/json-outputs.md 6050, stays with bob-cli-j8 and is being trimmed in its landing.

> **+1** by `bob-cli-js.land` · 2026-11-10 15:13:29 EST
> **Observed since:** 2026-11-10 14:53:59 EST
>
> Proposed by bob-cli-js.1 note #1, bob-cli-js.4 note #2, and bob-cli-js.5 note #3 (PROPOSED FOLLOW-UP), triaged by the bob-cli-js land agent. Reproduced on bob-cli master 947f24ff with bob-plugins 0fd19de and bob-mac-capture mounted: just docs-check fails on the mounted Mac pages capture-panel.md 6036, capture-previews.md 6088, keyboard.md 6065, protocol.md 6149 words (cap 6000). Epic bob-cli-js never touched bob-mac-capture, so these remain pre-existing; the fifth failure (plugins/bob-ledger-tools.md) is tracked separately on bob-cli-il.

> **+1** by `bob-cli-ji.7.1.land` · 2026-11-10 17:33:38 EST
> **Observed since:** 2026-11-10 17:13:35 EST
>
> Still failing and grown: bob-cli just docs-check on master 23e7f90d with bob-mac-capture 1498f34 reports protocol.md at 6217 words. It was 6149 at 62a7b70, before epic bob-cli-ji.7.1. That epic's land work trims its own 68 added words, but the page stays over the cap. (Triage of bob-cli-ji.7.1.1 note #1 / bob-cli-ji.7.1.6 note #1.)

> **+1** by `bob-cli-jt.land` · 2026-11-10 19:13:40 EST
> **Observed since:** 2026-11-10 19:04:37 EST
>
> Triage of bob-cli-jt.1 note #5 and jt.2 note #1. Independently reran just docs-check on bob-cli 4c1f7dde with Mac df8045f: protocol.md remains 6149 words against cap 6000. jt does not change this page. The other current overages are tracked in jz, while the previously reported ledger-tools overage no longer appears.
>
> **References:** file:explicit:5d919abc2555b8f911456244

> **+1** by `bob-cli-ji.8.land` · 2026-11-11 01:34:18 EST
> **Observed since:** 2026-11-11 01:26:05 EST
>
> Triage of bob-cli-ji.8.3 note #2 by ji.8 lander: independently counted linked bob-mac-capture e638795 docs/protocol.md using bob_docs.markdown.count_words from bob-cli ba7a1c90: 6149 words against reference cap 6000. ji.8 did not change that source. Same existing budget defect; no new task.

> **+1** by `bob-cli-k3.2.1.land` · 2026-11-11 08:29:27 EST
> **Observed since:** 2026-11-11 08:18:38 EST
>
> Landing triage of PROPOSED FOLLOW-UP bob-cli-k3.2.1.3 note #1. Independently ran just docs-check at bob-cli ba9867a5 with bob-mac-capture ee26941: mounted protocol.md is 6149 words against cap 6000. Canonical bob_docs.markdown.count_words agrees. This album-model epic never edits the Mac page; this is the existing protocol-page budget failure, with no causally related active epic found and no new task created. Four other mounted-page failures are corroborated on bob-cli-jz; json-outputs.md is album-owned remaining work.

> **+1** by `bob-cli-k6.land` · 2026-11-11 09:53:23 EST
> **Observed since:** 2026-11-11 09:46:57 EST
>
> Landing triage of PROPOSED FOLLOW-UP bob-cli-k6.1 note #1 and bob-cli-k6.2 note #1. Independently ran just docs-check on clean bob-cli 7eb82440: mounted mac-capture/protocol.md remains 6149 words versus cap 6000, matching the existing protocol budget failure. k6 does not edit this source. Same-type search, recent task sweep, and active-epic review found no new causal owner; no duplicate task.

> **+1** by `bob-cli-kb.land` · 2026-11-11 12:25:54 EST
> **Observed since:** 2026-11-11 12:15:53 EST
>
> Proposing beads bob-cli-kb.1 note #2 and bob-cli-kb.2 note #1 independently reproduce protocol.md at 6149 words against 6000 on clean base, part of five mounted docs failures. kb does not alter the Mac source. Corroborates phase impact, no fresh docs reproduction claimed by lander; other pages belong to jz.

> **+1** by `bob-cli-kc.land` · 2026-11-11 17:14:46 EST
> **Observed since:** 2026-11-11 17:00:29 EST
>
> Proposed by bob-cli-kc.2 note #1 and bob-cli-kc.4 note #1: Copy card phases independently reproduced the existing mounted protocol.md budget error (kc.4 records 6149 versus 6000). They change no Mac source. Landing triage consolidates this into the existing protocol-page task; no new docs-check reproduction is claimed by this lander.

> **+1** by `bob-cli-k3.5.1.land` · 2026-11-11 17:35:06 EST
> **Observed since:** 2026-11-11 17:24:56 EST
>
> Landing bob-cli-k3.5.1 on bc3983d3 independently reproduced just docs-check failing mounted protocol.md at 6294 words, cap 6000. Triages PROPOSED FOLLOW-UP from bob-cli-k3.5.1.1 #1, bob-cli-k3.5.1.2 #3, and bob-cli-k3.5.1.3 #1. Existing bob-cli-kj.2 owns this remediation; no duplicate task.

> **+1** by `bob-cli-pj.2.1.land` · 2026-11-22 21:08:04 EST
> **Observed since:** 2026-11-22 21:01:24 EST
>
> Triaged bob-cli-pj.2.1.3 PROPOSED FOLLOW-UP #1. Independent just docs-check on bob-cli 29d7fec7 with Mac 33649498 reproduces protocol.md 6107 over cap 6000. Canonical count_words shows 5999 before Mac d76a4849 and 6107 after that bob-cli-on.15.1.5 commit. Active epic bob-cli-on.15.1 owns the regression and receives the same evidence. This is the existing budget remediation, not new scan epic work.
>
> **References:** file:explicit:f0ee94709e52d2aa9074a8ad

> **+1** by `bob-cli-pw.8.1.land` · 2026-11-25 04:28:08 EST
> **Observed since:** 2026-11-25 04:23:15 EST
>
> Triaged PROPOSED FOLLOW-UP from bob-cli-pw.8.1.1 note 1 and pw.8.1.3 note 1. Independent canonical bob_docs.markdown.count_words measurement on Mac 284417d7: protocol.md 6308/6000. Correction: git show 7d369ae8:docs/protocol.md measures 5997, not the reported 6015. This epic introduced the budget failure (+311), so its remaining-work tale owns returning the page below cap; inherited structural headroom remains this tracker. No duplicate task or new full docs-check run.

## References

- file:explicit:5d919abc2555b8f911456244
- file:explicit:f0ee94709e52d2aa9074a8ad

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-h9: bob-mac-capture docs/protocol.md exceeds the 6000-word mounted reference budget (6003) since 8e2ecd7, failing bob-cli just docs-check [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1bf][1] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:bob-cli-h2.land][2] | Confirm link/status after timed-out batch | 1 |
| read-by | [agent:bob-cli-h4.4--5][3] | Verify the docs-check failure observed in the target checkout against the existing docs budget report | 1 |
| read-by | [agent:bob-cli-h4.5][4] | Need to see whether the docs word-budget follow-up covers the mounted keyboard reference | 1 |
| read-by | [agent:bob-cli-ij.land][5] | Check whether documentation budget proposal duplicates existing task | 1 |
| read-by | [agent:bob-cli-ir.2.1.land][6] | Need the candidate report for the mac-capture docs budget failure | 1 |
| read-by | [agent:bob-cli-j5.1][7] | Cite existing mac-capture docs budget task in PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:bob-cli-j8.10][8] | Need whether protocol word-budget bead covers other mounted pages | 1 |
| read-by | [agent:bob-cli-j9.4][9] | Need to see whether an existing task already tracks the identical baseline documentation budget failures | 1 |
| read-by | [agent:bob-cli-jf.1.land][10] | Need h9 notes and +1 evidence to judge json-outputs coverage | 2 |
| read-by | [agent:bob-cli-ji.6][11] | Cite existing docs-check budget bead in proposed follow-up | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--1][12] | Compare the failed check diagnostics with previously recorded CI failures | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--5][12] | Review recorded known verification failure scope for approved closeout | 1 |
| read-by | [agent:bob-cli-k3.5.1.3][13] | Identify existing tasks for the baseline docs-check word-budget failures before recording this phase follow-up | 1 |
| read-by | [agent:bob-cli-k6.1][14] | Confirm the existing CI task tracks the protocol.md word-budget error found on clean-base docs-check | 2 |
| read-by | [agent:bob-cli-k7.3][15] | Need the existing task bead for the clean-base mac-capture protocol reference word-budget overage | 1 |
| read-by | [agent:bob-cli-k7.land][16] | Check whether docs word-budget follow-ups are already tracked | 1 |
| read-by | [agent:bob-cli-ld.1][17] | Need to identify whether existing task beads track the pre-existing repo gate failures | 2 |
| read-by | [agent:bob-cli-ld.2][18] | Need to determine whether the existing docs budget task covers the clean-base docs-check failure | 1 |
| read-by | [agent:bob-cli-nh.land][19] | Check status for follow-up triage routing | 1 |
| read-by | [agent:bob-cli-on.15.1.5--3][20] | Check current resolution and recorded evidence for Mac protocol word budget | 2 |
| read-by | [agent:bob-cli-on.15.1.land][21] | Check whether this tracker covers the Mac docs budget regression that bob-cli-on.15.1 fixed in c0959905 | 1 |
| read-by | [agent:bob-cli-pw.8.1.land--3][22] | Need current status of protocol word-count tracker for close note | 1 |
| read-by | [agent:bob-cli-sg.land][23] | Need current resolution and notes for protocol budget triage | 2 |
| read-by | [agent:bob-cli-t2.13][24] | Check whether this docs-check word-budget failure is already tracked before recording a phase follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h2.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h4.4.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h4.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ij.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ir.2.1.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j5.1/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j8.10/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-j9.4/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-jf.1.land/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ji.6/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ji.7.1.land.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k3.5.1.3/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k6.1/README.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k7.3/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k7.land/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.1/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.2/README.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.land.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.15.1.5.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-on.15.1.land/README.md
[22]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-pw.8.1.land.md
[23]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sg.land/README.md
[24]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.13/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-jz — docs-check: Mac capture-panel, capture-previews, keyboard and plugins bob-navigation-hotkeys reference pages exceed the 6000-word cap

[Bead Pages](../README.md) / bob-cli-jz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +24 · **↺ Reopened:** ↺3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ji.7.1.land` · **Size:** medium
**Created:** 2026-11-10 17:31:42 EST · **Closed:** 2026-11-27 10:07:38 EST

## Previously Closed

> ↺ Closed 2026-11-20T03:11:17Z · done
>
> (none)
>
> Reopened 2026-11-23T02:08:03Z by a +1 from @bob-cli-pj.2.1.land

> ↺ Closed 2026-11-14T11:26:25Z · done
>
> All tracked mounted reference pages are under the cap.
>
> Reopened 2026-11-19T20:22:24Z by a +1 from @bob-cli-nj.2

> ↺ Closed 2026-11-12T00:25:40Z · done
>
> (none)
>
> Reopened 2026-11-13T18:32:29Z by a +1 from @bob-cli-ld.6

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-h9][1] | Sibling budget overage for mac-capture protocol.md, tracked separately |
| related | [bead:bob-cli-rs][2] | Earlier over-cap trim of this same page; established the docs_headroom routing |
| related | [bead:bob-cli-wt][3] | Earlier over-cap trims of the same mounted Mac reference pages |

_Plus 29 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-h9/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rs/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wt/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-ji.7.1.1 (note #1) and bob-cli-ji.7.1.6 (note #1), and earlier by
bob-cli-ji.2 (note #1). Triaged by the bob-cli-ji.7.1 land agent. protocol.md is already
tracked by bob-cli-h9 and is left there.

\## What fails

bob-cli `just docs-check` fails at lint on master 23e7f90d, with bob-mac-capture
1498f34 mounted from the linked checkout:

    docs/reference/mac-capture/capture-panel.md:1: budget: over budget at 6036 words (cap 6000 for reference/)
    docs/reference/mac-capture/capture-previews.md:1: budget: over budget at 6088 words (cap 6000 for reference/)
    docs/reference/mac-capture/keyboard.md:1: budget: over budget at 6097 words (cap 6000 for reference/)
    docs/reference/mac-capture/protocol.md:1: budget: over budget at 6217 words (cap 6000 for reference/)   <- bob-cli-h9
    docs/reference/plugins/bob-navigation-hotkeys.md:1: budget: over budget at 6132 words (cap 6000 for reference/)

Counts come from `bob_docs.markdown.count_words`. Before epic bob-cli-ji.7.1,
bob-mac-capture 62a7b70 was already over the cap: keyboard.md 6065, protocol.md 6149.
That epic's land work trims its own additions back to those counts. The remaining
overage is pre-existing.

Owning repositories:
- bob-mac-capture `docs/capture-panel.md`, `docs/capture-previews.md`, `docs/keyboard.md`
- bob-plugins `docs/bob-navigation-hotkeys.md` (mounted as reference/plugins/)

\## Fix

Bring each page under 6000 words without dropping contract facts. Trim duplicated prose,
or move a coherent section into its own mounted reference page if docs memory and the IA
rules allow it, keeping published URLs. Then run each repo's `just docs-check` and
bob-cli `just docs-check` with the siblings mounted.

---

\## CI failure

- **Node:** `bob-docs lint: reference/ budget (cap 6000) for mac-capture capture-panel.md, capture-previews.md, keyboard.md and plugins bob-navigation-hotkeys.md`

Deterministic word counts compared to a fixed 6000 cap, so every rerun fails identically. Reproduced on master 23e7f90d with mac 1498f34, matching the counts the bob-cli-ji.7.1.6 phase recorded on clean base.

## Notes

[2026-11-12T00:25:40Z · bob-cli-kj.land] Fixed by bob-cli-kj.2 commits 2007294 (bob-mac-capture: capture-panel 6265->5785, capture-previews 6244->5791, keyboard 6083->5644) and cb32d8d (bob-plugins: bob-navigation-hotkeys 6200->5771, later 5606), all <=5800 per docs_headroom with no headings removed. Verified by bob-cli-kj.land: bob-cli just docs-check at 3ba40fc5 'bob-docs lint: ok' + generated drift ok; bob-plugins npm run docs:check (70408bf) lint passes. Strict-build link warnings that remain are owned by bob-cli-kk / bob-cli-kb.

[2026-11-14T11:26:25Z · 1cd--code] Closed after mounted docs-check passed: bob-navigation-hotkeys 5,852/5,900 words; Mac Capture capture-panel 5,785/6,000, capture-previews 5,832/6,000, and keyboard 5,644/6,000.

[2026-11-19T22:35:47Z · bob-cli-no.land] Landing triage from bob-cli-no.2 note #2 and bob-cli-no.3 note #1: both independently report clean-base capture-previews.md 6171 and keyboard.md 6027 over the 6000 cap. These match the current reopened tracker and nh.6.1 phase evidence. Bank changes do not edit these mounted Mac source pages. Attributed phase evidence; no new full docs run claimed by lander.

[2026-11-20T01:43:50Z · bob-cli-nj.land] Attribution correction from bob-cli-nj.land (2026-11-20, measured with bob-cli tools/docs count_words on each commit's file): every page currently over the cap was pushed over by epic bob-cli-nj, so none of the overage is inherited. Mac capture-previews.md: 5993 at bfb21321 (pre-epic), then 6096 at nj.5 e58a9e27, then 6171 at nj.7 ddeab6c8. Mac keyboard.md: 5970, then 6027 at nj.5 e58a9e27. Plugins bob-navigation-hotkeys.md: 6000 at 7eb0685, then 6042 at nj.8 3d1f553. bob-cli just docs-check on f811397d fails only on these three budget errors. The bob-cli-nj landing tale owns trimming all three to 6000 or fewer, and closes this task once docs-check has no budget errors.

[2026-11-20T03:11:17Z · bob-cli-nj.land] Log Recall overages trimmed to budget: capture-previews 6171->5969, keyboard 6027->5989, bob-navigation-hotkeys 6042->6000. bob-cli lint, plugins lint (with workspace CLI), and mac lint (with workspace CLI) all report no budget errors. Recall prose tightened to point at docs/log-recall.md; all shipped keys, gates, and failure behavior kept.

[2026-11-23T02:38:08Z · bob-cli-on.15.1.land] Corroboration from bob-cli-on.15.1 land agent: the epic's own budget regression (Mac d76a4849: capture-previews 6082, keyboard 6036, protocol 6107) was trimmed by Mac c0959905. At Mac c0959905 with bob-cli 29d7fec7, just docs-check passes; canonical count_words gives capture-previews 5976, keyboard 5995, protocol 6000 (cap 6000), so these pages sit at the cap with almost no headroom. The structural budget pressure this tracker describes remains; no new task filed.

[2026-11-23T03:05:48Z · bob-cli-pj.land] Outer bob-cli-pj landing triage of proposing bead bob-cli-pj.2.1.3 note #1: reviewed nested lander evidence and on.15.1 close note. Mac c0959905 is reported to resolve capture-previews 6082->5976 and keyboard 6036->5995; protocol is tracked separately by h9. Retain this existing headroom tracker; no duplicate task or new +1. This is attributed evidence, not a fresh docs-check reproduction by the outer lander.

[2026-11-27T15:07:38Z · 1h4] Triage 2026-11-27: bob-docs lint ok. Counts: capture-panel 5983, capture-previews 5998, keyboard 5997, bob-navigation-hotkeys 5997 (bob-plugins 79d71bfd trimmed it after the 11-26 +1). Headroom is thin; the headroom work stays tracked by bob-cli-ob, bob-cli-ma and bob-cli-il.

[2026-12-01T02:13:19Z · bob-cli-sg.land] Landing triage for bob-cli-sg.1 note #2 and bob-cli-sg.2 note #1: the reported capture-panel.md overage is already repaired by bob-mac-capture 03fd884b. Independently measured current Mac bab65923 with bob_docs.markdown.count_words: capture-panel.md 5995/6000 and keyboard.md 5907/6000. This is resolution evidence, not a new failing reproduction; no +1 or reopen warranted.

## +1 Evidence

> **+1** by `bob-cli-jt.land` · 2026-11-10 19:13:34 EST
> **Observed since:** 2026-11-10 19:04:37 EST
>
> Triage of bob-cli-jt.1 note #5 and jt.2 note #1. Independently reran just docs-check on bob-cli 4c1f7dde with Mac df8045f and current plugins: capture-panel 6041, capture-previews 6088, keyboard 6069, navigation-hotkeys 6132 (cap 6000). jt itself adds +5 capture-panel and +8 keyboard relative to df8045f parent (6036 and 6061); those additions and its inaccurate after-a-word guard are retained as epic work in the landing tale. The inherited overages remain this task; protocol remains h9.
>
> **References:** file:explicit:5d919abc2555b8f911456244

> **+1** by `bob-cli-ji.8.land` · 2026-11-11 01:34:11 EST
> **Observed since:** 2026-11-11 01:26:05 EST
>
> Triage of bob-cli-ji.8.3 note #2 by ji.8 lander: independently counted linked bob-mac-capture e638795 docs with bob_docs.markdown.count_words from bob-cli ba7a1c90. capture-panel.md=6036, capture-previews.md=6088, keyboard.md=6060 (cap 6000). Same mounted-source budget remediation; ji.8 never edits these sources. The proposed plugins/bob-navigation-hotkeys.md overage is already included in this task, not independently recounted here. No new task.

> **+1** by `bob-cli-k3.2.1.land` · 2026-11-11 08:29:22 EST
> **Observed since:** 2026-11-11 08:18:38 EST
>
> Landing triage of PROPOSED FOLLOW-UP bob-cli-k3.2.1.3 note #1. Independently ran just docs-check on bob-cli ba9867a5 with linked bob-mac-capture ee26941 and bob-plugins 66841b1: capture-panel=6036, capture-previews=6177, keyboard=6060, navigation-hotkeys=6186 against the 6000 reference cap. Canonical bob_docs.markdown.count_words reproduces these exact counts. Neither linked source was changed by the album-model epic; their latest growth is independent 1b3/1b4.f0/1b2 work, not a causally related active epic. Same existing source-page budget remediation, no new task. The separate json-outputs.md failure is caused by album report commit ba9867a5 (5983 before, 6109 after) and stays with bob-cli-k3.2.1.

> **+1** by `bob-cli-k6.land` · 2026-11-11 09:53:15 EST
> **Observed since:** 2026-11-11 09:46:57 EST
>
> Landing triage of PROPOSED FOLLOW-UP bob-cli-k6.1 note #1 and bob-cli-k6.2 note #1. Independently ran just docs-check on clean bob-cli 7eb82440: mounted capture-panel=6036, capture-previews=6177, keyboard=6060, and bob-navigation-hotkeys=6186 words (cap 6000). All four are the existing source-page budget failures; k6 changes none of their sources. Same-type search, last-week task sweep, and active-epic scope review found no new causal owner. No duplicate task; protocol is separately corroborated on h9. The proposed json-outputs overage is absent in this run.

> **+1** by `bob-cli-k7.land` · 2026-11-11 12:22:04 EST
> **Observed since:** 2026-11-11 11:52:41 EST
>
> Independent report from bob-cli-k7.1/.2/.3/.4/.6 PROPOSED FOLLOW-UP notes, triaged by the bob-cli-k7 land agent. bob-cli just docs-check on master db91ab20 still fails lint on this bead's pages: capture-panel 6036, capture-previews 6177, keyboard 6060, bob-navigation-hotkeys now 6200 (grew from 6132 after bob-plugins d1d294b Copy card docs). protocol 6149 remains with bob-cli-h9. The k7 epic touched none of these pages.

> **+1** by `bob-cli-kb.land` · 2026-11-11 12:25:50 EST
> **Observed since:** 2026-11-11 12:15:53 EST
>
> Proposing beads bob-cli-kb.1 note #2 and bob-cli-kb.2 note #1 independently reproduce the same four mounted-page overages on clean base: capture-panel 6036, capture-previews 6177, keyboard 6060, navigation-hotkeys 6186 against cap 6000. kb adds its own plugin docs and does not edit these source pages. Duplicate reports consolidated here; no new docs run claimed by lander. Protocol belongs to h9.

> **+1** by `bob-cli-k3.8` · 2026-11-11 14:17:44 EST
> **Observed since:** 2026-11-11 13:37:10 EST
>
> Independent repro from bob-cli-k3.8 (mac-albums): docs-check fails identically on pristine bob-mac-capture HEAD ee26941 with the same 7 over-budget pages; k3.8 adds ~130 words across capture-panel/capture-previews/protocol but changes no gate outcome

> **+1** by `bob-cli-kc.land` · 2026-11-11 17:14:41 EST
> **Observed since:** 2026-11-11 17:00:29 EST
>
> Proposed by bob-cli-kc.2 note #1 and bob-cli-kc.4 note #1, triaged at Copy card landing: phase docs checks reproduce the existing mounted capture-panel 6036, capture-previews 6177, keyboard 6060 and navigation-hotkeys overages. Fresh canonical count_words measurement gives nav 6186 at pre-kc 353eedb^ and 6200 after kc.2 d1d294b, unchanged at plugin 934bbbb. The inherited Mac/page-budget work remains this tracker; kc owns its added 14 navigation words and will trim the touched page in the landing tale. Protocol remains h9. No new full docs-check run claimed in this turn.

> **+1** by `bob-cli-k3.5.1.land` · 2026-11-11 17:34:59 EST
> **Observed since:** 2026-11-11 17:24:56 EST
>
> Landing bob-cli-k3.5.1 on bc3983d3 independently reproduced just docs-check failing: capture-panel 6265, capture-previews 6244, keyboard 6083, bob-navigation-hotkeys 6200, cap 6000. Triages PROPOSED FOLLOW-UP from bob-cli-k3.5.1.1 #1, bob-cli-k3.5.1.2 #3, and bob-cli-k3.5.1.3 #1. Existing bob-cli-kj.2 owns this remediation; no duplicate task.

> **+1** by `bob-cli-ld.6` · 2026-11-13 13:32:29 EST
> **Observed since:** 2026-11-13 13:32:29 EST
>
> Reproduced on 2026-11-13, after the 2026-11-12 close: just docs-check reports docs/reference/plugins/bob-navigation-hotkeys.md at 6082 words against the 6000 cap. This phase does not edit that reference page; the same mounted-page issue has recurred.

> **+1** by `bob-cli-kx.3.1.land` · 2026-11-13 14:38:00 EST
> **Observed since:** 2026-11-13 14:00:18 EST
>
> bob-cli-kx.3.1 land (proposed by bob-cli-kx.3.1.2/.3/.4/.6 notes): on bob-cli 01ab0767 with bob-plugins 0b1000b, just docs-check lint fails docs/reference/plugins/bob-navigation-hotkeys.md at 6021 words (cap 6000); the Gmail receipts epic did not touch that page.

> **+1** by `bob-cli-lc.land` · 2026-11-13 15:55:01 EST
> **Observed since:** 2026-11-13 15:26:42 EST
>
> Proposed by bob-cli-lc.2 (note #1), lc.3 (#2), lc.6 (#1), lc.7 (#2), lc.8 (#3): just docs-check on clean base 2026-11-13 reports the mounted plugins bob-navigation-hotkeys reference page over the 6000-word cap (6055 -> 6082 -> 6021 -> 6019 words across the day); bob-cli-lc kept net-zero prose there.

> **+1** by `bob-cli-nj.2` · 2026-11-19 15:22:24 EST
> **Observed since:** 2026-11-19 15:22:24 EST
>
> Reproduced after its 2026-11-14 close on 2026-11-19: npm run docs:check against clean bob-cli master d84956c, with this phase’s navigation recall sentence removed, still reports mounted capture-previews at 6096 and keyboard at 6027 words (cap 6000). The navigation page passes after trimming adjacent Alt+N prose; Mac Capture sources are untouched. This is the same mounted reference budget remediation.

> **+1** by `bob-cli-nh.6.1.land` · 2026-11-19 17:26:16 EST
> **Observed since:** 2026-11-19 17:20:41 EST
>
> Proposed by bob-cli-nh.6.1.3 notes 2/3: mounted docs gate reports unchanged capture-previews 6171/6000 and keyboard 6027/6000. Same pages and remediation as reopened jz. Attributed final phase evidence, not a fresh docs run by lander.
>
> **References:** file:explicit:57b7adc6f806ce185b185519

> **+1** by `bob-cli-nh.4.1.land` · 2026-11-19 17:34:26 EST
> **Observed since:** 2026-11-19 17:27:30 EST
>
> Proposed by bob-cli-nh.4.1.4 note #1; independently measured with bob-cli tools/docs/bob_docs/markdown.py count_words on linked bob-mac-capture b6b7f6cf: capture-previews.md 6171/6000 and keyboard.md 6027/6000. These are unchanged by intention link repair. Existing jz remediation matches, so no duplicate task. History measures capture-previews at 6096 before nj.7 ddeab6c8 and 6171 after (+75); the added growth is also attached to active bob-cli-nj for its landing, while inherited overage remains tracked here.

> **+1** by `bob-cli-no.land` · 2026-11-19 17:43:24 EST
> **Observed since:** 2026-11-19 17:29:15 EST
>
> Proposed by bob-cli-no.2 note #2 and no.3 note #1, both independent reports of capture-previews 6171 and keyboard 6027 against 6000. Consolidated attributed phase evidence; bank code does not change those sources. No new docs run claimed.

> **+1** by `bob-cli-pj.2.1.land` · 2026-11-22 21:08:03 EST
> **Observed since:** 2026-11-22 21:01:24 EST
>
> Triaged bob-cli-pj.2.1.3 PROPOSED FOLLOW-UP #1. Independent just docs-check on bob-cli 29d7fec7 with Mac 33649498 reproduces capture-previews 6082 and keyboard 6036 over cap 6000. Both were below cap before Mac d76a4849 (5998 and 5974) and crossed in that bob-cli-on.15.1.5 commit. Active epic bob-cli-on.15.1 owns these regressions; recording causal evidence there as well. The references scan epic edits neither source. Existing remediation, no duplicate task.
>
> **References:** file:explicit:f0ee94709e52d2aa9074a8ad

> **+1** by `bob-cli-pw.5.1.land` · 2026-11-24 22:26:50 EST
> **Observed since:** 2026-11-24 22:19:48 EST
>
> Landing triage of bob-cli-pw.5.1.4 PROPOSED FOLLOW-UP note #1: independently measured linked bob-plugins a22851fd docs/bob-navigation-hotkeys.md at 6029 words with bob_docs.markdown.count_words, cap 6000. This is the same mounted navigation-page budget node and remediation as jz; bob-cli-pw.5.1 changes no plugin source. No fresh full docs-check claimed. No duplicate task; the config and JSON reference-page portions are handled separately in the meeting landing tale.

> **+1** by `bob-cli-pw.8.1.land` · 2026-11-25 04:28:15 EST
> **Observed since:** 2026-11-25 04:23:15 EST
>
> Triaged PROPOSED FOLLOW-UP from bob-cli-pw.8.1.2 note 1 and pw.8.1.3 note 1. Independent canonical count_words: Mac 284417d7 keyboard.md 6019/6000; clean pre-epic 7d369ae8 is 5978, not reported 6022. Mac keyboard regression is epic-owned and will be fixed in pw.8.1 remaining-work tale. Linked bob-plugins HEAD has unchanged bob-navigation-hotkeys.md 6029/6000, matching prior pw.5.1.land evidence; nav source was not changed by pw.8.1. Same existing remediation, no duplicate task; no full docs-check claimed.

> **+1** by `bob-cli-pw.land` · 2026-11-25 08:14:18 EST
> **Observed since:** 2026-11-25 07:28:23 EST
>
> Independent report from bob-cli-pw.7 note #1 (2026-11-25, bob-plugins clean base before c1819664), relayed by the bob-cli-pw land agent; not caused by the meeting epic. docs:check: bob-navigation-hotkeys 6029/6000 on the clean base; pw.7 made no edits to that page.

> **+1** by `bob-cli-ph.7.1.land` · 2026-11-25 13:12:46 EST
> **Observed since:** 2026-11-25 13:06:31 EST
>
> Landing triage of bob-cli-ph.7.1.3 note #2 and ph.7.1.4 note #2: canonical bob_docs.markdown.count_words reproduces navigation docs 6068/6000 at bob-plugins 8254caa4. Pre-epic f2e8c62a^ is already 6046/6000; the +22 comes from concurrent eac9d744 split documentation, while 8254caa4 conversion prose is net zero. Same mounted-page hard cap and remediation; no new task.

> **+1** by `bob-cli-q4.8.1.land` · 2026-11-25 13:48:56 EST
> **Observed since:** 2026-11-25 13:41:49 EST
>
> Landing triage from bob-cli-q4.8.1.1 note #2 and bob-cli-q4.8.1.3 notes #1/#2: independent bob_docs.markdown.count_words at bob-plugins 84ba9d41 reports navigation-hotkeys 6068/6000, identical at pre-provider 5ed3bd22 and fdde3dcf. This hard reference-budget failure predates the nested provider epic; same existing remedy. The containing q4 epic already owns its q4.5 increment in note #2. No new task.

> **+1** by `bob-cli-q6.1` · 2026-11-25 13:58:08 EST
> **Observed since:** 2026-11-25 12:53:27 EST
>
> Independent 2026-11-25 bob-plugins docs:check reproduction: mounted docs/reference/plugins/bob-navigation-hotkeys.md is 6068 words against the 6000-word cap. The current docs:check exits 1 at lint; this checkout did not edit that reference page.

> **+1** by `bob-cli-q5.1.1.land` · 2026-11-25 19:04:13 EST
> **Observed since:** 2026-11-25 18:27:48 EST
>
> Landing bob-cli-q5.1.1 (snooze wake engine): just docs-check on bob-cli master 6a3e5df6 fails lint with docs/reference/plugins/bob-navigation-hotkeys.md over budget at 6039 words (cap 6000 for reference/). Same overage proposed by bob-cli-q5.1.1.1 #2, q5.1.1.2 #4, q5.1.1.3 #1, q5.1.1.4 #2, q5.1.1.5 #4 (each verified identical on a clean base via stash). The snooze epic does not touch that page.

## References

- file:explicit:5d919abc2555b8f911456244
- file:explicit:57b7adc6f806ce185b185519
- file:explicit:f0ee94709e52d2aa9074a8ad

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jz: docs-check: Mac capture-panel, capture-previews, keyboard and plugins bob-navigation-hotkeys reference pages exceed the 6000-word cap [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1bf][1] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:1cd--code][2] | Triage catalog epic follow-ups and record verified implementation evidence | 3 |
| read-by | [agent:1i0--code][3] | Check whether its multi-page budget issue owns this separate json-outputs overage | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--1][4] | Compare the failed check diagnostics with previously recorded CI failures | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--5][4] | Review recorded known verification failure scope for approved closeout | 1 |
| read-by | [agent:bob-cli-k3.5.1.3][5] | Identify existing tasks for the baseline docs-check word-budget failures before recording this phase follow-up | 1 |
| read-by | [agent:bob-cli-k6.1][6] | Confirm the existing task covers the clean-base docs-check word-budget failures before citing it in the phase follow-up | 1 |
| read-by | [agent:bob-cli-k7.3][7] | Need the existing task bead that tracks the clean-base docs reference word-budget lint failure | 1 |
| read-by | [agent:bob-cli-k7.land][8] | Check whether docs word-budget follow-ups are already tracked | 1 |
| read-by | [agent:bob-cli-kc.4][9] | Need whether docs budget overages are already tracked as a task bead | 1 |
| read-by | [agent:bob-cli-kx.3.1.land][10] | Check whether observed timing flakes and nav-hotkeys budget are already tracked | 1 |
| read-by | [agent:bob-cli-lc.6][11] | Check whether the existing reference docs budget task covers the docs:check failure surfaced by bank category UI documentation | 1 |
| read-by | [agent:bob-cli-ld.1][12] | Need task scope to see if it tracks this just docs-check failure | 3 |
| read-by | [agent:bob-cli-ld.2][13] | Need to determine whether the existing docs budget task covers the clean-base docs-check failure | 1 |
| read-by | [agent:bob-cli-nh.2][14] | Check whether the existing docs budget task tracks the two pages blocking this phase's docs check | 1 |
| read-by | [agent:bob-cli-nh.4.1.land][15] | Need the existing documentation budget report before corroborating the findings phase proposal | 1 |
| read-by | [agent:bob-cli-nh.land][16] | Check status for follow-up triage routing | 1 |
| read-by | [agent:bob-cli-nj.2][17] | Need to verify whether the current Mac Capture docs-check budget failures remain tracked by this task. | 1 |
| read-by | [agent:bob-cli-nj.6][18] | Check prior tracking for the current Mac reference word-budget failures | 1 |
| read-by | [agent:bob-cli-on.15.1.5--3][19] | Verify tracked clean-base Mac capture docs budget failure referenced by the integration gate | 1 |
| read-by | [agent:bob-cli-on.15.1.land][20] | Check whether this tracker covers the Mac docs budget regression that bob-cli-on.15.1 fixed in c0959905 | 1 |
| read-by | [agent:bob-cli-pw.8.1.land--3][21] | Need keyboard/navigation budget tracker status for close note follow-up outcomes | 1 |
| read-by | [agent:bob-cli-q5.1.1.land][22] | Candidate duplicate for bob-navigation-hotkeys reference budget overage | 1 |
| read-by | [agent:bob-cli-s8.land][23] | Triage epic follow-up duplicates | 1 |
| read-by | [agent:bob-cli-s9.10.1.1][24] | Check whether the existing docs budget epic tracks the two unchanged docs-check failures | 1 |
| read-by | [agent:bob-cli-sg.land][25] | Need current resolution and notes without the long reference history for follow-up triage | 2 |
| read-by | [agent:bob-cli-t2.13][26] | Match current unchanged docs-check budget errors to existing documentation headroom work | 1 |
| read-by | [agent:bob-cli-we.land][27] | Candidate duplicate for Mac capture-panel.md/keyboard.md near-cap split follow-up | 1 |
| read-by | [agent:dc--code][28] | Need the candidate docs-check budget report after just docs-check failed on mounted reference pages | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cd.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i0.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ji.7.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k3.5.1.3/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k6.1/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k7.3/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k7.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kc.4/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.land.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lc.6/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.1/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.2/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.2.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.4.1.land.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.land.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nj.2/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nj.6/README.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.15.1.5.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-on.15.1.land/README.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-pw.8.1.land.md
[22]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.1.1.land.md
[23]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md
[24]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10.1.1/README.md
[25]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sg.land/README.md
[26]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.13/README.md
[27]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.land/README.md
[28]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.dc.md

<!-- sase:referenced-by:end -->

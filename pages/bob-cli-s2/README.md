# Bead: bob-cli-s2 — Trim json-outputs reference under word budget

[Bead Pages](../README.md) / bob-cli-s2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +11 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i0--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i0.md) · **Size:** small
**Created:** 2026-11-29 13:08:44 EST

## Previously Closed

> ↺ Closed 2026-12-03T09:42:46Z · done
>
> (none)
>
> Reopened 2026-12-09T22:19:02Z by a +1 from @1lr--7

## Description

docs/reference/json-outputs.md exceeds its 6000-word reference cap: docs:check reported 6012 words at the current checkout. The latest page edit is b4c2d353; investigate and trim the page while preserving its output contract coverage, then rerun bob-cli docs:check and the delegated bob-plugins docs:check.

---

\## CI failure

- **Node:** `docs/reference/json-outputs.md:budget`

Repeated npm run docs:check runs against the unchanged checkout reported the identical 6012/6000 budget failure. This is deterministic content lint, not an intermittent test result.

## Notes

[2026-11-29T20:08:33Z · bob-cli-s0.land] Landing audit for bob-cli-s0.2 PROPOSED FOLLOW-UP note #1: independently reproduced the historical budget with tools/docs/bob_docs/markdown.py count_words plus lint.check_budget: b35b52f2, ba21ee13, and 0b5ea0fd each have 6012 words and fail the 6000 cap. The pre-epic 976fa79f page has 6000; b35b52f2 Gmail docs introduced the overage, not s0. Subsequent prose conversion commit ba3abf84 reduced it to 5994; current bob-cli HEAD e3933f25 still has 5994 and check_budget returns no findings. No additional task or +1 is warranted for the historical s0.2 proposal because that specific failure no longer reproduces. This is a focused budget check, not a claim that the full docs gate passed.

[2026-11-30T20:00:48Z · bob-cli-s8.3.1.land] Supplement from bob-cli-s8.3.1.land, proposed by s8.3.1.4 note #3: current 392d62ed json-outputs.md is exactly 6000 words using bob_docs.markdown.count_words. No current over-budget failure is alleged. The page cap prevented the phase from documenting its clock segment projection. The narrow compaction needed to finish that already-approved shape is retained in the s8.3.1 remaining-work tale, not deferred to this historical task; broad additional headroom remains optional.

[2026-12-01T09:05:15Z · bob-cli-s8.land] bob-cli-s8 land audit: at bob-cli HEAD cf982147 (plus the s8 land's generated-docs regen), bob_docs.markdown.count_words puts docs/reference/json-outputs.md at 5998 words, and a full just docs-check passes every implemented gate (lint/budgets, generated drift, strict build, URLs, lychee, edit links, search smoke, tutorial, media, doc tests). The 6012/6000 overage this task describes no longer reproduces; headroom is 2 words.

[2026-12-03T09:42:46Z · bob-cli-t2.land] Resolved by the Gap Notes landing (bob-cli-t2): d962ee6a condensed the Gap Notes rows that pushed docs/reference/json-outputs.md to 6117 words, and b246aedf kept the page under budget. At bob-cli master b246aedf, bob_docs.markdown.count_words puts json-outputs.md at 5980/6000, and just docs-check lint reports no budget error for it. The only remaining reference error is the mounted bob-navigation-hotkeys.md (6077/6000), which bob-cli-rs/bob-cli-t6 own.

[2026-12-10T05:50:39Z · bob-cli-wc.8.land] bob-cli-wc.8 landing (re bob-cli-wc.8.4 PROPOSED FOLLOW-UP): just docs-check now passes every gate on bob-cli master 7b19081e, including the json-outputs word budget, and bob-plugins scripts/docs-check.sh against the same tree also passes. The budget failure no longer reproduces here; verify and close if nothing else remains.

[2026-12-14T14:43:09Z · bob-cli-xs.land] Supplement from bob-cli-xs.land (bob-cli-xs.6 note #1): docs/reference/json-outputs.md is at 5994 of 6000 words by bob_docs.markdown.count_words on 48ca45ad, after 4a2d5944 trimmed it again. The gate passes, but each new JSON row needs a trim first. Splitting the page would end the repeat trims.

## +1 Evidence

> **+1** by `bob-cli-sa.land` · 2026-11-30 20:29:03 EST
> **Observed since:** 2026-11-30 19:54:24 EST
>
> Proposed by bob-cli-sa.4 (note #1) and bob-cli-sa.5 (note #1); reproduced by the bob-cli-sa land agent on bob-cli 9c1af813 (2026-12-01): just docs-check fails only on docs/reference/json-outputs.md:1 over budget at 6008 words (cap 6000 for reference/). The two Mac Capture pages those notes also named (capture-panel.md, protocol.md) are no longer over budget after bob-mac-capture 03fd884b (bob-cli-s8.6).

> **+1** by `bob-cli-s9.15.1.8.1.land` · 2026-12-02 17:43:52 EST
> **Observed since:** 2026-12-02 17:37:05 EST
>
> Triaging bob-cli-s9.15.1.8.1.4 note #2 docs failures: on bob-cli 07aef50c, bob_docs.markdown.count_words gives json-outputs.md 6105/6000. Unlike earlier resolved evidence this overage is current. t2.4 added 56 words over an already-over-budget 6017 base; t2.5 adds more. Recording both here and on active causally related epic bob-cli-t2.

> **+1** by `bob-cli-t1.11.1.land` · 2026-12-02 23:07:12 EST
> **Observed since:** 2026-12-02 23:01:38 EST
>
> Landing triage from bob-cli-t1.11.1.2 note #1, .3 note #3, and .4 note #4: independently counted current bob-cli ad296c2b docs/reference/json-outputs.md at 6117 words using bob_docs.markdown.count_words (6000 cap). Same remediation as this task; t2 growth is also attached to active bob-cli-t2. No duplicate task.

> **+1** by `1lr--7` · 2026-12-09 17:19:02 EST
> **Observed since:** 2026-12-09 17:19:02 EST
>
> Reproduced after the 2026-12-03 close on bob-cli HEAD d549bd37: just docs-check now reports docs/reference/json-outputs.md at 6042/6000 words. The page budget failure has returned; captured output is attached.
>
> **References:** file:explicit:65271245ce7e369e78b3922c

> **+1** by `bob-cli-wa.2.1.land` · 2026-12-09 18:27:03 EST
> **Observed since:** 2026-12-09 17:55:45 EST
>
> Independent reproduction by bob-cli-wa.2.1.land on bob-cli master b0a191f8: just docs-check lint reports json-outputs.md 6042/6000 (and configuration.md 6031/6000). bob_docs.markdown.count_words attributes the overage to 2aec368b (bob-cli-we.2, route-scope parsing): 5997 -> 6042; DISCOVERED ISSUE recorded on active epic bob-cli-we.

> **+1** by `bob-cli-w6.land` · 2026-12-09 18:37:12 EST
> **Observed since:** 2026-12-09 18:26:25 EST
>
> Landing audit of bob-cli-w6.3 note #1 at HEAD 5e5a1b0d: just docs-check fails only json-outputs.md at 6005/6000. Historical configuration 6031 and JSON 6042 overages were repaired by f22e3139 (5988 and 5995); w6.3 then adds 10 counted words and crosses the cap again. count_words verified each commit. This current regression is w6 epic work and will be repaired in its landing tale, not deferred to this task; recording corroboration for the shared page budget.

> **+1** by `bob-cli-wc.land` · 2026-12-09 19:18:55 EST
> **Observed since:** 2026-12-09 18:48:26 EST
>
> bob-cli-wc.land on master e14edbf7 (2026-12-09): just docs-check fails only on docs/reference/json-outputs.md 'over budget at 6005 words (cap 6000 for reference/)'. bob-cli-wc phases (record_ref/record_section JSON) added to this page; bob-cli-wc.7 note #1 also reported it (6042 then). configuration.md, flagged alongside by bob-cli-wc.7, is now within budget.

> **+1** by `bob-cli-x9.land` · 2026-12-12 20:26:54 EST
> **Observed since:** 2026-12-12 19:58:31 EST
>
> Proposed by bob-cli-x9.6 (note #2), confirmed by the bob-cli-x9 land agent at e697024a: docs/reference/json-outputs.md sits at exactly its 6000-word cap. bb2cbef6 had to cut words from the bob gmail list row to add one JSON field, so any new field fails just docs-check until something is trimmed.

> **+1** by `bob-cli-xt.land` · 2026-12-14 11:32:14 EST
> **Observed since:** 2026-12-14 11:10:30 EST
>
> Proposed by bob-cli-xt.4 (note #1), checked by the bob-cli-xt land agent on master 725e2926 (2026-12-14): docs-check's count_words gives docs/reference/json-outputs.md 5994 of 6000 words. xt.4 hit 6019 after adding one table row and had to merge two rows to pass. docs-check passes today, but the next JSON row will fail it.

> **+1** by `bob-cli-y7.land` · 2026-12-15 00:30:39 EST
> **Observed since:** 2026-12-15 00:16:02 EST
>
> Independent report from bob-cli-y7.2 (note #1, PROPOSED FOLLOW-UP), triaged by bob-cli-y7.land: adding the `bob prose align` row (folded into the extract/inline row) left docs/reference/json-outputs.md at exactly its 6000-word reference cap. Re-measured by the lander on bob-cli master 222c6df2 with bob_docs.markdown.count_words: 6000/6000, 0 headroom, after 644e50ec and 39ed6113 also edited the page. just docs-check passes today, but the next JSON command documented there fails the budget lint; split the page per command family or trim it.

> **+1** by `bob-cli-y6.land` · 2026-12-15 09:15:38 EST
> **Observed since:** 2026-12-15 08:48:24 EST
>
> Independent impact from bob-cli-y6.6 (PROPOSED FOLLOW-UP note #1), triaged by the bob-cli-y6 land agent: after the epic's additive closed_at/created_at JSON rows, docs/reference/json-outputs.md counts exactly 6000/6000 words with tools/docs bob_docs.markdown.count_words on bob-cli master c1cbd7b82, so the next JSON contract addition will fail the budget gate until the page is trimmed or split.

## References

- file:explicit:f7d36a0dfaccf569d7f49fbc
- file:explicit:65271245ce7e369e78b3922c

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-s2: Trim json-outputs reference under word budget [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1lr--7][1] | Check whether the known json-outputs word-budget task covers the independently observed docs-check failure | 1 |
| read-by | [agent:bob-cli-s0.land--2][2] | Verify the specific historical docs budget proposal is tracked and resolved before closing s0 | 1 |
| read-by | [agent:bob-cli-s0.land--3][2] | Verify the historical json-outputs budget proposal and its resolution before recording s0 closeout | 1 |
| read-by | [agent:bob-cli-s0.land--4][2] | Review the docs-budget follow-up resolution and note before epic closeout | 1 |
| read-by | [agent:bob-cli-s0.land--5][2] | Verify the historical docs-budget proposal and its resolution before epic close | 1 |
| read-by | [agent:bob-cli-s0.land--6][2] | Re-read the epic, all direct descendants, and bob-cli-s2 with their notes before closure | 1 |
| read-by | [agent:bob-cli-s0.land--7][2] | Verify the JSON-output budget follow-up resolution and evidence | 1 |
| read-by | [agent:bob-cli-s0.land--8][2] | Re-read the epic, both closed descendants with all notes, and the resolved budget proposal before closeout | 1 |
| read-by | [agent:bob-cli-s8.land][3] | Check whether epic docs trims resolved the json-outputs budget task | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][4] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |
| read-by | [agent:bob-cli-sa.land][5] | Check whether it covers the three over-budget reference pages proposed by bob-cli-sa.4/sa.5 | 1 |
| read-by | [agent:bob-cli-t2.4--1][6] | Confirm the existing task for the clean-base json-outputs word-budget overage before recording the phase follow-up | 1 |
| read-by | [agent:bob-cli-t2.land][7] | Check notes on json-outputs overage task | 2 |
| read-by | [agent:bob-cli-wa.2.1.land][8] | Need the +1 evidence to judge whether configuration.md is covered | 2 |
| read-by | [agent:bob-cli-wc.8.3--1][9] | Confirm the known docs word-budget exception referenced by this phase plan | 1 |
| read-by | [agent:bob-cli-wc.8.5.land][10] | Confirm prior root landing outcome still stands | 1 |
| read-by | [agent:bob-cli-x2.4][11] | Confirm it tracks the pre-existing docs reference word-budget failures | 1 |
| read-by | [agent:bob-cli-x2.land][12] | Check whether s2 covers the reference word-budget follow-ups from bob-cli-x2 phases | 1 |
| read-by | [agent:bob-cli-xs.land][13] | Check json-outputs budget duplicate | 1 |
| read-by | [agent:bob-cli-y6.land][14] | Need the candidate report for y6.6 #1 json-outputs budget follow-up | 1 |
| read-by | [agent:bob-cli-y7.land][15] | Need the candidate report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1lr.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s0.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.4.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wa.2.1.land.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.3.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.4/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.land/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md

<!-- sase:referenced-by:end -->

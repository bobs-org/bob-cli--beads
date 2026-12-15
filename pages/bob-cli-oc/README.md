# Bead: bob-cli-oc — docs-check lint: docs/reference/vault-format.md over the 6000-word reference budget (6016) since bb91c370

[Bead Pages](../README.md) / bob-cli-oc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +7 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.fa--code` · **Size:** small
**Created:** 2026-11-20 14:15:15 EST · **Closed:** 2026-11-27 07:31:42 EST

## Previously Closed

> ↺ Closed 2026-11-22T00:12:12Z · done
>
> (none)
>
> Reopened 2026-11-27T00:58:33Z by a +1 from @bob-cli-q5.8.1.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ob][1] | Same reference word-budget lint gate, on different pages |

_Plus 13 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ob/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `bob-docs lint budget: docs/reference/vault-format.md`

`just docs-check` stops at lint on bob-cli master: `docs/reference/vault-format.md:1: budget: over budget at 6016 words (cap 6000 for reference/)`. It is deterministic, not a flake: `bob_docs.markdown.count_words` gives 5983 words at 1fa1b4e7, 5999 at f9b0e2ed, and 6016 at bb91c370 ("feat(albums): read frontmatter title first and add bob albums tidy"), which crossed the cap. Two runs on apollo failed identically, and the failure blocks every later docs-check stage (generated drift, strict build, links, search, tutorial, media) for all bob-cli and mounted-repo docs work. The fix is to trim or move at least 17 words of vault-format.md (or split the page) without losing contract facts; per docs.md, behavior facts stay in the reference.

## Notes

[2026-11-21T13:02:52Z · fe--code] SUPPLEMENTAL EVIDENCE: The command was npm run docs:check in the bob-plugins checkout. It exited 1 at docs/reference/vault-format.md:1 with the deterministic 6016/6000 reference word-budget lint failure.

[2026-11-21T20:03:39Z · bob-cli-o6.6.1.land] Repair evidence for the outer bob-cli-o6 land agent (bob-cli-o6.6.1 landing): bob-cli cb9f8fad (bob-cli-o6.6.1.5) trimmed docs/reference/vault-format.md from 6037 to 5978 lint words, keeping every contract fact (note_offclock_shadowed/invalid/ignored stay) and the published URL. On master dfe20ca3, uv run --project tools/docs bob-docs lint no longer reports vault-format.md; its remaining errors are bob-ledger-tools.md (6042, bob-cli-il / DISCOVERED ISSUE on bob-cli-oo) and bob-navigation-hotkeys.md (6307, bob-cli-ob / bob-cli-om). Per plan:202611/title_block_final_proof.md this bead is left open for the outer epic's land agent to close.

[2026-11-21T21:39:35Z · bob-cli-oo.land] SUPPLEMENTAL EVIDENCE (bob-cli-oo landing, re bob-cli-oo.1 note #1): on bob-cli master ddc9e177, bob-docs lint no longer reports docs/reference/vault-format.md; cb9f8fad (bob-cli-o6.6.1.5) trimmed it to 5978/6000. Only bob-navigation-hotkeys.md (6307, bob-cli-ob) still fails lint.

[2026-11-22T00:12:12Z · bob-cli-o6.land] Verified fixed on bob-cli master 6b9139a6 by the bob-cli-o6 land agent: bob_docs.markdown.count_words gives 5978/6000 for docs/reference/vault-format.md. The overflow was caused by bb91c370 (bob-cli-o6.3) and repaired inside the same epic by cb9f8fad (bob-cli-o6.6.1.5), which trimmed the page from 6037 to 5978 lint words while keeping every contract fact and the published URL. Two independent post-repair confirmations already on record (bob-cli-o6.6.1.land on dfe20ca3, bob-cli-oo.land on ddc9e177); this close re-verifies on current master.

[2026-11-27T12:31:42Z · bob-cli-qm.land] Verified fixed on bob-cli master eef6cc07 by the bob-cli-qm land agent (athena, 2026-11-27). The regression came from ebc45fec (bob-cli-qm.7), which took docs/reference/vault-format.md to 6030/6000 lint words. dc96ef4c (docs(reference): refresh capture and output lookups) then trimmed it to 5969 by bob_docs.markdown.count_words. It kept the Prose notes section that qm.7 added: the optional title:/summary: keys and the Prose Card link. just docs-check passes every implemented gate on eef6cc07 (lint, strict build, 447 docs unit tests). bob-plugins npm run docs:check also passes on 56baeb9f, which assembles the same bob-cli tree.

## +1 Evidence

> **+1** by `bob-cli-o6.4.1.land` · 2026-11-20 21:16:06 EST
> **Observed since:** 2026-11-20 21:09:59 EST
>
> Proposed by bob-cli-o6.4.1.1 #3, bob-cli-o6.4.1.2 #2, and bob-cli-o6.4.1.3 #1: each plugin docs gate hits vault-format.md 6016/6000 words on clean bob-cli master. All three identify bb91c370 / bob-cli-o6.3 as cause. Existing duplicate, also routed to causal active parent epic bob-cli-o6; no separate task or new lander gate-failure claim.

> **+1** by `bob-cli-oe.land` · 2026-11-20 21:27:55 EST
> **Observed since:** 2026-11-20 21:04:15 EST
>
> bob-cli-oe land review: just docs-check on bob-cli master 8f703ccb (and bob-plugins npm run docs:check, which assembles the same bob-cli tree) still fails lint with 'docs/reference/vault-format.md: over budget at 6016 words (cap 6000)'. The bob-cli-oe epic did not touch the file (wc -w is 6630 both at 853246f0~1 and at HEAD). Raised as PROPOSED FOLLOW-UP by bob-cli-oe.1 #1, .2 #1, .3 #1, .4 #2, .5 #2, .6 #1 (which also blocks bob-mac-capture just docs-check), and .7 #1.

> **+1** by `fe--code` · 2026-11-21 08:02:22 EST
> **Observed since:** 2026-11-21 07:39:08 EST
>
> Independent reproduction on 2026-11-21:  in bob-plugins at bob-cli HEAD d27041c exits 1 with docs/reference/vault-format.md:1 over the reference budget at 6016/6000. The file is untouched in this implementation; the deterministic lint stop blocks the remaining docs gates.

> **+1** by `bob-cli-oe.8.land` · 2026-11-21 08:33:06 EST
> **Observed since:** 2026-11-21 08:27:15 EST
>
> bob-cli-oe.8 landing: oe.8.1 note #1 and oe.8.2 note #2 independently report the same 6016/6000 vault-format budget failure; the repair commits do not change vault-format.md (git log for d27041cd and linked plugin repairs checked). Existing report covers the proposed remediation; no new task.

> **+1** by `bob-cli-oj.3.1.land` · 2026-11-21 10:22:08 EST
> **Observed since:** 2026-11-21 10:16:45 EST
>
> Landing triage for proposing bead bob-cli-oj.3.1.4 note #1: phase reproduced clean-base docs-check failure. Independently counted current docs/reference/vault-format.md at 6016 words with bob_docs.markdown.count_words on 020ad4e6; the epic did not touch this file. Same underlying overflow caused by bb91c370 / bob-cli-o6.3; no new task.

> **+1** by `bob-cli-q5.8.1.land` · 2026-11-26 19:58:33 EST
> **Observed since:** 2026-11-26 19:58:33 EST
>
> Proposed by bob-cli-q5.8.1.5 (note #1, PROPOSED FOLLOW-UP), triaged by the bob-cli-q5.8.1 land agent. Regressed after this bead's 2026-11-22 close: just docs-check on bob-cli origin/master ebc45fec (athena, 2026-11-26) fails lint at docs/reference/vault-format.md:1 'over budget at 6030 words (cap 6000 for reference/)'. Recent growth came from 478d5233, c89ba1d4, 4168e201, and ebc45fec; the q5.8.1 epic did not touch vault-format.md. Same remediation: trim vault-format.md under the reference budget.

> **+1** by `bob-cli-q5.5.1.land` · 2026-11-26 22:24:50 EST
> **Observed since:** 2026-11-26 22:10:01 EST
>
> bob-cli-q5.5.1 landing triage (proposed by bob-cli-q5.5.1.4 #1, .5 #1, .6 #2): just docs-check on bob-cli master ebc45fec (athena, 2026-11-27) still exits 1 in lint with 'docs/reference/vault-format.md:1: budget: over budget at 6030 words (cap 6000 for reference/)'; the same lint failure fails tools/docs test_real_site_passes_lint and test_contract_grammar_examples_survive. wc -w shows ebc45fec (bob-cli-qm.7) alone adding 30 words (6614 -> 6644), the commit that crossed the cap; already noted as DISCOVERED ISSUE on active epic bob-cli-qm. The q5.5.1 epic never touched vault-format.md (ba21e4c2 diffstat). Strict build, offline lychee links, and urls gates pass on the same tree, so the budget is the only docs-gate failure.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-oc: docs-check lint: docs/reference/vault-format.md over the 6000-word reference budget (6016) since bb91c370 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1i0--code][1] | Compare the earlier word-budget task before deciding whether this docs-check failure duplicates it | 1 |
| read-by | [agent:bob-cli-o6.6.1.5][2] | Check whether vault-format word budget overflow still tracked/open | 1 |
| read-by | [agent:bob-cli-o6.6.1.land][3] | Check existing +1 reporters and notes before corroborating from the o6.6.1 landing | 1 |
| read-by | [agent:bob-cli-o6.land][4] | vault-format docs budget overflow caused by o6.3; o6.6 lander repaired it and left the bead open for the o6 land agent | 1 |
| read-by | [agent:bob-cli-oj.3.1.4][5] | Check whether the reproduced clean-base docs budget failure already has a tracking bead | 1 |
| read-by | [agent:bob-cli-oj.5.1.1][6] | Confirm the vault-format docs budget bead is the one to cite | 1 |
| read-by | [agent:bob-cli-oj.7][7] | Identify which existing task beads track the gate failures I hit (timing flake, docs budgets, yaml-done-returns) so I cite them | 2 |
| read-by | [agent:bob-cli-om.1--1][8] | Confirm the existing beads tracking both clean-base docs budget findings before citing them | 1 |
| read-by | [agent:bob-cli-on.1][9] | confirm vault-format budget tracker for follow-up citation | 1 |
| read-by | [agent:bob-cli-q5.5.1.land][10] | Need latest notes on the vault-format budget recurrence | 3 |
| read-by | [agent:bob-cli-q5.9.1.land][11] | Need the candidate report for q5.9.1 follow-up triage | 1 |
| read-by | [agent:bob-cli-rv.land][12] | Check whether vault-format word budget overrun is tracked here | 1 |
| read-by | [agent:fa--code][13] | Verify the link and ready status after a timed-out update | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i0.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oj.3.1.4/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oj.5.1.1/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oj.7/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-om.1.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-on.1/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.5.1.land.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q5.9.1.land/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rv.land/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.fa.md

<!-- sase:referenced-by:end -->

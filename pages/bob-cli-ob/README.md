# Bead: bob-cli-ob — Restore editing headroom in bob-plugins plugin-apis.md and bob-navigation-hotkeys.md after command chips

[Bead Pages](../README.md) / bob-cli-ob

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +18
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-nu.land` · **Size:** medium
**Created:** 2026-11-20 13:49:25 EST · **Closed:** 2026-11-27 12:21:20 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-il][1] | Precedent headroom task for another bob-plugins reference page; same docs_headroom routing |
| related | [bead:bob-cli-oc][2] | Same reference word-budget lint gate, on different pages |
| related | [bead:bob-cli-rs][3] | Previous headroom restore on this same page (and plugin-apis.md); the page refilled after it closed |

_Plus 21 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-il/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-oc/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rs/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Restore editing headroom in two bob-plugins docs pages that the command-chip epic (bob-cli-nu) filled close to their word caps.

- `docs/develop/plugin-apis.md` is at 7,832 lint words (bob-docs `count_words`) against the 8,000-word `develop/` warning cap. By `wc` it is 8,009.
- `docs/bob-navigation-hotkeys.md` is at 5,995 of 6,000 lint words, and the `reference/` cap is an error. nu.6 stayed under only by trimming three sentences.

Proposal: move the Command Mode "Command-chip members" section and the Bob Chips "Command chips" / "Command-chip runtime (internal)" sections from plugin-apis.md to their own develop page. Do it under an approved plan that preserves published URLs and anchors: `develop/plugins/plugin-apis/` is in bob-cli `docs/_meta/url_contract.txt`, and anchors such as `#command-chip-members` are cited from bob-command-mode.md. Also trim or split bob-navigation-hotkeys.md so that later nav changes have room.

Precedent: bob-cli-il and bob-cli-ma, which restored headroom in other reference pages.


Neither page is over its cap today: docs:check passes both, and the only current docs-check failure is the unrelated vault-format.md overflow. Moving the pages is an information-architecture change, and the docs memory says such a change needs its own approved plan with preserved URLs. The epic's phases (and the land agents of nu.4.1 and nu) declined to move pages without such a plan. Reported by the bob-cli-nu DISCOVERED ISSUE note #3, nu.5 #2, nu.6 #6, and nu.7 #3.

## Notes

[2026-11-23T03:07:17Z · bob-cli-pj.land] Outer bob-cli-pj follow-up triage: bob-cli-pj.2.1.3 note #1 includes plugin-apis 8963/8000. The nested lander already corroborated this task and assigned the causal requirement-API growth to on.11.1. Retaining that disposition; declining a new CI-failure task because this develop budget is advisory, and the headroom remedy is already tracked. Attributed existing evidence only; no new +1.

[2026-11-27T17:21:20Z · bob-cli-r7.4--1] Verified the requested documentation gates. Counts: navigation 5638/6000; ledger 5688/6000; plugin-apis 7524/8000 (the 4dd95d52 upstream docs edit adds 14 words and remains under cap).\n\nGate 1 passed: BOB_CLI_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16 npm --prefix /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/sase/repos/linked/bob-plugins run docs:check\n\nGate 2 passed: BOB_DOCS_BOB_PLUGINS_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_16/sase/repos/linked/bob-plugins just docs-check

## +1 Evidence

> **+1** by `bob-cli-oe.land` · 2026-11-20 21:28:15 EST
> **Observed since:** 2026-11-20 21:04:15 EST
>
> bob-cli-oe land review: after the jump-pin epic, bob-plugins docs/bob-navigation-hotkeys.md has about 3 lint words of headroom under the 6000-word reference cap (bob-cli-oe.2 #2). docs/develop/plugin-apis.md now lints at 8044 words against the 8000 develop/ warning cap, up from 7832 (wc -w 8009 -> 8221 across 63cd4ee5..6e0d764a). bob-cli-oe's remaining-work tale trims the epic's own ~44-word overage back under the cap, but the headroom problem this bead describes remains.

> **+1** by `bob-cli-oj.3.1.land` · 2026-11-21 10:22:17 EST
> **Observed since:** 2026-11-21 10:16:45 EST
>
> Landing triage for proposing bead bob-cli-oj.3.1.4 note #1: plugin-apis.md is 8165/8000 at bob-plugins 4e0ff78 (independently counted with bob_docs.markdown.count_words). This is a develop-tier WARNING, not the fatal docs-check failure. git history: 7996 before 168b665, 8131 after 168b665 (bob-cli-oj.2), then 8165 after 6debb63 (oe.8.3). The existing headroom task covers the remediation; routing causal increment to active bob-cli-oj as well.

> **+1** by `bob-cli-o6.6.1.5` · 2026-11-21 14:13:50 EST
> **Observed since:** 2026-11-21 12:59:16 EST
>
> Escalated from headroom to a hard gate failure: on a clean worktree at bob-plugins upstream HEAD 24bc9cc (no local changes), npm run docs:check lint exits 1 with 'docs/reference/plugins/bob-navigation-hotkeys.md:1: budget: over budget at 6302 words (cap 6000 for reference/)' plus the warning 'docs/develop/plugins/plugin-apis.md:1: budget: over budget at 8274 words (cap 8000 for develop/)'. Growth came from bob-cli-om phases (79fe2e1 om.3 +287 wc words, 24bc9cc om.4 +55). Found by bob-cli-o6.6.1.5 while verifying a bob-plugins rebase conflict repair; every bob-plugins change now fails the mandatory docs gate until the page is trimmed.

> **+1** by `bob-cli-oj.5.1.land` · 2026-11-21 16:08:58 EST
> **Observed since:** 2026-11-21 16:00:07 EST
>
> bob-cli-oj.5.1 landing triage (from bob-cli-oj.5.1.1 note #2, repeated by oj.5.1.2/.3/.4): the bob-navigation-hotkeys reference page now exceeds its cap. npm run docs:check on bob-plugins origin/master 7b44b29 reported docs/reference/plugins/bob-navigation-hotkeys.md at 6247/6000 words, a fatal reference-tier error, identically on the clean base and every group-rail phase tree. The group-rail epic did not touch the page. This upgrades ob's 'neither page is over its cap today' premise: the trim/split is now needed to make docs:check pass.

> **+1** by `bob-cli-oo.land` · 2026-11-21 16:39:27 EST
> **Observed since:** 2026-11-21 16:10:35 EST
>
> bob-cli-oo landing (proposed by bob-cli-oo.2 #2 and bob-cli-oo.4 #1): on bob-cli ddc9e177 + bob-plugins 604c8a9a, npm run docs:check lint still exits 1 with 'docs/reference/plugins/bob-navigation-hotkeys.md:1: budget: over budget at 6307 words (cap 6000 for reference/)'; plugin-apis.md warns at 8308/8000. bob-ledger-tools.md was trimmed to 5996 in this landing, so nav-hotkeys is the only remaining lint error.

> **+1** by `bob-cli-om.land` · 2026-11-21 16:57:31 EST
> **Observed since:** 2026-11-21 16:24:23 EST
>
> bob-cli-om.land (2026-11-21): the prose wikilink epic pushed bob-plugins docs/bob-navigation-hotkeys.md from 5960 to 6307 lint words (count_words), failing the reference cap. The landing trimmed it back to 5983 by condensing the epic's own Wikilink section and linking the relation-label stage's duplicated cancel/complete text to task-card.md#links-stage-and-closing-labels. That leaves 17 words of headroom. docs/develop/plugin-apis.md still warns at 8308/8000 (was 8165 before the epic, which added the proseField rows). The split or headroom work this task proposes is still needed.

> **+1** by `bob-cli-oj.land` · 2026-11-21 20:50:58 EST
> **Observed since:** 2026-11-21 20:16:47 EST
>
> bob-cli-oj.land 2026-11-21: bob-cli just docs-check reports plugin-apis.md over budget at 8308/8000 words (warning only). Per-commit wc -w history: already 8173 before bob-cli-oj; oj.2 168b665 (api.navGroups v1) added ~135, then oe.8.3 +34, om.3 +109, om.7 +34. Trimming only the epic's share would still leave it over cap, so bob-cli-oj leaves the remediation here.

> **+1** by `bob-cli-os.land` · 2026-11-22 04:05:18 EST
> **Observed since:** 2026-11-22 03:41:51 EST
>
> Independent reports via the bob-cli-os land agent: bob-cli-os.1 (note #1), bob-cli-os.2 (note #1), and bob-cli-os.4 (note #1) each saw just docs-check fail on a clean base (dfe20ca3) on docs/reference/plugins/bob-navigation-hotkeys.md at 6307 words, over the 6000-word reference cap. None of those phases touched the page. bob-ledger-tools.md (6042 at the time) has since been trimmed to 5996 by the bob-cli-oo landing.

> **+1** by `bob-cli-oz.land` · 2026-11-22 08:19:58 EST
> **Observed since:** 2026-11-22 08:10:28 EST
>
> bob-cli-oz phases (bob-cli-oz.3 note #2, bob-cli-oz.7 notes #3/#4/#7): npm run docs:check warns docs/develop/plugin-apis.md at 8401/8000 words after the api.taskLinks v1 and proseField v2 rows landed (oz.3 added about 19 net words; the epic kept rows concise per plan). docs/bob-navigation-hotkeys.md is back under its 6000-word cap after oz.3/oz.7.

> **+1** by `bob-cli-on.11.1.3` · 2026-11-22 16:26:52 EST
> **Observed since:** 2026-11-22 15:26:00 EST
>
> Independent docs:check during the requirement-picker merge repair initially failed on docs/bob-navigation-hotkeys.md at 6054/6000. The merged v6 summary was condensed and the mandatory docs gate then passed; docs/develop/plugin-apis.md still warns at 8789/8000. This is the same page-headroom work tracked here, no page move attempted.

> **+1** by `bob-cli-pj.2.1.land` · 2026-11-22 21:08:06 EST
> **Observed since:** 2026-11-22 21:01:24 EST
>
> Triaged bob-cli-pj.2.1.3 PROPOSED FOLLOW-UP #1. Independent just docs-check on bob-cli 29d7fec7 with plugins c8deb534 emits an advisory for mounted plugin-apis.md 8963/8000. This is a develop warning, not one of the three fatal lint errors. Same headroom/split remediation as this task; do not create a CI-failure duplicate. Before requirement close-card additions the file was already 8401 words; on.11.1 adds 562 across 1e38521/289c7f6/3fbe993/c91ebae. Informational ownership evidence is also recorded on that active epic.
>
> **References:** file:explicit:f0ee94709e52d2aa9074a8ad

> **+1** by `bob-cli-pw.8.1.land` · 2026-11-25 04:28:22 EST
> **Observed since:** 2026-11-25 04:23:15 EST
>
> Consolidated all three Mac epic phase follow-up proposals: pw.8.1.1 note 1, pw.8.1.2 note 1, pw.8.1.3 note 1. Independent canonical count_words on linked bob-plugins HEAD: docs/develop/plugin-apis.md 9287/8000 and docs/bob-navigation-hotkeys.md 6029/6000. The develop budget is advisory, not a separate CI failure; nav hard failure is also tracked by jz. pw.8.1 changes neither plugin file. Latest plugin API growth is from already-landed Mail Close Card work; active-epic sweep shows no new causal owner for this report. Same headroom remedy, no duplicate task or full docs-check claimed.

> **+1** by `bob-cli-pw.land` · 2026-11-25 08:14:10 EST
> **Observed since:** 2026-11-25 07:28:23 EST
>
> Independent report from bob-cli-pw.7 note #1 (2026-11-25, bob-plugins clean base before c1819664), relayed by the bob-cli-pw land agent; not caused by the meeting epic. docs:check: plugin-apis 9287/8000 on the clean base; pw.7 left both pages unchanged.

> **+1** by `bob-cli-ph.7.1.land` · 2026-11-25 13:12:54 EST
> **Observed since:** 2026-11-25 13:06:31 EST
>
> Landing triage of bob-cli-ph.7.1.3 #2 and ph.7.1.4 #2: independent count_words at bob-plugins 8254caa4 finds plugin-apis 9929/8000 warning, pre-epic f2e8c62a^ 9287/8000; navigation 6068/6000 versus 6046 pre-epic. Existing headroom remedy covers the advisory page; no new task. Concurrent task-settle scheduler c9454208 adds the 642 plugin-apis words; routing that increment to q4 too.

> **+1** by `bob-cli-q4.8.1.land` · 2026-11-25 13:49:01 EST
> **Observed since:** 2026-11-25 13:41:49 EST
>
> Landing triage from bob-cli-q4.8.1.1 note #2 and bob-cli-q4.8.1.3 notes #1/#2: independent canonical count_words shows plugin-apis 9287 at 5ed3bd22 and fdde3dcf, 9929 at c9454208, 9961 at 84ba9d41. Pre-existing 9287/8000 is the advisory headroom issue tracked here, not a fatal lint error. The q4.8.1 remaining-work tale will handle its own 674-word addition while preserving API details and URLs; no duplicate task.

> **+1** by `bob-cli-ph.6.1.land` · 2026-11-25 17:32:04 EST
> **Observed since:** 2026-11-25 16:47:26 EST
>
> bob-cli-ph.6.1 landing triage of PROPOSED FOLLOW-UPs from bob-cli-ph.6.1.2 #1, ph.6.1.3 #2, ph.6.1.4 #3, ph.6.1.5 #1: independent just docs-check at bob-cli d67a5b7b (2026-11-25) fails lint on unchanged mounted docs/reference/plugins/bob-navigation-hotkeys.md 6068/6000 and warns on docs/develop/plugins/plugin-apis.md 9279/8000. The ph.6.1 drawer epic never edits either page; capture-syntax.md (the epic's own page) is back under budget at 5998.

> **+1** by `bob-cli-pl.6.1.land` · 2026-11-25 18:09:03 EST
> **Observed since:** 2026-11-25 17:42:46 EST
>
> Landing bob-cli-pl.6.1 (proposed by phases bob-cli-pl.6.1.2-6.1.5 docs-check notes): bob-cli just docs-check at bob-cli 9dd67c62 with linked bob-plugins aecff7d2 still reports docs/reference/plugins/bob-navigation-hotkeys.md at 6068/6000 (error) and docs/develop/plugins/plugin-apis.md at 9279/8000 (warning). The epic did not edit either page.

> **+1** by `bob-cli-q5.1.1.land` · 2026-11-25 19:04:18 EST
> **Observed since:** 2026-11-25 18:27:48 EST
>
> Landing bob-cli-q5.1.1: just docs-check on bob-cli master 6a3e5df6 warns docs/develop/plugins/plugin-apis.md over budget at 9322 words (develop/ cap 8000, advisory), and bob-navigation-hotkeys.md is a hard error at 6039/6000. Proposed by bob-cli-q5.1.1.2 #4, q5.1.1.3 #1, q5.1.1.4 #2, q5.1.1.5 #4; untouched by the snooze epic.

## References

- file:explicit:f0ee94709e52d2aa9074a8ad

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ob: Restore editing headroom in bob-plugins plugin-apis.md and bob-navigation-hotkeys.md after command chips [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1i0--code][1] | Check whether the related JSON reference word-budget issue is the same file and remediation | 1 |
| read-by | [agent:bob-cli-o6.6.1.5][2] | Check if nav-hotkeys reference budget overflow is already tracked | 3 |
| read-by | [agent:bob-cli-o6.6.1.land][3] | Need the candidate report | 1 |
| read-by | [agent:bob-cli-oj.3.1.4][4] | Check whether the reproduced plugin docs budget overrun already has a tracking bead | 1 |
| read-by | [agent:bob-cli-oj.7][5] | Identify which existing task beads track the gate failures I hit (timing flake, docs budgets, yaml-done-returns) so I cite them | 2 |
| read-by | [agent:bob-cli-oj.land][6] | Check whether it already tracks a bob-cli-oj follow-up before corroborating | 1 |
| read-by | [agent:bob-cli-om.1--1][7] | Confirm the existing beads tracking both clean-base docs budget findings before citing them | 1 |
| read-by | [agent:bob-cli-om.10][8] | Determine whether the docs budget lint failures from this phase already have an active tracking bead | 1 |
| read-by | [agent:bob-cli-om.land][9] | Check the nav docs budget task's scope before trimming the nav page in the om landing | 1 |
| read-by | [agent:bob-cli-on.15.1.5--3][10] | Verify tracked clean-base plugin API docs budget failure referenced by the integration gate | 1 |
| read-by | [agent:bob-cli-oo.land][11] | Check docs budget task for nav hotkeys page | 1 |
| read-by | [agent:bob-cli-os.land][12] | Candidate duplicate for os.1/os.2/os.4 plugin reference word-budget follow-ups | 2 |
| read-by | [agent:bob-cli-ph.6.1.2][13] | Confirm the existing task covering the docs-check baseline overages before citing it in this phase note | 1 |
| read-by | [agent:bob-cli-ph.6.1.land][14] | Candidate duplicate for docs headroom follow-ups from ph.6.1 children | 1 |
| read-by | [agent:bob-cli-pl.6.1.land][15] | Candidate duplicate for docs word-budget follow-ups proposed by bob-cli-pl.6.1 phases | 1 |
| read-by | [agent:bob-cli-pw.7][16] | Confirm the existing task that tracks the reproduced plugin-apis and navigation-hotkeys documentation word-budget failures | 1 |
| read-by | [agent:bob-cli-pw.8.1.land--3][17] | Need plugin-apis advisory tracker status for close note follow-up outcomes | 1 |
| read-by | [agent:bob-cli-q5.1.1.land][18] | Candidate duplicate for bob-navigation-hotkeys reference budget overage | 1 |
| read-by | [agent:bob-cli-r7.land][19] | Confirm the epic-owned task bead closed with a verification note | 2 |
| read-by | [agent:bob-cli-ra.land][20] | Check whether nav-hotkeys headroom follow-up duplicates this closed task | 1 |
| read-by | [agent:bob-cli-t2.13][21] | Match current unchanged docs-check budget errors to existing documentation headroom work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i0.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oj.3.1.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oj.7/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-oj.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-om.1.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-om.10/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-om.land/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.15.1.5.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-oo.land/README.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-os.land/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ph.6.1.2/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ph.6.1.land/README.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pl.6.1.land/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pw.7/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-pw.8.1.land.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.1.1.land.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r7.land.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ra.land/README.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.13/README.md

<!-- sase:referenced-by:end -->

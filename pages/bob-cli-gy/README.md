# Bead: bob-cli-gy — Committing vault edits with /sase\_git\_commit (as ~/bob/AGENTS.md instructs) leaks SASE plan archives into ~/bob/sdd/plans/

[Bead Pages](../README.md) / bob-cli-gy

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-gr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md) · **Size:** large
**Created:** 2026-11-03 22:27:48 EST

## Description

\## Bug

- **Location:** `~/bob/AGENTS.md commit instruction; SASE plan-archive step of /sase_git_commit (sase stitch create) when run from ~/bob`

`~/bob/AGENTS.md` tells agents to commit vault edits with `/sase_git_commit`. Phases bob-cli-gr.1 (W43) and bob-cli-gr.2 (W42) did that from `~/bob`, and each commit added that phase's tale-plan archive to the vault: `ec8ae84c5` and `7d84dcb46` ("docs(periods): draft 2026-W4x review") created `sdd/plans/202611/w43_weekly_review.md` and `w42_weekly_review.md`. Vault sync then updated both (`326abcfb4`, `cd2e540c1`). In W42, sync had already committed the actual note (`ead3ef9d8`), so the manual commit held only the plan archive. The canonical copies live in the bob-cli--plans repo (`202611/w4x_weekly_review.md`). The vault copies were stale duplicates without the `parent` frontmatter the vault requires. The bob-cli-gr land agent deleted them (vault-sync commit `6fb387ad5`).

Probable mechanism, unconfirmed: `~/bob` contains a legacy, gitignored `sdd/beads/` store from June 2026, so SASE may resolve `~/bob/sdd/plans` as the plans dir when it commits from the vault. Decide where to fix it: make SASE never archive plans into a repo that isn't the plan's home; have the vault ignore `sdd/plans/`; and/or have `~/bob/AGENTS.md` defer to vault auto-sync, which committed 15 of the 17 Review notes within seconds.


Any agent that edits the vault adds non-note files, without the required parent frontmatter, to Bryan's synced vault. Bryan's Obsidian graph and search fill with agent plan documents.

## Notes

[2026-11-06T00:56:57Z · bob-cli-h8.land] bob-cli-h8 land agent: the vault-side mitigation is verified. ~/bob/AGENTS.md says vault-sync commits and forbids /sase_git_commit. ~/bob/.gitignore:136 has an anchored /sdd/ that wins ('git check-ignore -v sdd/plans/202611/x.md' -> .gitignore:136:/sdd/), and 'git ls-files sdd' is empty. The SASE-side root cause (bob-cli-h8.4 note #1: SASE must never archive a plan into a repo that is not that plan's home; likely trigger is the legacy gitignored ~/bob/sdd/beads store) still needs a sase-project bead. A bob-cli agent cannot create one: 'sase bead create' has no project flag, and the active project resolves to bob-cli even from the opened sase checkout. So gy stays open as the tracker until Bryan or a sase-project agent files it.

[2026-11-17T16:12:21Z · 1dh] 2026-11-17 triage: the vault side is already mitigated; the sase-side root cause still has no sase bead.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gy: Committing vault edits with /sase_git_commit (as ~/bob/AGENTS.md instructs) leaks SASE plan archives into ~/bob/sdd/plans/ [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1bf][1] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:bob-cli-gr.land][2] | Check links and status after creation | 1 |
| read-by | [agent:bob-cli-h8.land][3] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:research.3b.cdx][4] | Check high-cost workflow failures and data integrity alternatives before final ranking | 1 |
| read-by | [agent:research.3b.cld][5] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.3b.final][6] | Verify current state, notes, and policy questions of top candidate beads for the consolidated ranking | 1 |
| read-by | [agent:research.3b.grk][7] | Rank high-impact ready task beads and check overlap with live epics | 1 |
| read-by | [agent:research.6i.grk][8] | Verify next-tier product-bug beads for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-mg — Period closing balance for WF Checking on period notes

[Bead Pages](../README.md) / bob-cli-mg

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.50.linker.w0` · **Assignee:** `bob-cli-mg.land`
**Created:** 2026-11-16 15:40:33 EST · **Closed:** 2026-11-16 21:42:03 EST
**Plan:** [202611/wf\_checking\_period\_close.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/wf_checking_period_close.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/wf_checking_period_close.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/wf_checking_period_close.md

<!-- sase:links:end -->

## Description

Every week, quarter, ISO-year, and all-time note shows the checking account's exact posted balance at the end of that period (or, honestly labeled, as of the last imported day). bob computes the balance live from bank evidence, and it is never written into notes. Daily notes stay untouched.

## Notes

[2026-11-17T00:29:17Z · bob-cli-mg.land] LANDING AUDIT / FOLLOW-UP TRIAGE: Read this epic (it had no prior notes) and every note on bob-cli-mg.1-.4. Reviewed approved plan plan:202611/wf_checking_period_close.md, its audited research artifact, actual resolver/report/check/output code, plugin decode/model/paint/host/CSS, tests, and commits e49dbd46, 7b26a707, 3f478691, a57fdba0 plus bob-plugins 1795245. The memory source changes were restricted to the two accepted glossary strands plus generated files; the declined decision record was not created. The glossary paragraph and Stats Strip link still omit explicit period-only/never-daily and other approved qualifiers, so complete them under the existing yes decisions.

Remaining epic-caused defects reproduced with SYNTHETIC data against the installed CLI: (1) a Nov 13 same-day OFX snapshot at 10,000 cents, followed by a Nov 16 import through Nov 15 at 9,000 cents with a -1,000-cent Nov 13 posting, incorrectly yields settled Nov 12=11,000, settled Nov 13=10,000, and unverified Nov 14. Correct closes are 10,000/9,000/9,000; fill_anchors only ignores superseded provisional observations at the same as-of date, retaining cross-date provisional anchors in arithmetic and cross-checks. (2) build_balances returns target:null when bank/2026-11.md exists without the as-of day heading; it must fall back to that note's first line. Both are remaining epic work, not independent tasks.

Integration: fetched origin; CLI was current at a57fdba0, with unrelated clipboard-video commit ff563ebd since the first epic implementation. Reviewed concurrent plugin album arrangement/card, Setup-header, emoji, category and video commits; the fragment build includes them and no report-contract conflict was identified. npm run build:check passes; 61 focused bank-period/decode tests pass. The phase .3 deployment deferral remains real: clean-tree bob plugins sync --no-pull -p bob-ledger-tools --dry-run refuses a protected uncommitted build based on 866bb77 stamped 2026-11-16T23:34:42Z; no reachable commit proves those exact bytes. A running agent remains in that deployment workspace. No force was attempted. The repair tale must resolve deployment under the repo rules, install the corrected CLI, and finish this epic's landing itself.

Follow-up triage: no PROPOSED FOLLOW-UP entries exist in any child note, and no distinct independent follow-up was established, so no new task or duplicate corroboration was warranted. The rejected memory decision stays rejected and is not re-filed. The .3 note's historical npm environment failures were not independently reproduced; focused relevant tests and the build pass, so no speculative infrastructure task was created. No --epic-symbol entries were returned for bob-cli-mg, and the CLI has no symvision recipe. There is no parent_bead. Epic remains open pending the repair tale, just check, deployment, normal close, and linked-plan status update. No just check-full was run.

[2026-11-17T01:58:31Z · bob-cli-mj.land] DISCOVERED ISSUE: just docs-check fails on generated drift 'out of date: docs/reference/glossary.md (run just docs-gen)' at bob-cli master 74834270. Cause: a57fdba0 (bob-cli-mg.4, docs(memory): add bank closing glossary) added glossary/bank-closing.md and a Stats Strip line without regenerating docs. Running bob-docs gen adds exactly the '### Bank Closing {#bank-closing}' section and the Stats Strip 'Bank Period Charts header can also show that period's Bank Closing balance' line (11 insertions, no other drift). Proposed as a follow-up by bob-cli-mj.5 and bob-cli-mj.6, and reproduced by bob-cli-mj.land. Left to this epic's landing so it regenerates after its planned glossary qualifier edits.

[2026-11-17T02:42:03Z · bob-cli-mg.land--2] All four phases complete: .1 resolver/check findings; .2 balances[] report, human line, docs, and installed CLI balances[] contract; .3 plugin balance header; .4 glossary decisions. Memory accepted glossary:bank-closing and glossary:stats-strip; declined decisions:period-closes-are-drawn-posted-balances. Landing repairs now ignore superseded provisional anchors across dates and fall back to the month note first line when the target day heading is absent. Integrated attachment/capture commit 74834270. Ran just docs-gen; just docs-check passed (447 passed, 1 skipped); integrated just check exited 0, triage pass, KNOWN 0/FLAKY 0. Plugin npm run build:check and 61 focused bank tests passed. Gate f5589f1b-8f94-4f54-9d13-be84ef3223fe authorized overwrite of the protected deployed bundle; the previous bundle was backed up. Obsidian smoke was unavailable because /snap/bin/obsidian and xvfb-run are missing; post-sync command exited 2. Follow-up triage found no independent tasks; bob-cli-mj.5/.6 glossary drift was caused by this epic and is fixed. just symvision was unavailable.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-mg.1](bob-cli-mg.1.md) | Historical balance resolver and check findings | ✓ closed | medium | 2026-11-16 | 1 | 1 |
| [bob-cli-mg.2](bob-cli-mg.2.md) | balances\[\] in bob bank report, human line, and docs | ✓ closed | small | 2026-11-16 | 1 | 1 |
| [bob-cli-mg.3](bob-cli-mg.3.md) | Bank Charts header balance readout in bob-ledger-tools | ✓ closed | medium | 2026-11-16 | 1 | 2 |
| [bob-cli-mg.4](bob-cli-mg.4.md) | Bank Closing vocabulary and decision record | ✓ closed | small | 2026-11-16 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-mg: Period closing balance for WF Checking on period notes [closed]"]
    n1["bob-cli-mg.1: Historical balance resolver and check findings [closed]"]
    n2["bob-cli-mg.2: balances[] in bob bank report, human line, and docs [closed]"]
    n3["bob-cli-mg.3: Bank Charts header balance readout in bob-ledger-tools [closed]"]
    n4["bob-cli-mg.4: Bank Closing vocabulary and decision record [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-mg.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-mg.1/README.md) | [bob-cli-mg.1](bob-cli-mg.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-mg.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-mg.2/README.md) | [bob-cli-mg.2](bob-cli-mg.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-mg.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-mg.3/README.md) | [bob-cli-mg.3](bob-cli-mg.3.md) | 2 |
| [bbugyi200.apollo.bob-cli-mg.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-mg.4/README.md) | [bob-cli-mg.4](bob-cli-mg.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e49dbd4`](https://github.com/bobs-org/bob-cli/commit/e49dbd465daac7888ff45eb00e2f4e00c1beed6e) | feat(bank): add historical posted-balance resolver and check findings | [bob-cli-mg.1](bob-cli-mg.1.md) | 2026-11-16 16:34:25 EST |
| bob-cli | [`7b26a70`](https://github.com/bobs-org/bob-cli/commit/7b26a707d955c87a48609b92d52cac9f7012b276) | feat(bank): report period closing balances in bank report | [bob-cli-mg.2](bob-cli-mg.2.md) | 2026-11-16 17:37:43 EST |
| bob-cli | [`3f47869`](https://github.com/bobs-org/bob-cli/commit/3f4786912cb40ca87e7ae231f085b05a65652a13) | docs(bank): document bank period balance readout | [bob-cli-mg.3](bob-cli-mg.3.md) | 2026-11-16 19:07:26 EST |
| bob-plugins | [`bob-plugins@1795245`](https://github.com/bobs-org/bob-plugins/commit/17952459960b28f6c49638766803a08ff0ac586a) | feat(ledger-tools): add bank period balance readout model, decode, paint, previews and tests | [bob-cli-mg.3](bob-cli-mg.3.md) | 2026-11-16 19:08:01 EST |
| bob-cli | [`a57fdba`](https://github.com/bobs-org/bob-cli/commit/a57fdba0b4b70c005ffb408739e4069f85681c37) | docs(memory): add bank closing glossary | [bob-cli-mg.4](bob-cli-mg.4.md) | 2026-11-16 19:15:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-mg.1][1] | Need the parent epic scope, notes, and whether earlier work landed | 1 |
| read-by | [agent:bob-cli-mg.land--2][2] | Confirm closed status and parent link after the approved epic closeout. | 2 |
| read-by | [agent:bob-cli-mj.land][3] | Check whether the bank epic that caused glossary drift is still active | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mg.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-mg.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mj.land/README.md

<!-- sase:referenced-by:end -->

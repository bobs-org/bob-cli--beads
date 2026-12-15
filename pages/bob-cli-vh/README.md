# Bead: bob-cli-vh — Property editor write-safety test fails: rename leaves a parked YAML excursion

[Bead Pages](../README.md) / bob-cli-vh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-v5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-v5.land.md) · **Size:** small
**Created:** 2026-12-06 22:03:29 EST

## Description

Repo: bob-plugins (linked), master ee433e98. Proposed by the bob-cli-v5 land agent while re-running the full plugin unit suite; not caused by bob-cli-v5.

- Node: `scripts/test-ledger-tools-property-editor-write-safety.cjs` › "rename and delete close the open modal and clear dead Done buttons" (line 620). Assertion at line 648: `plugin.albumYamlExcursions.size` is 1, expected 0 ("the dead Done button is removed").
- Bisected: at 5b22721e~1 the file passes 17/17; at 5b22721e ("fix(ledger-tools): verify YAML excursion restore, park on navigate, warn on derived edits", stitch by agent 1kr, no bead) it fails 16/17. Still failing on master ee433e98.
- Likely root cause: 5b22721e taught `242e-plugin-album-yaml-excursion.js` to *park* an excursion record when its leaf navigates away (`record.parked = true`) instead of deleting it. A vault rename of the excursion's leaf file now parks (or keeps) the record instead of removing it and its dead Done button, so the map keeps one entry. Decide whether rename/delete should still drop the record (restore the delete path for rename/delete events) or whether the test should assert the new parked semantics, then fix the code or the test accordingly.
- Verify with `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-property-editor-write-safety.cjs` and `npm run build:check`, then `bob plugins sync` if `src/` changes.

---

\## CI failure

- **Node:** `scripts/test-ledger-tools-property-editor-write-safety.cjs::rename and delete close the open modal and clear dead Done buttons`

Deterministic: fails 3/3 runs on master and passes on 5b22721e~1 vs fails on 5b22721e in isolated single-file runs (no timing or load dependence; a pure Map-size assertion).

## Notes

[2026-12-13T01:17:11Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9 (close_stale_beads = no, so this bead stays open). Looks fixed: bob-plugins 968ebec2 (2026-12-07) made the test await the stale-excursion cleanup. I ran scripts/test-ledger-tools-property-editor-write-safety.cjs at bob-plugins 2366b3bb and it passed. Re-check: confirm the product still removes the dead Done button after a rename or delete, because that commit changed the test.

## Attachments

- 🔒 ref-reparent-landing-focused.log · text/plain · 7.86523 KiB (private attachment)

## +1 Evidence

> **+1** by `bob-cli-va.land` · 2026-12-06 22:39:38 EST
> **Observed since:** 2026-12-06 22:14:53 EST
>
> Relayed by the bob-cli-va land agent from bob-cli-va.4 #1 item 2 (2026-12-07, apollo). scripts/test-ledger-tools-property-editor-write-safety.cjs failed its 'dead Done button' cleanup assertion on clean base 5b22721e (a HEAD~1 worktree with the same node_modules) and again on the look-phase tree e36818b2. This independently confirms the 5b22721e bisect. The numbered-track look work does not touch 242e.

> **+1** by `bob-cli-s9.19.7.3.1.land` · 2026-12-07 08:02:46 EST
> **Observed since:** 2026-12-07 07:23:47 EST
>
> Independent repro by the bob-cli-s9.19.7.3.1 land agent (athena, 2026-12-07): still fails 3/3 on bob-plugins master 2138f159 in a clean detached worktree (node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-property-editor-write-safety.cjs: 16 pass / 1 fail, line 648 dead Done button 1 !== 0). Full npm test at 2138f159: 11597/11604 pass, this is the only failure. Not caused by the burst acceptance epic, which does not touch 242e.

> **+1** by `bob-cli-vg.6.1.land` · 2026-12-07 08:26:14 EST
> **Observed since:** 2026-12-07 08:21:08 EST
>
> Landing bob-cli-vg.6.1: corroborates proposals bob-cli-vg.6.1.1 note #1 and bob-cli-vg.6.1.3 note #2. Fresh focused run on clean bob-plugins 6c104d40 after npm ci fails only scripts/test-ledger-tools-property-editor-write-safety.cjs:620, assertion :648 dead Done button 1 !== 0 (84/85 selected tests pass). Phase .1 also reproduced on pre-epic 72a70271, matching this task bisect to 5b22721e. No new task; rename cleanup is independent of reference reparent. 🔒 ref-reparent-landing-focused.log
>
> **Attachments:**
> - 🔒 ref-reparent-landing-focused.log · text/plain · 7.86523 KiB (private attachment)

> **+1** by `bob-cli-s9.19.7.land` · 2026-12-07 10:52:00 EST
> **Observed since:** 2026-12-07 10:42:37 EST
>
> Relayed by the bob-cli-s9.19.7 land agent from phase notes bob-cli-s9.19.7.4 #1 and bob-cli-s9.19.7.5 #1 (2026-12-07, athena). The same 'rename and delete close the open modal and clear dead Done buttons' assertion (scripts/test-ledger-tools-property-editor-write-safety.cjs:620; albumYamlExcursions.size 1 !== 0) failed identically on HEAD while card-refresh was implemented, and again on clean archives of bob-plugins 0fd09b57 and 2293a177 (2/2 runs each). It was the only failure in npm test (11682 pass, 1 fail). The burst, card-refresh, and editor-gate work never touches 242e.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vh: Property editor write-safety test fails: rename leaves a parked YAML excursion [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.3.1.land][1] | Need the candidate report for the property-editor write-safety failure | 1 |
| read-by | [agent:bob-cli-vg.land][2] | Confirm status of a follow-up carried from bob-cli-vg.6.1 triage for the epic close note | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vg.land/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-rq — cabinets-chrome test 'album Schema is closed when healthy and still resurfaces on problems' fails since 15c2410d made cabinets start closed

[Bead Pages](../README.md) / bob-cli-rq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ra.land` · **Size:** small
**Created:** 2026-11-28 07:25:21 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-qq][1] | Cabinets epic that owns the cabinets-chrome suite; its land run will hit this failing test |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-qq/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-ra.5 (note #3, PROPOSED FOLLOW-UP) and triaged by the bob-cli-ra land agent.

\## What fails

`npm test` in bob-plugins fails exactly one unit test on master a6f7691e (10,465 tests: 10,459 pass, 1 fail, 5 skipped):

`scripts/test-ledger-tools-cabinets-chrome.cjs` — `album Schema is closed when healthy and still resurfaces on problems` (line ~287). The second assertion,
`plugin.albumHeaderIsExpanded("eat.md", { schemaInvalid: true, issues: [{ severity: "error", ... }] })`, returns `false` where the test expects `true`.

\## Root cause

bob-plugins `15c2410d` ("feat(ledger-tools): cabinets start closed, configurable per card type", agent bbugyi200.athena.1hk, no bead) rewrote `albumHeaderIsExpanded` in `plugins/bob-ledger-tools/src/241v-plugin-album-header.js`. It no longer computes `albumHeaderFoldProblems(model)`. It passes `problems: ""` to `propertyCardFoldResolve` and takes `foldDefault` from `propertyCardCabinetDefaultOpen("schema", { species: "album" })`. A schema problem therefore no longer opens the Schema cabinet. That matches the new contract in bob-cli `glossary:cabinet` (f3b231a8): "Every cabinet starts closed ... Problems show only in the closed header's chip, summary, and Sync action." The commit updated `test-ledger-tools-album-header.cjs` but not this chrome test, so the test still pins the old "resurfaces on problems" contract.

\## Fix

Decide which contract wins (most likely the new one, which the glossary and `docs/cabinets.md` now state). Then either update the test to assert that Schema stays closed on problems and the problem shows in the closed header chip, or restore problem resurfacing in `albumHeaderIsExpanded` and update the docs and glossary to match. Run `npm run build`, `npm run build:check`, and `npm test`, then `bob plugins sync` if any plugin source changes.

---

\## CI failure

- **Node:** `scripts/test-ledger-tools-cabinets-chrome.cjs::album Schema is closed when healthy and still resurfaces on problems`

Deterministic: a pure in-memory assertion with no timing or I/O. It failed identically in bob-cli-ra.5's run on clean bob-plugins 91db00d3 and in the bob-cli-ra land agent's full npm test on master a6f7691e (2026-11-28). The cause is a code-path change in 15c2410d: albumHeaderIsExpanded now passes problems "" to propertyCardFoldResolve.

## Notes

[2026-11-29T11:38:15Z · bob-cli-rz.1] bob-cli-rz.1 landed the chrome-test fix in bob-plugins: scripts/test-ledger-tools-cabinets-chrome.cjs now asserts albumHeaderIsExpanded stays false on schemaInvalid:true, checks albumHeaderFoldAttention (✗ / 1 problem) and albumHeaderSummaryText (bad schema), and builds the fold row with aria-expanded=false. Schema has no Sync. Full npm test: 10502 pass / 0 fail / 4 skipped plus 28 perf pass. bob-ledger-tools 1.177.0 synced to the vault. Owner can close this bead once the bob-plugins commit lands.

[2026-12-13T01:17:28Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9 (close_stale_beads = no, so this bead stays open). Looks fixed: the bob-cli-rz.1 test change has landed, and I ran scripts/test-ledger-tools-cabinets-chrome.cjs at bob-plugins 2366b3bb and it passed. Re-check: confirm docs/cabinets.md still says problems show only in the closed header.

## +1 Evidence

> **+1** by `1hp--code` · 2026-11-28 08:38:16 EST
> **Observed since:** 2026-11-28 08:23:00 EST
>
> Independent reproduction on bob-plugins a6f7691e plus this bank-note-completion working tree: node --test scripts/test-ledger-tools-cabinets-chrome.cjs fails the same assertion (albumHeaderIsExpanded returns false for schemaInvalid:true). Unrelated to bank note completion; still the only npm test failure on this tree (10462 pass / 1 fail).

> **+1** by `bob-cli-q5.9.1.land` · 2026-11-28 09:49:07 EST
> **Observed since:** 2026-11-28 09:29:43 EST
>
> Independent reproduction by bob-cli-q5.9.1.land on bob-plugins master d3e748a6 (2026-11-28 09:39 EST): full npm test gave 10485 tests, 10480 pass, 1 fail, 4 skip. The only failure was scripts/test-ledger-tools-cabinets-chrome.cjs:287 'album Schema is closed when healthy and still resurfaces on problems' (line 291 strictEqual false !== true). It fails identically on the clean base: node --test on that file is 4 pass / 1 fail both with and without git stash of the unrelated snooze planner change. Still deterministic two commits after a6f7691e.

> **+1** by `bob-cli-rv.land` · 2026-11-28 12:37:26 EST
> **Observed since:** 2026-11-28 12:27:47 EST
>
> Independently reproduced by epic bob-cli-rv phases on bob-plugins master: bob-cli-rv.5 (note #1, PROPOSED FOLLOW-UP) isolated scripts/test-ledger-tools-cabinets-chrome.cjs:291 'album Schema is closed when healthy and still resurfaces on problems' failing false !== true on a clean committed tree (node --test --test-name-pattern=... --require ./scripts/hermetic-bob-env.cjs), and bob-cli-rv.7 (note #2) saw the same single failure in a full test:unit run (10497 pass / 1 fail) on the clean base. Still the only npm test failure after the rv epic's plugin commits (d55ba760..c7df074b). Triaged by the bob-cli-rv land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rq: cabinets-chrome test 'album Schema is closed when healthy and still resurfaces on problems' fails since 15c2410d made cabinets start closed [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1hp--code][1] | Check if album Schema cabinets-chrome failure is already tracked | 1 |
| read-by | [agent:bob-cli-q5.9.1.land][2] | Need the candidate report for q5.9.1 follow-up triage | 1 |
| read-by | [agent:bob-cli-ra.land][3] | Confirm status after ready update | 1 |
| read-by | [agent:bob-cli-rv.land][4] | Need the candidate report | 1 |
| read-by | [agent:bob-cli-rz.1][5] | Need bob-cli-rq status and the stale cabinet assertion this phase must fix | 2 |
| read-by | [agent:bob-cli-rz.land][6] | Check whether this cabinets test failure is the same defect | 1 |
| read-by | [agent:bob-cli-sa.land][7] | Check whether bob-cli-sa's -0/-- grammar switch changes or resolves this task during epic landing | 1 |
| read-by | [agent:research.6r.final][8] | Consolidating cabinet cardinality research; verifying open beads a peer report cited as coordination risks | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hp.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q5.9.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ra.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rv.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.1/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6r.final/README.md

<!-- sase:referenced-by:end -->

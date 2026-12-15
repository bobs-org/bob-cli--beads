# Bead: bob-cli-s4 — bob-plugins cabinets-navigation test: Records claim reveal returns false since ae34dbca dropped the propertyCardCatalogRevealClaim fallback

[Bead Pages](../README.md) / bob-cli-s4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-rz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.land.md) · **Size:** medium
**Created:** 2026-11-29 14:34:38 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-rp][1] | Adjacent cabinet heading-navigation reveal work in the same 241al reveal path; a fix here could collide |
| related | [bead:bob-cli-s5][2] | Adjacent Records-reveal failure in the same cabinets reveal path (unit test vs E2E row); a fix in 241al reveal code could collide |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rp/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s5/README.md

<!-- sase:links:end -->

## Description

\## What fails

bob-plugins master `npm test` fails one unit test:

- `scripts/test-ledger-tools-cabinets-navigation.cjs:213` — "#Records, eat#Records, and an Outline Records item call the Records reveal"
- Assertion at line 231: `assert.equal(H.propertyCardCabinetHostRevealNavigation(plugin, hashEvent), true)` gets `false`.

Run: `node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-cabinets-navigation.cjs` (4 pass, 1 fail).

\## Root cause

bob-plugins `ae34dbca` ("fix(plugins): scope cabinet navigation and E2E probes") changed
`propertyCardCabinetHostRevealNavigation` in
`plugins/bob-ledger-tools/src/241al-plugin-cabinet-host-catalogs.js`. It now resolves the panel
through the new `propertyCardCabinetHostNavigationPanel` (direct DOM lookup, then the
`propertyCardCabinetMounts` registry). It also deleted the trailing loop that called
`propertyCardCatalogRevealClaim(view, activePath, kind)` (defined in `240wi-plugin-cabinet-claims.js`)
for `[active, active.editor.cm, active.previewMode.renderer]`.

The failing test registers only a catalog claim (`H.propertyCardCatalogClaim({ view, path: "eat.md",
kind: "records", reveal })`) on the Reading renderer, with no mounted panel and no mount-registry entry.
So the claim's `reveal` is never reached and the function returns false.
ae34dbca did not touch this test.

\## Remediation (decide one)

1. Restore the claim-reveal fallback after the panel lookup, if a lazy Reading cabinet can still own a
   section through a claim alone (no mounted panel yet). Or:
2. Update the test to the new mount-registry contract, if claim-only reveal is intentionally retired.
   If you pick this, also check that `propertyCardCatalogRevealClaim` still has callers.

Check the real-Obsidian Records link flow (`scripts/obsidian-cabinets-e2e.cjs`, check
`records-link-reveals-cabinet`) against whichever contract you keep.

---

\## CI failure

- **Node:** `scripts/test-ledger-tools-cabinets-navigation.cjs:213 (#Records, eat#Records, and an Outline Records item call the Records reveal)`

Deterministic pure-unit test with no timing or I/O; fails identically on repeated runs, on a clean export of ae34dbca, and on the rebased master 3e6a7886. The code path it exercises (the propertyCardCatalogRevealClaim loop) was deleted in ae34dbca.

## +1 Evidence

> **+1** by `1i4--code` · 2026-11-29 14:51:19 EST
> **Observed since:** 2026-11-29 14:32:53 EST
>
> Reproduced 2026-11-29 while verifying plan 202611/ref_task_highlights_cue. Isolated node --test of scripts/test-ledger-tools-cabinets-navigation.cjs failed 3/3 runs at line 231 (propertyCardCabinetHostRevealNavigation returns false for a #Records hash link). Same failure against HEAD plugins/bob-ledger-tools/main.js. Highlights cue work did not touch 241al or this test.

> **+1** by `bob-cli-s1.land` · 2026-11-29 15:25:49 EST
> **Observed since:** 2026-11-29 14:43:30 EST
>
> Independent repro by bob-cli-s1 land agent: full bob-plugins npm test at 3e6a7886 exits 1 on this single test; node --test scripts/test-ledger-tools-cabinets-navigation.cjs fails 2/2 runs (4 pass, 1 fail, line 231 false !== true). Bisected with detached worktrees: passes at ae34dbca^ (and bd9b9c6d^), fails at ae34dbca. Unrelated to bob-cli-s1 prose summaries.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-s4: bob-plugins cabinets-navigation test: Records claim reveal returns false since ae34dbca dropped the propertyCardCatalogRevealClaim fallback [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1i4--code][1] | Need the candidate report to corroborate the cabinets navigation CI failure | 1 |
| read-by | [agent:bob-cli-s1.land][2] | Candidate duplicate for the Records reveal test failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s1.land/README.md

<!-- sase:referenced-by:end -->

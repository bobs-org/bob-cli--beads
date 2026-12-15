# Bead: bob-cli-um — bob-plugins test-editor-update-cpu-performance expanded cursor+scroll exceeds 34.5 ms/op on clean master

[Bead Pages](../README.md) / bob-cli-um

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-uj.land` · **Size:** small
**Created:** 2026-12-05 15:09:19 EST · **Closed:** 2026-12-07 10:54:24 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-vi][1] | Same load-sensitive bob-plugins CPU-budget family; um covers the editor-update test |
| related | [bead:bob-cli-w5][2] | Distinguishes the legacy 6.5 ms cursor gate from the resolved expanded 34.5 ms gate |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-vi/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w5/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `scripts/test-editor-update-cpu-performance.cjs::expanded_cursor_scroll`
- **Repro:** `node scripts/test-editor-update-cpu-performance.cjs (bob-plugins)`

`scripts/test-editor-update-cpu-performance.cjs` (bob-plugins) fails its expanded cursor+scroll workload budget of 34.5 ms/op on apollo on unmodified trees:
- bob-cli-uj.10 (2026-12-05): 36.63 ms/op on clean bob-plugins master, the same failure as on the phase's dirty tree.
- bob-cli-uj.11 (2026-12-05): 37.6 ms/op on clean bob-plugins master cd2872d7.
- Earlier phases bob-cli-t6.2 and bob-cli-t2.9 also reported this test failing on unmodified files.
It is a wall-clock CPU budget and apollo often runs at load ~20+. Whether it passes when the host is quiet is unconfirmed, so this may be either host-load sensitivity or a real regression above the budget. Next step: rerun serially on an idle host (athena or apollo) several times, record the distribution, then either fix the regression or set a load-tolerant budget the way bob-cli-km/ju/io did.

## Notes

[2026-12-06T15:42:41Z · bob-cli-ur.land--2] SUPPLEMENTARY REPRO (bob-cli-ur.land, 2026-12-06): On clean Bob Plugins master 0a6a69fb, a disposable git archive baseline ran node --test --require ./scripts/hermetic-bob-env.cjs --test-concurrency=1 scripts/test-editor-update-cpu-performance.cjs; expanded editor workload registers and paints migrated renderer families failed at cursor+scroll expanded 35.22 ms/op > 34.5. The patched worktree also reproduced this budget at 35.73 and 36.26 ms/op. The archive's synthetic-update subtest could not finish its final git-rev assertion because git archive omits .git; that separate harness failure is not part of this evidence. Album-card code does not touch the editor update path. This is supplementary evidence for this reporter; no second +1.

[2026-12-07T15:54:24Z · bob-cli-s9.19.7.land] Resolved by epic bob-cli-s9.19.7 phase .5 (bob-plugins cb36bb34). That phase recalibrated the expanded ceilings from 12 accepted quiet runs on athena and apollo (load under 5; max run-best x1.25): typing 47.5->73, cursor+scroll 34.5->54, selection 1.5->3.5, viewport 34->55 ms/op. The apollo Node 22 runs set every max, and all samples are in docs/develop/editor-performance.md. The 34.5 ceiling this task reports came from an athena-only calibration that apollo's slower per-op cost exceeded (35-38 ms/op). Verified by the s9.19.7 land agent on athena 2026-12-07 at bob-plugins 48c26af1 (load 2.1): scripts/test-editor-update-cpu-performance.cjs passed 12/12, expanded cursor+scroll best 25.33 / median 27.29 ms/op against 54. Phase .5 also reported the gate 12/12 on apollo. The remaining weakness, athena headroom after the cross-host max, is tracked by new task bob-cli-vq.

## +1 Evidence

> **+1** by `bob-cli-uk.land` · 2026-12-06 07:50:30 EST
> **Observed since:** 2026-12-06 07:02:01 EST
>
> bob-cli-uk phases independently hit the expanded-editor CPU budget in bob-plugins npm test:perf on unrelated trees: uk.4 #2 (typing 58.30>47.5, cursor 37.73>34.5), uk.7 #3 (cursor+scroll 38.07>34.5), uk.8 #1 (same budgets fail identically on the clean base under load). Unit suites were green each time.

> **+1** by `bob-cli-ur.land` · 2026-12-06 09:12:24 EST
> **Observed since:** 2026-12-06 08:41:43 EST
>
> Relayed by the bob-cli-ur land agent from bob-cli-ur.3 note #1 (2026-12-06, apollo): scripts/test-editor-update-cpu-performance.cjs expanded workload failed on an otherwise green 11402-pass unit suite after npm ci: typing 56.78 ms/op vs 47.5, then isolated cursor+scroll 36.70 vs 34.5. Schema Card changes never touch the editor update path.

> **+1** by `bob-cli-v3.land` · 2026-12-06 20:08:10 EST
> **Observed since:** 2026-12-06 19:29:45 EST
>
> Relayed by the bob-cli-v3 land agent from bob-cli-v3.4 #1 (2026-12-06, apollo). On untouched bob-plugins master before f99fe6f1, scripts/test-editor-update-cpu-performance.cjs reported 36.78 ms/op against the 34.5 ms/op budget while the unit suites were green. The empty-gap-bullet paint work does not touch the editor-update path.

> **+1** by `bob-cli-va.land` · 2026-12-06 22:39:31 EST
> **Observed since:** 2026-12-06 22:14:53 EST
>
> Relayed by the bob-cli-va land agent from bob-cli-va.3 #1 and bob-cli-va.4 #1/#4 (2026-12-06/07, apollo). On clean base f99fe6f1 the expanded editor workload measured 53.58 ms/op against 47.5; on clean base 5b22721e cursor+scroll measured 35.48, and on the phase trees 36.73 and 39.08, against 34.5 ms/op. Track-card numbering and look code never touch the editor-update path. The separate nav-groups tree-index budget from va.3 #1 is now tracked as bob-cli-vi.

> **+1** by `bob-cli-vg.6.1.land` · 2026-12-07 08:26:21 EST
> **Observed since:** 2026-12-07 08:21:08 EST
>
> Relayed by bob-cli-vg.6.1 lander from proposing phases bob-cli-vg.6.1.1 note #2 and bob-cli-vg.6.1.3 note #3: expanded editor cursor+scroll measured 34.89 ms/op on phase tree and 34.55 on clean pre-epic 72a70271 at load 7-15, then 35.56 in .3, against 34.5. These are phase observations, not a fresh lander performance run. Semantic duplicate; reparent adds no editor extensions. Also routing corroboration to active calibration owner bob-cli-s9.19.7/.5.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-um: bob-plugins test-editor-update-cpu-performance expanded cursor+scroll exceeds 34.5 ms/op on clean master [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ur.land][1] | Confirm tracked status of pre-existing failures seen during bob-cli-ur acceptance | 2 |
| read-by | [agent:bob-cli-v3.4][2] | Need verify the existing bead tracks the clean-base plugin performance failure | 1 |
| read-by | [agent:bob-cli-vg.land][3] | Confirm status of a follow-up carried from bob-cli-vg.6.1 triage for the epic close note | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ur.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v3.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vg.land/README.md

<!-- sase:referenced-by:end -->

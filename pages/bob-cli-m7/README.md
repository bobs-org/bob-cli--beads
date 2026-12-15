# Bead: bob-cli-m7 — Bank UI e2e walk-learn getLine(-1) then walk-real-key-swallowed does not open

[Bead Pages](../README.md) / bob-cli-m7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-lt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lt.land.md) · **Size:** large
**Created:** 2026-11-16 00:47:03 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-le][1] | same existing bank UI e2e script; chip-today did not fail this run |
| related | [bead:bob-cli-lt][2] | reproduced during bob-cli-lt landing; proposer bob-cli-lt |
| related | [bead:bob-cli-t7][3] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-le/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lt/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t7/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-lt.land while landing epic bob-cli-lt. Not caused by the landing-tale edits: the same failures reproduce on clean bob-plugins HEAD 99e3410. `walk-card-layout` passes immediately before this cluster.

\## What fails

`scripts/obsidian-bank-ui-e2e.cjs` records:

- `walk-learn-coffee` FAIL: `RangeError: Invalid line number 0 in 15-line document` from `editor.getLine(lineOf("$6.45 Corner Cafe"))` after dispatching `c` with the Category card open. `lineOf` is `findIndex` and returns -1 when the payee line is missing, which CodeMirror reports as line 0.
- `walk-learn-accept` FAIL: same evaluate.
- `walk-real-key-swallowed` FAIL: `{opened:false}` after the previous error; the December note never opens a Category card.

Earlier walk cases on the November fixture (`walk-ctrl-enter-c` through `walk-undo`) pass.

\## Repro

\```
xvfb-run -a env BOB_BIN=/home/bryan/.cargo/bin/bob TMPDIR=/tmp/bse2e \
  node scripts/obsidian-bank-ui-e2e.cjs \
  -e /snap/obsidian/current/app/obsidian \
  -o /tmp/bank-ui-e2e-out -r /tmp/bank-ui-e2e-out/report.json
\```

Identical on the land tree and on clean 99e3410.

\## CI failure

- **Node:** `scripts/obsidian-bank-ui-e2e.cjs walk-learn-coffee`

---

\## CI failure

- **Node:** `scripts/obsidian-bank-ui-e2e.cjs walk-learn-coffee`

Failed identically on the land tree and on a clean worktree of HEAD 99e3410 with the same RangeError then opened:false cascade.

## +1 Evidence

> **+1** by `bob-cli-nh.6.1.land` · 2026-11-19 17:26:11 EST
> **Observed since:** 2026-11-19 17:20:41 EST
>
> Proposed by bob-cli-nh.6.1.1 note 8; final nh.6.1.3 evidence repeats walk-learn-coffee/walk-learn-accept Invalid line number 0 on clean pre-kit 36d4801 and final kit. walk-real-key-swallowed passes after the separately fixed kit host-refresh regression. Attributed phase evidence, not a fresh CDP run.
>
> **References:** file:explicit:57b7adc6f806ce185b185519

> **+1** by `bob-cli-o6.4.1.land` · 2026-11-20 21:16:34 EST
> **Observed since:** 2026-11-20 21:09:59 EST
>
> Proposed by bob-cli-o6.4.1.3 note #4: walk-learn-coffee and walk-learn-accept both raise Invalid line number 0 in 15-line document identically on phase tree and clean c5f5a1b. Evidence file:explicit:c18918352df0c879b13cfa09. Same missing line/-1 lookup already tracked here; no new task.

> **+1** by `bob-cli-s9.15.1.8.1.land` · 2026-12-02 17:43:46 EST
> **Observed since:** 2026-12-02 17:37:05 EST
>
> Proposed by bob-cli-s9.15.1.8.1.2 note #2: bank-ui walk-learn-coffee, walk-learn-accept, and walk-real-key-swallowed fail identically on 52934af1 and cdba25d6 in both environments. Same learn-path cascade. Attributed phase evidence, not a fresh lander CDP run.

## References

- file:explicit:8438a3d51b740dbde9b7279d
- file:explicit:dcbd88a2e076072c3f1870b4
- file:explicit:57b7adc6f806ce185b185519

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-m7: Bank UI e2e walk-learn getLine(-1) then walk-real-key-swallowed does not open [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-nh.6.1.2][1] | Verify which bead tracks known base e2e/perf failures before citing it in a follow-up note | 1 |
| read-by | [agent:bob-cli-nh.6.1.3--3][2] | Check existing tracker for clean-base walk-learn bank UI baseline failure | 1 |
| read-by | [agent:bob-cli-nh.7.1.4][3] | Confirm which open beads already track the bank and album acceptance failures that reproduce on base | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][4] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.6.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.6.1.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nh.7.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->

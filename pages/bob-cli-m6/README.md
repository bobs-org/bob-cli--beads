# Bead: bob-cli-m6 — Bank UI e2e invalid-fence: view:nope month note never shows the valid-view error card

[Bead Pages](../README.md) / bob-cli-m6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-lt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-lt.land.md) · **Size:** large
**Created:** 2026-11-16 00:46:48 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-lt][1] | reproduced during bob-cli-lt landing; proposer bob-cli-lt |
| related | [bead:bob-cli-t7][2] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lt/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t7/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-lt.land while landing epic bob-cli-lt. Not caused by the landing-tale edits (scoped hide, Setup e2e, docs trim): the same four existing-script failures reproduce on clean bob-plugins HEAD 99e3410.

\## What fails

`scripts/obsidian-bank-ui-e2e.cjs` records `invalid-fence` as FAIL with empty detail. The case opens `bank/2026-08.md` (`view: nope`) and expects `/valid view|Invalid bob-bank|nope/` in the first card text or `errors`. After a 600 ms sleep the probe sees no card text. The screenshot shows Properties + the August 2026 H1 and no "This bank card needs a valid view" error card.

\## Repro

\```
xvfb-run -a env BOB_BIN=/home/bryan/.cargo/bin/bob TMPDIR=/tmp/bse2e \
  node scripts/obsidian-bank-ui-e2e.cjs \
  -e /snap/obsidian/current/app/obsidian \
  -o /tmp/bank-ui-e2e-out -r /tmp/bank-ui-e2e-out/report.json
\```

Failed identically on the land tree and on a clean worktree of 99e3410 (`feat(bank): add Accounts, Rules, and Checks to the Bank Setup card`).

The product still has the error copy in `241m-plugin-bank-cards.js` ("This bank card needs a valid view" / aria-label "Invalid bob-bank options"). The e2e only sleeps 600 ms and reads `invalid.cards[0]`.

\## CI failure

- **Node:** `scripts/obsidian-bank-ui-e2e.cjs invalid-fence`

---

\## CI failure

- **Node:** `scripts/obsidian-bank-ui-e2e.cjs invalid-fence`

Failed identically on the land tree and on a clean worktree of HEAD 99e3410; screenshot shows Properties and the August 2026 H1 with no error card.

## +1 Evidence

> **+1** by `bob-cli-nh.6.1.land` · 2026-11-19 17:26:06 EST
> **Observed since:** 2026-11-19 17:20:41 EST
>
> Proposed by bob-cli-nh.6.1.1 note 8; final nh.6.1.3 evidence repeats invalid-fence on clean pre-kit 36d4801 and final kit, bank 75/78. Attributed real-CDP phase evidence; lander verified report and source, did not rerun CDP.
>
> **References:** file:explicit:57b7adc6f806ce185b185519

> **+1** by `bob-cli-o6.4.1.land` · 2026-11-20 21:16:29 EST
> **Observed since:** 2026-11-20 21:09:59 EST
>
> Proposed by bob-cli-o6.4.1.3 note #4: invalid-fence still fails identically on badge tree and clean c5f5a1b; bank UI 73 pass/5 fail check-for-check. Evidence file:explicit:c18918352df0c879b13cfa09. Same existing node; no fresh lander e2e failure claim.

> **+1** by `bob-cli-s9.15.1.8.1.land` · 2026-12-02 17:43:42 EST
> **Observed since:** 2026-12-02 17:37:05 EST
>
> Proposed by bob-cli-s9.15.1.8.1.2 note #2: bank-ui invalid-fence fails identically on 52934af1 and cdba25d6 in mirror and fixed environments. Same existing node. Attributed phase outcome, not a fresh lander CDP run.

## References

- file:explicit:8438a3d51b740dbde9b7279d
- file:explicit:dcbd88a2e076072c3f1870b4
- file:explicit:96340422e29c8b25d79f1c8b
- file:explicit:57b7adc6f806ce185b185519

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-m6: Bank UI e2e invalid-fence: view:nope month note never shows the valid-view error card [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-nh.6.1.2][1] | Verify which bead tracks known base e2e/perf failures before citing it in a follow-up note | 1 |
| read-by | [agent:bob-cli-nh.6.1.3--3][2] | Check existing tracker for clean-base invalid-fence bank UI baseline failure | 1 |
| read-by | [agent:bob-cli-nh.7.1.4][3] | Confirm which open beads already track the bank and album acceptance failures that reproduce on base | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][4] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.6.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.6.1.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nh.7.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->

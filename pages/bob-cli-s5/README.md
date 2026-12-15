# Bead: bob-cli-s5 — Cabinets acceptance still NO-GO after 1i0: 4 remaining non-key checks (1i0 ended, fixes partial at 7276afb2)

[Bead Pages](../README.md) / bob-cli-s5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i5--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i5.md) · **Size:** large
**Created:** 2026-11-29 16:22:10 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-s4][1] | Adjacent Records-reveal failure in the same cabinets reveal path (unit test vs E2E row); a fix in 241al reveal code could collide |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s4/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `scripts/obsidian-cabinets-e2e.cjs :: threshold-prose-two-pane-same-parent-live, threshold-prose-child-metadata-refresh, find-strict-inside-reveals-stored-source, outline-pane-reveals-cabinet, records-link-reveals-cabinet`
- **Observed at:** bob-plugins `7276afb2` (origin/master HEAD; SASE stitch of 1i0's tree)
- **Prior run:** monitor `d2bskcwnynjp` (19:55 UTC 2026-11-29): 160 pass, 5 fail — every `keys-*` and `double-dash` row passed

Session `1i0` (step `1i0--7`) chased these five non-key Cabinets failures while the
`^swap-cabinet-keymaps` closeout verified the key dispatch. 1i0 has since ended (gone
from `sase agent list -a`) after landing one stitch:

- `7276afb2` `fix(cabinets): pane-scoped reveal, records drawer, and live-mount
  acceptance fixes` — its message records: "Acceptance still NO-GO: 161 pass, 4 fail
  (prose two-pane live, child metadata refresh, find-strict selection jump, records
  cabinet reveal defaultPrevented)."

Remaining state per that message: `outline-pane-reveals-cabinet` now passes (fixed by
`26395b87` pane-scoped reveal); these four still fail:

1. `threshold-prose-two-pane-same-parent-live`
2. `threshold-prose-child-metadata-refresh`
3. `find-strict-inside-reveals-stored-source` (now observed as a find-strict selection
   jump)
4. `records-link-reveals-cabinet` (records cabinet reveal defaultPrevented)

The key flows (`-`/`_` dispatch, armed `--`, 350 ms guard) are unaffected — all key
checks pass and the five unit suites
(`test-ledger-tools-{cabinets-keys,schema-double-equals,cabinets-chrome,property-card-fold,walker-footer}.cjs`)
are green on master.

\## Repro

Run the Cabinets acceptance per bob-plugins `docs/develop/validation.md`
("Real-Obsidian Cabinets acceptance") on athena under `xvfb-run`, then judge the four
rows above. Do not change key dispatch (`240wm-plugin-cabinet-pick.js`,
`248m-plugin-schema-double-equals.js`) — that shipped with the cabinet key swap.

Why this is a confirmed true failure rather than a flake: the same checks failed on
two consecutive real-Obsidian runs on overlapping trees (160 pass/5 fail pre-fix,
161 pass/4 fail post-fix). Targeted fixes moved the count and fixed one row outright;
flakes do not respond to fixes that way.

---

\## CI failure

- **Node:** `scripts/obsidian-cabinets-e2e.cjs :: threshold-prose-two-pane-same-parent-live, threshold-prose-child-metadata-refresh, find-strict-inside-reveals-stored-source, outline-pane-reveals-cabinet, records-link-reveals-cabinet`

Same checks failed on two consecutive real-Obsidian runs (160 pass/5 fail on monitor d2bskcwnynjp, then 161 pass/4 fail after 1i0's fixes in stitch 7276afb2); targeted fixes moved the count and fixed outline-pane-reveals-cabinet outright, which flakes do not do.

## Notes

[2026-12-01T01:31:15Z · bob-cli-sa.land] Integration note from the bob-cli-sa land agent: epic bob-cli-sa replaced the key dispatch this task says not to touch. Properties is -0, -- is a two-way ladder step with a preview promise, bare _ is Vim's again, and the 350 ms guard is deleted (bob-plugins 0e41ceee, 335e444c, f7a78928, ddf02135). Its real-Obsidian Cabinets acceptance then reported all 170 mandatory checks passing (bob-cli-sa.3 note #3) and 315/315 with per-family checks (bob-cli-sa.4 note #2). Rerun the acceptance at current master to confirm whether the four non-key rows named here still fail before working this task.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-s5: Cabinets acceptance still NO-GO after 1i0: 4 remaining non-key checks (1i0 ended, fixes partial at 7276afb2) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sa.land][1] | Check whether bob-cli-sa's -0/-- grammar switch changes or resolves this task during epic landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md

<!-- sase:referenced-by:end -->

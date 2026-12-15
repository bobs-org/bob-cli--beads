# Bead: bob-cli-qr — Home-cards real-Obsidian runner fails 7 baseline checks (terminal ^prj Reading decoration, cursor start line, \_\_catalog spawn classification, project \_ fold timeout)

[Bead Pages](../README.md) / bob-cli-qr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-qi.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qi.land.md) · **Size:** large
**Created:** 2026-11-26 16:16:10 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-qi][1] | Triaged during the bob-cli-qi landing; baseline from the canceled bob-cli-pl area/project cards, not caused by qi |
| related | [bead:bob-cli-qt][2] | The home-cards runner fails every run on qr's baseline, so it leaks its failure-retained scratch each time |
| related | [bead:bob-cli-ty][3] | Adjacent acceptance or grammar context; distinct failing node recorded in task description |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-qi/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-qt/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ty/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-qi.4 (PROPOSED FOLLOW-UP note #6); triaged and reproduced by the bob-cli-qi land agent.

\## What fails

The real-Obsidian Area/Project home-card runner `scripts/obsidian-home-cards-e2e.cjs` in bob-plugins passes 53 of 60 checks. The same 7 checks fail every time:

1. `card:scheduled_plan.md:reading`, `card:done_plan.md:reading`, `card:canceled_plan.md:reading`: in Reading mode, the `^prj` goal line of a scheduled, done, or canceled project is missing its goal decoration.
2. `matrix-spawns-no-home-card-bob`: two `bob __catalog --protocol 1` spawns are counted as home-card triggered. They come from Command Mode's catalog probe. `classifyBobInvocation` in `scripts/obsidian-home-cards-e2e-lib.cjs` marks any command it does not recognize as `homeCardTriggered: true`. All `ledger:*` spawns are classified correctly. This looks like a runner classification gap, not a real home-card spawn.
3. `area-cursor-starts-on-body-line` and `project-cursor-starts-on-body-line`: the cursor is drawn at the expected top, but `lineText` is not the expected body line. For the area it is `# Long Summary`, the H1 that the card hides.
4. `runner-error`: "Timed out waiting for project folds on _" on `root_plan.md` in Live Preview. The runner aborts before taking screenshots, so it keeps no area/project card visuals.

\## Why this is baseline, not bob-cli-qi

The failure set is identical at bob-plugins b021aff5 (current master at triage) and at 27447919. 27447919 is the parent of 8e6a5a61, the first bob-cli-qi plugin commit, so it predates every bob-cli-qi change. qi.4 also saw the identical set at 4e0a8fd0, with and without its own fix. These are leftovers from the canceled bob-cli-pl area/project card work. Evidence: file:explicit:d254ed707483200bbaaca14f (homecards-master.json, homecards-pre.json, commands.md, receipts).

\## Repro

    cd <bob-plugins checkout>
    OBSIDIAN_TASKS_PLUGIN_DIR=~/bob/.obsidian/plugins/obsidian-tasks-plugin \
      xvfb-run -a node scripts/obsidian-home-cards-e2e.cjs \
      -e /snap/obsidian/current/app/obsidian -o /tmp/hc-shots -r /tmp/hc.json

The run takes about 45 seconds.

\## Done when

All 60 checks pass, or each wrong expectation is corrected with a recorded reason. The run also produces and keeps the area/project screenshots. For each failure, decide whether the product or the runner expectation is wrong. Do not weaken ownership, cursor, or spawn assertions just to get green.

---

\## CI failure

- **Node:** `scripts/obsidian-home-cards-e2e.cjs (bob-plugins): card:{scheduled,done,canceled}_plan.md:reading, matrix-spawns-no-home-card-bob, area-cursor-starts-on-body-line, project-cursor-starts-on-body-line, runner-error`

The identical 7-check failure set reproduced in every run: 2 qi.4 runs at 4e0a8fd0, 1 land run at b021aff5, and 1 land run at pre-epic 27447919. The runner-error timeout aborts at the same step each time.

## Notes

[2026-12-01T01:31:07Z · bob-cli-sa.land] Integration note from the bob-cli-sa land agent: epic bob-cli-sa (bob-plugins 0e41ceee) switched cabinet keys. Bare _ no longer folds anything and the 350 ms minus guard is gone. In scripts/obsidian-home-cards-e2e.cjs, item 4's wait 'project folds on _' is now 'project folds on --'. The area/project fold checks are renamed double-dash-collapses-/expands-{area,project}, and the Properties drawer toggles on -0. Rerun the runner before working item 4; the other six failures are unrelated to the key grammar.

## +1 Evidence

> **+1** by `bob-cli-s9.15.1.8.1.land` · 2026-12-02 17:43:37 EST
> **Observed since:** 2026-12-02 17:37:05 EST
>
> Proposed by bob-cli-s9.15.1.8.1.2 note #2: home-cards still fails goal decoration, cursor, folds, and __catalog spawn cases identically on 52934af1 and cdba25d6 (mirror environment only). Same recorded family here; lander reviewed source and phase note, did not assert a corrected-env verdict.

## References

- file:explicit:d254ed707483200bbaaca14f

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qr: Home-cards real-Obsidian runner fails 7 baseline checks (terminal ^prj Reading decoration, cursor start line, __catalog spawn classification, project _ fold timeout) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-qp.land][1] | Judge whether qp.7's home-card Vim guard follow-up duplicates this home-cards runner report | 1 |
| read-by | [agent:bob-cli-qq.10.land][2] | Check whether home-cards runner _ fold failure is caused by cabinets go-live | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][3] | Exclude home-card checks as duplicate of takeover Area drawer timeout | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][4] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |
| read-by | [agent:bob-cli-sa.land][5] | Check whether bob-cli-sa's -0/-- grammar switch changes or resolves this task during epic landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qp.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qq.10.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md

<!-- sase:referenced-by:end -->

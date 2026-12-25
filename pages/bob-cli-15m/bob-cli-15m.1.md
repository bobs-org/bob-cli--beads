# Bead: bob-cli-15m.1 — Relation labels that explain themselves

[Bead Pages](../README.md) / [bob-cli-15m](README.md) / bob-cli-15m.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15m.plan.md) · **Assignee:** `bob-cli-15m.1.land`
**Created:** 2026-12-23 23:46:40 EST · **Closed:** 2026-12-25 18:29:53 EST
**Plan:** [202612/described\_relation\_labels.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_relation_labels.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/described_relation_labels.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_relation_labels.md

<!-- sase:links:end -->

## Description

Every reusable task relation label carries one short sentence saying what it means. bob asks for that sentence before a new label's first use, and the capture panel, Obsidian, and the CLI show it wherever a label is picked or read.

## Notes

[2026-12-25T18:15:59Z · bob-cli-15m.1.land] LANDING REVIEW by the land agent, 2026-12-25. The epic is complete except for one test race, which a tale finishes and then closes this bead.

VERIFIED: sase tool run check passed on 787df3594 (run a63395cc0f898845529cfa4bb803e373); just docs-check passed on 77eacbfde. Scratch vault with a debug build of 77eacbfde: a new label is refused with relation_label_undescribed by bob capture and its dry run (exit 2, with item and span) and by bob task relate (exit 1); no file changes; both messages name both ways forward; describing the label unblocks both; || passes; a label in use only warns. Live vault: bob relations -a shows a sentence on every visible label, 0 undescribed. bob-plugins 58dc6912: build check passes, the 30 relation and label test files pass (430 tests), and the shared vectors match bob-cli byte for byte. The full plugin suite was not rerun. bob-mac-capture: read the code and CI; f2189e95 was green on master. The memory diff holds only the three authorized notes. The one phase without a commit, bob-cli-15m.1.6, needed none. No --epic-symbol entries.

INTEGRATION: nothing to change. bob agents requests (8ff120c22) already reports label_description. Google Keep import does not use capture's relation path. Later plugin and Mac commits left the label code working.

LEFT TO DO: CaptureRelationDescribeHostedTests deletes its scratch folder with a throwing try. On Mac master run 51813417816 testASentenceOverTheLimitCannotBeSaved passed its assertions and then failed on that delete. It passed in the other 7 runs checked.

FOLLOW-UPS, all 8 proposals triaged, none declined:
- 15m.1.3 #1, Reading view DEPENDS ON actions: +1 on bob-cli-sv, same cause. The LINKS half was fixed in ff75915a; BLOCKS and DEPENDS ON remain.
- 15m.1.3 #2, relation-move e2e launch: +1 on bob-cli-np.
- 15m.1.4 #1, Esc closes the whole card: +1 on bob-cli-oy.
- 15m.1.4 #2, one-off flag lost after the ID prompt: new bob-cli-170.
- 15m.1.5 #1, Mac rename in a multi-task draft: new bob-cli-16z.
- 15m.1.5 #2, debug panic: reproduced, new bob-cli-16y. The release build also reports the parent task twice.
- 15m.1.5 #3, flaky Shift-Left test: new bob-cli-171, with a second failure.
- 15m.1.7 #1, staged_note_index: +1 on bob-cli-140.
Also found: flaky Mac record panel test, new bob-cli-172. bob-cli's package CI job has failed since 080a0cad1, which blocks releases; noted on its epic, bob-cli-16k.1.

[2026-12-25T23:29:53Z · bob-cli-15m.1.land--5] Finished the one leftover from the landing review: CaptureRelationDescribeHostedTests in bob-mac-capture now deletes its scratch folder with try?, so a late fake-bob write cannot fail a passing test. Scripts/macos-ci-check run 51856154945 is green (7620 tests, 0 failures; all 19 tests in that suite passed) on master 83dd04c1 plus that one line. Four earlier checks were red only on known flakes bob-cli-172, bob-cli-16x and bob-cli-171; this suite passed in full each time. just portable-check is green. The scratch typecheck on the Mac was not run because the Mac was offline. Everything else was verified in the land agent's note on this bead.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15m.1.land.md) | [bob-cli-15m.1](bob-cli-15m.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@f2ee9c5`](https://github.com/bobs-org/bob-mac-capture/commit/f2ee9c51f1346e74b635eb1984480d0353e767e2) | test(capture): tolerate a busy scratch folder in relation describe cleanup | [bob-cli-15m.1](bob-cli-15m.1.md) | 2026-12-25 18:31:18 EST |
| bob-cli--plans | [`bob-cli--plans@4d64f0e`](https://github.com/bobs-org/bob-cli--plans/commit/4d64f0eaa89fa1b1662aece1ee20f401400fa95c) | chore(plans): mark described\_relation\_labels done after bob-cli-15m.1 lands | [bob-cli-15m.1](bob-cli-15m.1.md) | 2026-12-25 18:31:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-152.1.land][1] | Check for a duplicate or causal link before triaging bob-cli-152.1 follow-ups | 1 |
| read-by | [agent:bob-cli-15m.1.2][2] | Check the epic notes | 1 |
| read-by | [agent:bob-cli-15m.1.4][3] | Epic notes for phase stage | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-152.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15m.1.4/README.md

<!-- sase:referenced-by:end -->

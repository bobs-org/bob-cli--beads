# Bead: bob-cli-15o.1 — File each question's answer under its task's root

[Bead Pages](../README.md) / [bob-cli-15o](README.md) / bob-cli-15o.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15o.plan.md) · **Assignee:** `bob-cli-15o.1.land`
**Created:** 2026-12-24 08:42:51 EST · **Closed:** 2026-12-25 14:55:14 EST
**Plan:** [202612/question\_root\_field.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/question_root_field.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/question_root_field.md

<!-- sase:links:end -->

## Description

Closing an answered question files its record under the task's root area or project, with no topic to pick, and the question album stores one `root` link in place of `topic` and `area`.

## Notes

[2026-12-25T13:35:42Z · bob-cli-15o.1.land] Landing check, step 1-2 (all on bob-cli 8996147f3, bob-plugins a350707f, bob-mac-capture 2e5fd291). Read all eight phases and their notes, the four bob-cli commits, plugin commits 100d55cd and 074396e4, Mac commit 2e5fd291, and the five memory edits, which match what was authorized. Scratch vault, with the album frontmatter from docs/questions.md: asked, answered as an agent, the agent's own close was refused, a bare !note:id filed and finished it under [[sase_bob]] in one write, then reopened and closed again with the record unchanged; an inbox question asked for a root and took root:: dev; questions, albums and records checks and a second sync were clean. Live vault: question, albums and areas checks clean, five records with the right roots, no topic pages. bob-host-currency passes on athena, apollo and the Mac. Linux CI is green; just docs-check and just check-scripts pass; 145 plugin tests on the changed cards pass. No epic symbols. The switch phase rightly made no commit: it changed only the vault (25dc4718f, 41f0fc229). Later commits (REVIEW lane, Keep ##, gateway, docs) need no change for roots.

[2026-12-25T13:35:49Z · bob-cli-15o.1.land] Follow-up triage. FILED: bob-cli-16n (.1.1 #2, capture stores a dead area link from a choice rule; reproduced), bob-cli-16o (.1.5 #2, capture complete --help files a task; reproduced, and --dry-run does too), bob-cli-16p (.1.3 #1, area codes on the Record Card do nothing), bob-cli-16q (.1.2 #1, printed track order; confirmed in code only), bob-cli-16r (.1.5 #3, two vault reads in records new/update; counted with strace). All predate this epic. CORROBORATED: bob-cli-14e, the one failing macOS unit test, older than this epic. DECLINED: .1.4 #1, an unnamed library test that failed once: no test name survives and later runs and CI passed, so there is nothing to act on, and a match with bob-cli-hr is a guess. DECLINED: .1.7 #3, a minimum time on screen: the approved plan says a Return pressed while the preview is on screen files at once. DONE: .1.5 #1, five records instead of four: the switch moved all five.

[2026-12-25T13:35:54Z · bob-cli-15o.1.land] DISCOVERED ISSUE: .1.7 #2 is remaining epic work, not a follow-up. When the Mac app's dry run fails there is no preview snapshot, so submit() in CapturePanelModel.swift skips the read-first guard and runs the real capture, which can file an agent's answer nobody has seen. Only this epic's bare close makes that possible, and phase mac-capture promised never to file such an answer before its preview was on screen. Planned as a tale that also closes this epic.

[2026-12-25T19:55:14Z · bob-cli-15o.1.land--5] Mac fix: the panel never finishes a task with !note:id unless Bob has previewed that exact draft. Return asks for the preview once more, and captures nothing if that fails too. It lands on bob-mac-capture master as 'fix(capture): never finish a task whose preview failed', on top of a9de7354. Pre-landing macOS run 51835096189 is green on exactly those files (tree 0a2c4bd5), with all 25 CaptureQuestionPanelTests passing. The land agent verified the rest: see its landing and triage notes on this bead (scratch flow, live checks, all three hosts, docs, follow-ups bob-cli-16n to 16r, +1 on bob-cli-14e).

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15o.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15o.1.land.md) | [bob-cli-15o.1](bob-cli-15o.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@83dd04c`](https://github.com/bobs-org/bob-mac-capture/commit/83dd04c199d8224d8fdf4172c02c63d2b75a22ad) | fix(capture): never finish a task whose preview failed | [bob-cli-15o.1](bob-cli-15o.1.md) | 2026-12-25 14:56:28 EST |
| bob-cli--plans | [`bob-cli--plans@bc82169`](https://github.com/bobs-org/bob-cli--plans/commit/bc82169b1a4149d05633fbc078f0655fae4ddbd8) | docs(plans): mark the question root field epic done | [bob-cli-15o.1](bob-cli-15o.1.md) | 2026-12-25 14:56:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15o.1.2][1] | Epic notes | 1 |
| read-by | [agent:bob-cli-15o.1.4][2] | Parent epic context for phase bare-close | 1 |
| read-by | [agent:bob-cli-15o.1.5][3] | Need epic status and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15o.1.5/README.md

<!-- sase:referenced-by:end -->

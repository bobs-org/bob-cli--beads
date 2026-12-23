# Bead: bob-cli-133.1 — Make SASE completion appear, hold still and accept correctly in Obsidian and Capture

[Bead Pages](../README.md) / [bob-cli-133](README.md) / bob-cli-133.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.md) · **Assignee:** `bob-cli-133.1.land`
**Created:** 2026-12-22 12:06:50 EST · **Closed:** 2026-12-23 09:35:22 EST
**Plan:** [202612/recipe\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/recipe_completion.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-149][2] | Same Reading view renderer for sase recipes; a fix to the brackets touches the card code that phase built |
| related | [bead:bob-cli-14i][3] | The phase measured this as the tail of first menu opens in Mac Capture |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-149/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-14i/README.md

<!-- sase:links:end -->

## Description

Typing a letter after `#`, or typing `%`, inside a SASE recipe reliably shows the right sase lsp rows in both Obsidian and the Bob Mac Capture panel, including after `%m:<model>` on the same line and for input typed during startup. The menu stays steady while narrowing, skips prose fallbacks, applies only current edits, and leaves Return available on finished text.

## Notes

[2026-12-23T12:30:30Z · bob-cli-13b.land] DISCOVERED ISSUE: bob-cli-13b.4 #3. I verified that 562830e3 (bob-cli-133.1.5) added SaseCompletionRowsTests.testALongHeldListNarrowsWithinAFrame at Tests/CaptureCoreTests/SaseCompletionRowsTests.swift:219-231. Run 51292164084 on the Intel trial tree c54ef761 recorded 59.567148 ms against the hard 50 ms threshold for 1,700 rows. The same case passed in 51277228740, 51277243789 and 51289153597 on that tree. Intel was declined and Apple silicon passed, so this is a low-priority timing sensitivity. Please consider it when validating the menu budget and preserve functional and performance coverage. Evidence file:explicit:002e2194a767bd5691760aa7.

[2026-12-23T14:35:22Z · bob-cli-133.1.land] VERIFIED on 2026-12-23 at sase-core d471085c, bob-plugins f43c487b, bob-mac-capture 3373c733 and bob-cli e56547d7a.

STEP 1. Read all seven phases, their notes and the code of c93dba56, 88d01ee4, 9a94cb23, 838d92cc, 562830e3, f874cef9 and e56547d7a. Both reviewer decisions are honored: each app starts the server five seconds after launch, and the completion contract has its decision record. No phase left a NO COMMIT note. Reran both opt-in suites against athena's installed server with the fixed-server checks on: Node 85 of 85, Swift passes, no skips. The Swift lint, build and 3,982 portable tests pass. bob-sase CPU per edit is 1.8 to 2.2 ms, 2.1 to 4.9 ms with 1,700 held rows, gate 12.5 ms. Plugin validate passes. The two fixtures are byte-identical, and the vault's bob-sase matches the repository. Mac CI run 51338484205 is green for the panel code, and bob-cli CI is green on e56547d7a. Not rerun here: the real Obsidian script, Mac latency and the sase-core gate.

STEP 2. No integration edits were needed. The Mac New snippet card (3373c733) ends the recipe session and any waiting accept when it opens, and its text field can never be taken for the draft editor. I read that code; its own macOS CI run 51351188376 was still going at close. The TODO marks added to bob-sase (0561a9c9) do not touch completion.

PERFORMANCE TEST from bob-cli-13b.land (note 1): no change. testALongHeldListNarrowsWithinAFrame took 8 to 21 ms in eight Apple silicon CI runs and 11 to 13 ms on athena against its 50 ms limit. The one failure was on the declined Intel runner.

PLUGIN SUITE: 14,164 pass, 6 fail. d3570220 (bob-cli-13r.1.10) broke those 6. The same files pass at this epic's last plugin commit. Recorded on bob-cli-13r.1.

FOLLOW-UPS. New tasks: bob-cli-14i late sase lsp replies (.6 #2), 14j held Return submits when Bob is slow (.6 #6), 14k athena keyring out of descriptors (.3 #2), 14l flaky Refs scroll test (.6 #4), 14m pin the fixture hash (.7 #4), 14n opener takes the next block's closer (.4 #2). Added to existing tasks: 11l clippy config (.1 #1), np desktop bus (.3 #1), pg taskLinks timing (.3 #3), 10f cargo timeout (.4 #1). Declined as already fixed: the stale role test (.2 #1, by 38ee9bab), the panel closing its own menu (.5 #2, by f874cef9), the missed Mac budget and 5 s timeout (.5 #3, by f874cef9), the docs word budget (.6 #7, by 816e2bfd). Noted on 12h that this epic replaced the code behind that flake.

STILL OPEN FOR BRYAN: the Mac's sase server predates the fix. Run sase update there, reload Obsidian and restart Capture's SASE server. First menu open in Capture meets its 100 ms budget only at the edge; 14i is the cause.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-133.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.land/README.md) | [bob-cli-133.1](bob-cli-133.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@ab74339`](https://github.com/bobs-org/bob-cli--plans/commit/ab74339546521fd54a33d896eed33d88051b802f) | docs(plans): mark the recipe completion epic done | [bob-cli-133.1](bob-cli-133.1.md) | 2026-12-23 09:39:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-133.1.2][1] | Need the epic's phase layout and notes | 1 |
| read-by | [agent:bob-cli-13b.land][2] | Check ownership and duplicates for bob-cli-13b child proposals and CI waits | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md

<!-- sase:referenced-by:end -->

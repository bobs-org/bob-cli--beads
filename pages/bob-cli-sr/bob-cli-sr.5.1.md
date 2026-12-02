# Bead: bob-cli-sr.5.1 — Complete line-owned clipboard capture in grammar 41

[Bead Pages](../README.md) / [bob-cli-sr.5](bob-cli-sr.5.md) / bob-cli-sr.5.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-sr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.5.md) · **Assignee:** `bob-cli-sr.5.1.land`
**Created:** 2026-12-01 14:36:27 EST
**Plan:** [202612/capture\_clip\_grammar\_41.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_grammar_41.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_clip_grammar_41.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_grammar_41.md

<!-- sase:links:end -->

## Description

Complete bob-cli-sr.5 with per-line clip placement, one shared clipboard snapshot, atomic multi-site persistence, exact preview and anchor output, and a single grammar-40-to-41 cutover that preserves all previously supported contexts.

## Notes

[2026-12-02T06:20:59Z · bob-cli-sr.5.1.land] LANDING TRIAGE of PROPOSED FOLLOW-UPs: (1) 5.1.1#1 fmt/unused-import drift: declined, resolved (79633645 + later phases; CI lint green on 52db8a37, run 46819894733; noted on bob-cli-ss). (2) 5.1.3#1 clip-only drawer header refused: declined, resolved in 52db8a37 (verified '@work Fix issue\n- **Future Work** %c' files the clip as drawer entries). (3) 5.1.3#2 + 5.1.4#1 pomodoro_name_not_configured test isolation: declined, fixed by b46d23a9 (bob-cli-su landing); the CI meet_route 'pandoc command not found' failures from the same note filed as new task bob-cli-sy. (4) 5.1.3#3 --clip on multi-note reports %c copy: pre-existing, recorded as DISCOVERED ISSUE on active epic bob-cli-sr (belongs with sr.6). (5) 5.1.5#1 toggle/existing-snooze parse-vs-execute codes: recorded as DISCOVERED ISSUE on bob-cli-sr (breaks its same-coded-sentence rule). Lander discoveries not caused by this epic: notebook capture-parse emits no %c spans (pre-existing; DISCOVERED ISSUE on bob-cli-sr for sr.7); clipboard line carrying the global filter #task classified as a nested task by tidy (pre-existing; DISCOVERED ISSUE on bob-cli-sr, invariant 4). Remaining EPIC work found (planned as a landing tale): notebook new-note/list paths duplicate a child-line %c onto the parent; grammar-41 help/docs gaps.

[2026-12-02T07:23:06Z · bob-cli-sr.5.1.land] docs-check drift is pre-existing: on a clean checkout (stashed working tree) 
✅  DOCS CHECK
────────────────────────────────────────────────
docs-check: assemble and validate source context

docs-check: lint
warning: docs/develop/plugins/validation.md:1: budget: over budget at 8605 words (cap 8000 for develop/)
bob-docs lint: 1 warning(s)
docs-check: passed (lint)

docs-check: generated drift
Plugin documentation inventory is up to date.
out of date: docs/reference/glossary.md (run just docs-gen)
docs-check: FAILED (generated drift, exit 1) lint passes but generated drift fails for docs/reference/glossary.md (out of date). This tale leaves glossary.md untouched; its own pages (capture.md, capture-syntax.md, cli/capture.md) are lint-clean and drift-clean.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-sr.5.1.land.md) | [bob-cli-sr.5.1](bob-cli-sr.5.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`aa8c801`](https://github.com/bobs-org/bob-cli/commit/aa8c801a5e8692cbf6168501c53b982ad5b00a91) | fix(capture): stop notebook child-line %c duplicating onto the parent | [bob-cli-sr.5.1](bob-cli-sr.5.1.md) | 2026-12-02 02:30:27 EST |
| bob-cli | [`c9a7d72`](https://github.com/bobs-org/bob-cli/commit/c9a7d72cec3e10302476debf6db04ac11c1d275d) | docs(capture): finish grammar-41 clip help and docs | [bob-cli-sr.5.1](bob-cli-sr.5.1.md) | 2026-12-02 02:31:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.5.1.2][1] | Need human-readable DECISIONS section from epic | 2 |
| read-by | [agent:bob-cli-sr.5.1.5][2] | Need child epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.5.1.5/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-13d.1 — GMAIL review group, walked before NEW

[Bead Pages](../README.md) / [bob-cli-13d](README.md) / bob-cli-13d.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13d](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13d.md) · **Assignee:** `bob-cli-13d.1.land`
**Created:** 2026-12-22 14:21:37 EST · **Closed:** 2026-12-23 03:31:52 EST
**Plan:** [202612/gmail\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gmail_review_group.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/gmail_review_group.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gmail_review_group.md

<!-- sase:links:end -->

## Description

Email tasks that are due for review walk together in a GMAIL group, right after PRE and before NEW, in `]s`, the review footer, `bob freshness`, `bob walks` and Bob Mac Capture. No task becomes due or stops being due, every answer key does what it did before, and the envelope in the status bar stays as it is.

## Notes

[2026-12-23T08:31:52Z · bob-cli-13d.1.land] Verified. Read all five phases, their notes and commits (bob-cli 78ffda25f and 238b9d85d, bob-plugins 491886b7 and 0d00aeff, bob-mac-capture 790c7073) against the plan. The chosen decisions hold: stale = gmail, lanes = replied, and only the five allowed memory notes changed. No phase ended without its commit.

Checks on 2026-12-23: bob-cli CI is green at 238b9d85d; locally the freshness, walks and gmail tests pass, library and command-line. The GM vectors are byte-equal in both repos. bob-plugins at 80edc3bb: 14082 unit tests with 0 failures, 62/62 performance tests, manifests valid. On the real vault bob lists 63 due rows with one GMAIL row (job.md:38, a reply, base group TICKLER). The deployed plugins match the repo.

Integration: checked what landed since the epic began (clips, TODOs, questions, conflicts, agent walk) by log, diffs, and searches of all three repos for group lists, tier use and mail wires. None of it conflicts. Five bob-plugins preview and test files still listed nine groups; they now cover GMAIL, and both previews pass in Chromium in light and dark.

Follow-ups:
- 13d.1.1 #1, interim text in docs/freshness.md: done by 13d.1.5.
- 13d.1.1 #2, ambiguous staged_note_index import: new bob-cli-140.
- 13d.1.2 #2, task-tags test timeout: +1 on bob-cli-10f.
- 13d.1.4 #1, 12 n-create preview failures: reproduced, +1 on bob-cli-sh.
- 13d.1.4 #2, docs-check build limit: new bob-cli-141. Page word caps: +1 on bob-cli-zb.
- 13d.1.3 #3, configuration.md over its cap: declined, the page is now 5997 of 6000 words.

Not done: no check in a live Obsidian (steps for Bryan are in 13d.1.5 note 3). When 13d.1.5 looked, the Mac app predated 790c7073, so it paints a GMAIL-first s mark in the accent color until it is updated.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13d.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.land/README.md) | [bob-cli-13d.1](bob-cli-13d.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@96cc8d3`](https://github.com/bobs-org/bob-plugins/commit/96cc8d38ac9cdf2b3b634297f4754871e33b7aa1) | test(freshness): cover the GMAIL group in the walk previews and tests | [bob-cli-13d.1](bob-cli-13d.1.md) | 2026-12-23 03:33:18 EST |
| bob-cli--plans | [`bob-cli--plans@56fa538`](https://github.com/bobs-org/bob-cli--plans/commit/56fa538e322ea5eab0e0abdd520f12b25cf51e35) | chore(plans): mark the GMAIL review group plan done | [bob-cli-13d.1](bob-cli-13d.1.md) | 2026-12-23 03:33:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.land--4][1] | Check the GMAIL rollout order before deploying ledger-tools from master | 1 |
| read-by | [agent:bob-cli-13d.1.1][2] | Need the parent epic notes | 1 |
| read-by | [agent:bob-cli-13d.1.5][3] | Check epic notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-129.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.5/README.md

<!-- sase:referenced-by:end -->

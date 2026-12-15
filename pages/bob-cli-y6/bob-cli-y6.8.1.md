# Bead: bob-cli-y6.8.1 — Date marks show today's minute

[Bead Pages](../README.md) / [bob-cli-y6.8](bob-cli-y6.8.md) / bob-cli-y6.8.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.8.md) · **Assignee:** `bob-cli-y6.8.1.land`
**Created:** 2026-12-14 23:04:04 EST · **Closed:** 2026-12-15 00:36:12 EST
**Plan:** [202612/date\_mark\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/date_mark_minutes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/date_mark_minutes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/date_mark_minutes.md

<!-- sase:links:end -->

## Description

Fold each valid created_at / closed_at companion into its date's mark so today reads `+ 19:15` / `✓ 19:42` / `⊘ 08:03` in Live Preview, reading view, and Tasks results, with exact-minute tooltips, rollover, repair pills, and accessible names, while legacy lines render byte-identically; then deploy with `bob plugins sync`.

## Notes

[2026-12-15T05:36:12Z · bob-cli-y6.8.1.land] Landed. Verified both phases at their tips: bob-plugins 15221d09 (Live Preview: 136a minute model/lead/locator, 081 field end, 266b line plan with adjacent single-span and pair-linked separated folds, data-bob-date-instants repair exclusion, api.dateMarks additive time) and c6915da7 (136b carriers, 266c reading-view section-info resolution plus focus/touch tooltip, 267a synthesized Tasks row line with short-mode bucket rule, data-time/data-lead rollover); bob-cli e42e4c3e7 and 1b83084ed are docs only (date-marks.md, task-instants.md; no Cargo.toml/CHANGELOG edits, per decisions:bob-cli-releases-ride-a-daily-train). Read the source: every validity decision goes through taskInstants behind the /_at\s*::/i gate; legacy paths pass no options so keys stay byte-identical. Gates on current tips (bob-plugins c6915da7, bob-cli 8e9839b5f): npm test green (unit 12316 pass/0 fail, perf 48/48, build check, docs inventory); npm run docs:check green with BOB_CLI_DIR at bob-cli; just docs-check green including generated drift; all fragments <= 1000 lines (266: 966, 136-recurrence: 986). athena vault main.js/styles.css/manifest.json byte-identical to the build. Integration: commits since the epic began - bob-cli 644e50ec8 (y6.6 Rust lints/tidy/JSON; its task-instants.md §Rollout merges cleanly with this epic's display-reader bullet), ac58066d9 (glossary regen), 39ed61130, 222c6df27, 8e9839b5f; bob-plugins 84b96e1e (Align sheet) - none duplicates, conflicts with, or should consume the minute marks; nothing to change. Follow-ups: the only PROPOSED FOLLOW-UP (stale docs/reference/glossary.md, raised in y6.8.1.1 #1 and y6.8.1.2 #1) is declined as already fixed by ac58066d9; just docs-check now passes generated drift, so no task filed. epic-symbols: none. DT6 wording deviation from the parent plan (caret shows the other piece as an unflagged pill rather than both raw fields) is deliberate and documented in docs/date-marks.md.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.land/README.md) | [bob-cli-y6.8.1](bob-cli-y6.8.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@527e215`](https://github.com/bobs-org/bob-cli--plans/commit/527e215a05404df84c329131ac5854b43bca7dac) | chore(plans): mark the date-mark minutes epic done | [bob-cli-y6.8.1](bob-cli-y6.8.1.md) | 2026-12-15 00:37:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.8.1.2][1] | Need epic decisions and notes | 1 |
| read-by | [agent:bob-cli-y6.8.1.land][2] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:bob-cli-y6.land][3] | Need nested child epic scope, children, and landing notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-y6.8.1.2 — Reading view, Tasks results, rollover, and accessibility

[Bead Pages](../README.md) / [bob-cli-y6.8.1](bob-cli-y6.8.1.md) / bob-cli-y6.8.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.8.md) · **Assignee:** `bob-cli-y6.8.1.2` · **Size:** medium
**Created:** 2026-12-14 23:04:04 EST · **Closed:** 2026-12-15 00:21:34 EST
**Plan:** [202612/date\_mark\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/date_mark_minutes.md)

## Description

minute-rendered-views: fold valid companions in reading view (exact source line) and Tasks query results (carrier plus row line), relabel minute marks at midnight, make minute marks inspectable from keyboard and touch, finish the bob-cli and bob-plugins docs, and deploy.

## Notes

[2026-12-15T05:21:16Z · bob-cli-y6.8.1.2] PROPOSED FOLLOW-UP: regenerate bob-cli docs/reference/glossary.md — still stale on master (e42e4c3e7) from 72aec4e, so `just docs-check` and bob-plugins `npm run docs:check` fail only on "generated drift" (reproduced identically on the clean base tree; already proposed in bob-cli-y6.8.1.1 note #1). With `just docs-gen` applied temporarily, every bob-cli docs gate passed with this phase's docs, then the glossary was restored so it stays out of this change.

[2026-12-15T05:21:21Z · bob-cli-y6.8.1.2] NOTE for land agent: in reading view the Tasks plugin (8.6.0 inline renderer, always on, global filter #task) re-renders every #task row as li.plugin-tasks-list-item with full-mode date components, so most reading-view minute rows take the Tasks-results path (row line synthesized from the DOM); the section-info path covers task rows Tasks leaves alone. Carriers split each `::` with a .bob-date-instant-sep child so Dataview never pills them (textContent and copy stay byte-exact); an unconfirmed carrier therefore shows raw text, not a Dataview pill. Hosts still to `bob plugins sync`: apollo and the Mac (athena synced, vault files byte-identical to the build).

[2026-12-15T05:21:34Z · bob-cli-y6.8.1.2] VERIFIED: bob-plugins (on upstream 84b96e1e): npm run build; npm test green (unit 12316 pass/0 fail, perf 48/48); docs lint green with BOB_CLI_DIR at this bob-cli (only failure is the pre-existing glossary drift, reproduced on the clean base); bob plugins sync -p bob-ledger-tools deployed to athena (main.js/styles.css/manifest.json byte-identical). bob-cli: just docs-check lint green; full gate (build, lychee with fragments, search, tutorial, media, unit) green with the glossary regenerated temporarily; no Cargo.toml/CHANGELOG edits. New fragments 136b-date-mark-instant-carriers.js (carrier grammar/builder, `::` split, Tasks buckets), 266c-plugin-date-mark-instants-rendered.js (reading-view section-info resolution once per row per pass, focus/touch tooltip via displayTooltip/setTooltip with registerDomEvent on document plus popouts), 267a-plugin-date-marks-tasks-instants.js (row line `- [S] #task <desc> <suffix>`, short-mode bucket rule, confirm plus host minute); renderDateMarksIn wraps carriers and gives partners time/lead; decorateTasksResultDates applies per-host minute options; relabel passes data-time/data-lead (RO3-RO5); rendered minute marks get tabindex=0; CSS hides confirmed carriers with the clip pattern under body.bob-date-marks. Tests: scripts/test-ledger-tools-date-marks-minutes-rendered.cjs (33: RV1-RV3, T10-T18, RO3-RO5, AX1, grammar, buckets, CSS, resolver guard, no-:: HTML), mutation-checked. Docs: date-marks.md §Rendered views, §Tasks query results, §Rollover, §Minutes accessibility/copy, vectors T12 reworded plus T13-T18, RV1-RV3, RO4-RO5, AX1, two live-verification items; task-instants.md §Rollout readers and vector list; bob-plugins docs/bob-ledger-tools.md date-mark bullet.

## Dependencies

- **Depends on:** [bob-cli-y6.8.1.1](bob-cli-y6.8.1.1.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.8.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.2/README.md) | [bob-cli-y6.8.1.2](bob-cli-y6.8.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1b83084`](https://github.com/bobs-org/bob-cli/commit/1b83084ed42ca345b01116794f508c7a4caa5c6c) | docs(date-marks): pin minute carriers in reading view and Tasks results | [bob-cli-y6.8.1.2](bob-cli-y6.8.1.2.md) | 2026-12-15 00:22:51 EST |
| bob-plugins | [`bob-plugins@c6915da`](https://github.com/bobs-org/bob-plugins/commit/c6915da76057a3dd9aff9729f1fcbaf9bdb902cf) | feat(ledger-tools): show minute companions in reading view and Tasks results | [bob-cli-y6.8.1.2](bob-cli-y6.8.1.2.md) | 2026-12-15 00:23:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.8.1.1][1] | Check sibling phase status and notes | 1 |
| read-by | [agent:bob-cli-y6.8.1.2][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.8.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.land/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-y6.8.1.1 — Minute model, api option, and Live Preview folding

[Bead Pages](../README.md) / [bob-cli-y6.8.1](bob-cli-y6.8.1.md) / bob-cli-y6.8.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.8.md) · **Assignee:** `bob-cli-y6.8.1.1` · **Size:** medium
**Created:** 2026-12-14 23:04:04 EST · **Closed:** 2026-12-14 23:38:53 EST
**Plan:** [202612/date\_mark\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/date_mark_minutes.md)

## Description

minute-live-preview: add the minute-aware date-mark model (label, tooltip, lead line, data-time), the api.dateMarks time option, the companion locator, and Live Preview folding with adjacent and pair-linked reveal plus the companion repair flag; tests DT1-DT7, DN10-DN15, RA2; build, test, deploy.

## Notes

[2026-12-15T04:36:42Z · bob-cli-y6.8.1.1] PROPOSED FOLLOW-UP: bob-cli master 72aec4e left docs/reference/glossary.md stale — that commit ("docs(memory): describe the merged Outline in the prose glossary") edited a glossary memory strand without running `just docs-gen`, so bob-plugins `npm run docs:check` against the default cached bob-cli clone fails with "out of date: docs/reference/glossary.md". It is unrelated to date marks: the same gate passes with BOB_CLI_DIR pointed at a bob-cli at d68a131 plus this phase's docs. Fix: run `just docs-gen` on bob-cli master and commit the regenerated glossary.

[2026-12-15T04:37:09Z · bob-cli-y6.8.1.1] VERIFIED: bob-plugins (rebased onto upstream 2aa7b16c): npm run build; npm test green (unit 12260 pass/0 fail, perf 48/48); npm run docs:check green with BOB_CLI_DIR at this bob-cli; bob plugins sync -p bob-ledger-tools deployed to athena (vault main.js/styles.css byte-identical to the build). bob-cli: just docs-check green; no Cargo.toml/CHANGELOG edits. New fragments 136a-date-mark-minutes.js (lead text, strict time/lead, companion locator dateMarkInstantSources, dateMarkInstantOptions) and 266b-plugin-date-mark-instants.js (dateMarkLiveLinePlan); 081 field helper gained `end`; dateMarkModel gained options.time/lead (legacy byte-identical); data-time/data-lead on marks; api.dateMarks passes time (RA2). Tests: scripts/test-ledger-tools-date-marks-minutes.cjs (DT1-DT8, DN10-DN15, RA2, CSS, resolver-call guard, incremental line-attr replacement). NOTE for minute-rendered-views: the Live Preview line attribute data-bob-date-instants lists each folding companion key followed by its partner key (e.g. "closed_at completion created_at created"), because Dataview pills the *other* piece of a revealed pair — the partner too — so the CSS repair exclusion covers both; documented in docs/date-marks.md §Repair flag with new vectors DT8-DT11, DN16-DN17. Tasks-test titles renamed TQ1-TQ4. Fragments under cap (266: 933, 136-recurrence: 986).

[2026-12-15T04:38:53Z · bob-cli-y6.8.1.1] Closed by explicit `sase stitch create -B close` after create_commit landed e42e4c3e7 ("docs(date-marks): pin Live Preview minute folding, repair exclusion, and reveal"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-y6.8.1.1` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-y6.8.1.2](bob-cli-y6.8.1.2.md) ✓ · ⧖ 2026-12-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.8.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.1/README.md) | [bob-cli-y6.8.1.1](bob-cli-y6.8.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e42e4c3`](https://github.com/bobs-org/bob-cli/commit/e42e4c3e7814b620803d1d9796eb4a2ba86deffd) | docs(date-marks): pin Live Preview minute folding, repair exclusion, and reveal | [bob-cli-y6.8.1.1](bob-cli-y6.8.1.1.md) | 2026-12-14 23:38:17 EST |
| bob-plugins | [`bob-plugins@15221d0`](https://github.com/bobs-org/bob-plugins/commit/15221d09c83a8fc7a7010afd770ee55fe9948a89) | feat(ledger-tools): fold minute companions into Live Preview date marks | [bob-cli-y6.8.1.1](bob-cli-y6.8.1.1.md) | 2026-12-14 23:39:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.8.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.8.1.2][2] | Check sibling phase status and notes | 1 |
| read-by | [agent:bob-cli-y6.8.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.land/README.md

<!-- sase:referenced-by:end -->

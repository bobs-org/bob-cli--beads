# Bead: bob-cli-y6.4 — Native DQL datetime typing parity

[Bead Pages](../README.md) / [bob-cli-y6](README.md) / bob-cli-y6.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6r.plan.md) · **Assignee:** `bob-cli-y6.4` · **Size:** medium
**Created:** 2026-12-14 20:23:41 EST · **Closed:** 2026-12-14 21:41:50 EST
**Plan:** [202612/task\_birth\_close\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)

## Description

dql-datetime: make `bob query` treat `YYYY-MM-DDTHH:MM` values as real DateTimes (member access, datetime minus datetime as a Duration, mixed date comparisons) to match Dataview 0.5.68.

## Notes

[2026-12-15T02:41:24Z · bob-cli-y6.4] PROPOSED FOLLOW-UP: native DQL date literal forms — bare `date(2026-12-14)` silently evaluates 2026-12-14 as arithmetic (null), `date(2026-12-14T19:15)` and `dur(1 day)` fail to parse, and `date(today)`/`date(now)` shorthands return null; Dataview 0.5.68 parses these as literals (dateField/durationField + DATE_SHORTHANDS). Needs a lexer literal token.

[2026-12-15T02:41:30Z · bob-cli-y6.4] PROPOSED FOLLOW-UP: native `date("today")`/`date("now")` and file.ctime/mtime/cday use UTC (src/native/dataview/functions/scalar.rs date_from_text, index.rs system_datetime), so after 19:00 EST `date("today")` is tomorrow; Dataview uses local time. Should use Bob-local (configured timezone) like temporal.rs.

[2026-12-15T02:41:35Z · bob-cli-y6.4] PROPOSED FOLLOW-UP: native `TABLE WITHOUT ID ... FLATTEN` still emits the file-link id column in JSON values while headers omit it (reproduces on base tree 54f310a12: `TABLE WITHOUT ID T.text FROM "T" FLATTEN file.tasks AS T` -> headers [T.text], rows [link, text]).

[2026-12-15T02:41:40Z · bob-cli-y6.4] PROPOSED FOLLOW-UP: remaining native Dataview date-typing gaps vs 0.5.68 — bare `YYYY-MM` values (Dataview: date at the 1st), bracketed IANA zones `...T19:15:00[America/New_York]`, inline durations not normalized (`[e:: 10 days]` is P10D natively vs P1W3D), and null ordering (native sorts null last and `null < x` is false; Dataview orders null first).

[2026-12-15T02:41:50Z · bob-cli-y6.4] Native bob query now types YYYY-MM-DDTHH[:MM[:SS[.SSS][zone]]] values as DateTimes (new src/native/dataview/temporal.rs): wall-clock date/duration member access, Dataview date/duration +,-,*,/ table (Luxon 3.4.3 diff/plus/shiftTo/normalize/toISO port, Bob-local zone), chronological date and length-based duration comparison/sorting, date("...T19:15") keeps its time, dateformat reads wall clock. Verified: 11 temporal unit vectors cross-checked against Dataview 0.5.68 main.js evaluated in node (TZ=America/New_York), new parity fixture Instants/Companions.md + 2 dataview_parity tests (sorting, T.closed_at - T.created_at, T.created_at.hour, mixed date compare), docs/dataview.md section, just docs-check and just check (exit 0, 53 test binaries) on the final tree.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.4/README.md) | [bob-cli-y6.4](bob-cli-y6.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8b37b71`](https://github.com/bobs-org/bob-cli/commit/8b37b7140fb70022ed87992d8b9200effc926981) | feat(query): type minute datetimes like Dataview in native DQL | [bob-cli-y6.4](bob-cli-y6.4.md) | 2026-12-14 21:42:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-y6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->

# Bead: bob-cli-lr.6 — Install, apply, and prove Ava's birthday lands

[Bead Pages](../README.md) / [bob-cli-lr](README.md) / bob-cli-lr.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.4q.linker.w1` · **Assignee:** `bob-cli-lr.6` · **Size:** small
**Created:** 2026-11-15 12:24:27 EST · **Closed:** 2026-11-15 15:26:08 EST
**Plan:** [202611/gcal\_calendar\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gcal_calendar_marks.md)

## Description

live-acceptance: install the new bob and apply the chezmoi config on the hosts that hold the Google grant, then run doctor, calendars, list, a dry run, the real `-D yesterday` sync, and an idempotent rerun. Ava's birthday must land as exactly one marked all-day bullet.

## Notes

[2026-11-15T20:26:08Z · bob-cli-lr.6--1] Live acceptance green on athena and Mac: pull, just install, chezmoi apply (Birthdays row with cake mark), doctor (2 synced calendars), calendars, list, dry run, real -D yesterday sync, idempotent rerun all exit 0. Vault note 2026/20261114.md holds exactly one all-day bullet '- **all day** 🎂 Ava Birthday' (grep -c Ava = 1 on Mac, single line-27 match on athena). No epic-symbol leftovers.

## Dependencies

- **Depends on:** [bob-cli-lr.5](bob-cli-lr.5.md) ✓ · ⧖ 2026-11-15

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-lr.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lr.land/README.md

<!-- sase:referenced-by:end -->

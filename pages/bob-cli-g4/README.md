# Bead: bob-cli-g4 — Obsidian Ctrl+Enter deletes a closed timed Pomodoro whose links were all deferred; bob capture x keeps it with its minutes

[Bead Pages](../README.md) / bob-cli-g4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fl.land` · **Size:** small
**Created:** 2026-11-02 13:16:01 EST · **Closed:** 2026-11-04 17:55:52 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7q][1] | Adjacent cross-engine parity gap about deleting emptied Pomodoro entries (consumption paths); a fix for g4's close-deferral deletion should stay consistent with 7q's only-emptied rule |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7q/README.md

<!-- sase:links:end -->

## Description

Found by bob-cli-fl.5 (PROPOSED FOLLOW-UP note #1) and confirmed by the bob-cli-fl land agent. This predates bob-cli-fl. The epic's shared pomodoro_clock vectors only made it visible.

Ctrl+Enter in task-status-cycler and `bob capture x` disagree when a close defers every kept link. That happens when, for example, the only link is a not-started Event Task that gets deferred to the created MEET placeholder.

- **bob:** keeps the closed row with its minutes, `- [x] (**0800-0900** [t:: 60m]) — MEET`. See the vector `close-defers-not-started-off-clock` in tests/fixtures/pomodoro_clock/vectors.json.
- **Plugin:** deletes the closed entry. This follows its documented emptied-Pomodoro rule: bob-plugins docs/task-status-cycler.md says "A Pomodoro close whose children are all deferred `#` links deletes the closed entry instead of leaving it childless", and the code is the `deferredOnlyClose` / `deletedClosedEntry` path. The 60 recorded minutes vanish from the ledger.

The plugin's pomodoro_clock README already documents this as a deliberate difference, and its vector harness asserts only the deferral and the worked verdict.

Since decisions:off-clock-pomodoros-count-apart, recorded session time is meant to survive, whether worked or off the clock. Two writers that disagree about whether a closed session exists make Stats depend on which surface closed it.

Decide which behavior is canonical, which needs Bryan's call:
1. The plugin keeps the closed timed row, matching bob. Drop the special case from the README and assert the full `expected_day`.
2. bob deletes it, and the vector changes.

Then align both engines and docs (bob-plugins docs/task-status-cycler.md; bob-cli docs/capture.md closing section).

---

\## Bug

- **Location:** `bob-plugins plugins/task-status-cycler/src/060-pomodoro.js deferred-only close (deferredOnlyClose / deletedClosedEntry) vs bob-cli src/native/capture_pomodoro_close/ (keeps the row)`

Daily note: '- [ ] (**0800-0900** [t:: 60m]) — MEET' with only child '[[#^lunch]]', where '- [ ] #task **1000-1030** Lunch #untracked ^lunch' is an Event Task. At 09:00, 'bob capture x' leaves '- [x] (**0800-0900** [t:: 60m]) — MEET' and appends '- [ ] () — MEET' / '[[#^lunch]]' (vector close-defers-not-started-off-clock). Obsidian Ctrl+Enter on the same row deletes the closed entry and carries the link to the placeholder (plugins/task-status-cycler/scripts/fixtures/pomodoro_clock/README.md documents this).

60 worked (or off-clock) minutes disappear from the ledger and from bob stats whenever the close happens in Obsidian instead of bob capture.

## Notes

[2026-11-04T22:55:52Z · bob-cli-h8.8] Keep policy landed: task-status-cycler no longer deletes a closed timed row whose links all defer (removed deferredOnlyClose/deletedClosedEntry path in 060/135/137/170 + rebuilt main.js). Shared vector close-defers-not-started-off-clock now asserts the full expected_day byte-for-byte; docs updated. bob-plugins npm test 5448/5448 green, build:check + docs gates pass, vault synced.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-g4: Obsidian Ctrl+Enter deletes a closed timed Pomodoro whose links were all deferred; bob capture x keeps it with its minutes [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-h8.8][1] | Need g4 design: chosen close policy and shared vector | 1 |
| read-by | [agent:bob-cli-h8.land][2] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:research.3b.cdx][3] | Recheck final selected task statuses before writing ranked report | 2 |
| read-by | [agent:research.3b.final][4] | Verify current state, notes, and policy questions of top candidate beads for the consolidated ranking | 1 |
| read-by | [agent:research.3b.mus][5] | research top beads needs bead detail for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->

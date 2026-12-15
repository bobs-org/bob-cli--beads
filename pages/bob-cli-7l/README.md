# Bead: bob-cli-7l — Capture & consumption deletes emptied (even running) Pomodoros without reporting them

[Bead Pages](../README.md) / bob-cli-7l

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.4g.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4g.cld/README.md) · **Size:** medium
**Created:** 2026-10-14 10:27:22 EDT · **Closed:** 2026-10-14 15:18:14 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-2u][1] | Same pomodoro_blocks tracker: 2u covers a toggle move between entries that goes unreported; 7l covers consumption removals that go unreported |
| related | [bead:bob-cli-73][2] | Mac rendering of bob capture guard/consumption outcomes; the Mac preview needs 7l's structured report |
| related | [bead:bob-cli-7q][3] | bob-cli-7l fixed the same unreported/over-broad Pomodoro deletion for capture only; this extends it to the other consumption paths |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-2u/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-73/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7q/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/capture/project_deps.rs consume_live_links; src/native/capture/pomodoro_blocks.rs PomodoroBlockRef::removed; src/native/capture/dependencies.rs:2466`

Repro (throwaway vault; `.obsidian/plugins/obsidian-tasks-plugin/data.json` copied from ~/bob):

- `job.md`: `- [/] #task Do cleanup tasks! [created::2026-10-14] ^cleanup`
- `bob.md`: `- [ ] #task Ask Kelly for references! [created::2026-10-14] ^ask-kelly`
- `2026/20261014.md` `## Pomodoros`: a closed `🍅 [[job#^cleanup]]` entry, a **running** `- [ ] (**1010-1035** [t:: 25m]) — JOB` whose only child is `[[job#^cleanup]]`, and a `- [ ] () — BLOG` placeholder.

`BOB_NOW=2026-10-14T10:20 bob capture -b VAULT -f json --dry-run -- '&bob:ask-kelly @job+cleanup'`

- The JSON has no `pomodoro_blocks` key. The only signal is `warnings: ["removed 1 live Pomodoro link(s) to newly Blocked task(s)"]` plus `plan_budget.themes` dropping from 2 to 1.
- A live run deletes the running JOB session outright. Human output prints only the same one-line warning.
- Same result when the emptied entry is a future placeholder (`&bob:ask-kelly @job+other`).
- On the real vault, `bob capture --dry-run '&bob:star-block-capture @job_2026_apply_20+do-cleanup-tasks'` would delete today's running 1010-1035 JOB session, and the output does not say so.

Root cause:
- `consume_live_links` (`src/native/capture/project_deps.rs`:266-317) returns `PomodoroBlockRef::removed` refs.
- `PomodoroBlockRef::removed` (`src/native/capture/pomodoro_blocks.rs`:93-102) is documented to "never report the entry itself".
- The consumed links have no structured field; `plan_existing_task_dependencies` only pushes a warning (`src/native/capture/dependencies.rs`:2466-2473).
- Reconcile already reports the same pass as `consumed_blocked_references` (`docs/task-status-hooks.md` "Blocked task links are consumed").


- A `bob capture` `&` (and Bob Mac Capture, which renders bob's preview) can delete the running timed Pomodoro and remove Task Link subtrees with no visible preview.
- The proposed `*` capture syntax (research:202610/capture_star_blocks_syntax__cld.md) makes this the common case.
- Fix: report consumed links as a structured field (`{pomodoro, line, running, link, task}`), report emptied or removed entries (especially the running one) in `pomodoro_blocks` or an equivalent, and name the session in human output.

## Notes

[2026-10-14T19:18:14Z · bob-cli-7n.land] Fixed by epic bob-cli-7n phase consume (commit 1a074c6, 'fix(capture): consume blocked task links by identity'). The phase never closed this bead, so the bob-cli-7n land agent verified and closed it. Verified: consume_live_links matches by resolved identity via SnapshotCloseVault::from_planner. Capture deletes only the entries it emptied (PDL9), reports each consumed link as a consumed_links[] row, and reports each deleted entry, including a running one, in pomodoro_blocks with removed: true, role removed, and lines change: removed (PDL11). Human output names the session and suppresses the legacy warning, which stays in JSON warnings[]. ST3 (running entry's only child) and the & consume CLI tests pass. just check is green apart from one unrelated ETXTBSY flake.

## References

- file:explicit:ce5acc5d8f2ace3e7221e4c9
- file:explicit:42c32b47aa19f70256512305

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7l: Capture & consumption deletes emptied (even running) Pomodoros without reporting them [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep: duplicate check for bob-cli-2l/2u/4o | 1 |
| read-by | [agent:research.4g.final][2] | Confirm pre-existing issues and related epic cited by the capture * research reports | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4g.final/README.md

<!-- sase:referenced-by:end -->

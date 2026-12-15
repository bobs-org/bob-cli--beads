# Bead: bob-cli-oh — bob capture -X on one of two ID-less dependents panics: tracked task headline is not a task (task\_blocks.rs:587)

[Bead Pages](../README.md) / bob-cli-oh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-oe.land` · **Size:** large
**Created:** 2026-11-20 21:28:41 EST · **Closed:** 2026-11-27 18:52:23 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-oe][1] | Found during the bob-cli-oe landing review; the epic's JS4-style vectors for ID-less rows are blocked by this panic |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-oe/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/capture/task_blocks.rs:587 (tracked-task loop, debug_assert + continue)`

Found by the bob-cli-oe land agent while verifying bob-cli-oe.1 (the reviewer's probe, independently reproduced on bob-cli master 8f703ccb with a debug build).

1. Use a scratch vault with the Tasks plugin global filter `#task`, statuses ` `, `x`, `*`, `?`, `/`, `-`, a `sase.md` holding `- [ ] #task Bar [id:: bar] ^bar`, and a daily note `20261005.md` whose `## Pomodoros` has an open entry linking `[[sase#^bar]]`.
2. Write `deps.md` with two ID-less Blocked dependents:
   \```
   - [?] #task Alpha [dependsOn:: bar]
   - [?] #task Beta [dependsOn:: bar]
   \```
3. Run `BOB_DAY_FILE=<vault>/20261005.md BOB_NOW="2026-10-05 09:30:00" target/debug/bob capture -b <vault> -f json -X 1=why -- '!sase:bar'`.

Result: the debug build panics with `thread 'main' panicked at src/native/capture/task_blocks.rs:587:21: tracked task headline is not a task`, and the vault is unchanged. Without `-j` it reproduces the same way, so it is not from the jump-offer work. The code is `debug_assert!(false, ...)` followed by `continue` in the tracked-task loop (blame 00d49417e). The offer-close (`-X`) writer that triggers it arrived with efbe3470. In release builds the assert is compiled out, so that tracked task block is skipped silently.


Canceling one of two ID-less successor offers in one note (`-X`, or the Obsidian/Mac Cancel verdict that maps to it) crashes every debug build and test. In release builds it silently skips the tracked task's block handling, so a Cancel Log or block move can be dropped or misplaced. It also blocks writing a JS4-style jump vector for ID-less rows.

## Notes

[2026-11-27T23:52:23Z · bob-cli-re.land] Fixed by d117d288 (bob-cli-re.3): TaskBlockTracker::track_successor_post_pass (src/native/capture/task_blocks.rs) forwards tracked task roots across the offer-verdict post-pass by same-indentation task ordinal, called from plan.rs around plan_offer_verdict_post_pass. The re.3 worker verified but left this task open; bob-cli-re.land closed it after re-verifying on HEAD befff97c: the bead's exact scratch-vault repro (debug build, BOB_NOW 2026-10-05 09:30, -X 1=why '!sase:bar') exits 0 with no panic for both --dry-run (vault bytes unchanged) and the real run; deps.md gets Alpha [-] with its CANCEL LOG child and Beta recovered to [ ] at line 4; task_blocks report deps.md:1 (3 lines) and deps.md:4, matching the written bytes. CLI regressions SV17 (no -j), SV18 (duplicate titles with -j 2), and SV19 (reversed selection) in tests/cli/capture/successor_verdicts.rs pass; just check ToolRun 3e3363c1bc5be7ca25a74629f5b91edc exits 0 on befff97c.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-oh: bob capture -X on one of two ID-less dependents panics: tracked task headline is not a task (task_blocks.rs:587) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-r8.land][1] | Review new and highest-priority remaining task scopes for the next burn-down | 2 |
| read-by | [agent:bob-cli-re.3][2] | Need the original task reproduction and notes for this phase | 1 |
| read-by | [agent:bob-cli-re.land][3] | Confirm task status for epic landing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r8.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-re.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-re.land/README.md

<!-- sase:referenced-by:end -->

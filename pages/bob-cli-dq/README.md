# Bead: bob-cli-dq — Capture status rewrites of a task inside today's ## Pomodoros trip PomodoroBlockTracker's vanished-entry guard (debug panic, release drops pomodoro\_blocks)

[Bead Pages](../README.md) / bob-cli-dq

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-dl.land` · **Size:** medium
**Created:** 2026-10-28 13:43:39 EDT · **Closed:** 2026-11-17 21:00:11 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-dl][1] | Cancel-label capture commits on an in-section source are one trigger of this guard |
| related | [bead:bob-cli-qa][2] | Closed sibling defect in the same PomodoroBlockTracker guard family (vanished-entry debug_assert); its fix shape may inform this one |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-dl/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-qa/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-dl.3 (capture-cancel phase, PROPOSED FOLLOW-UP note #2); reproduced independently by the bob-cli-dl land agent on bob-cli master 03493169.

Rewriting a task line that lives inside today's `## Pomodoros` section (an open `- [ ] #task ...` entry flipped to `[-]` / `[x]`, or any status flip) makes `PomodoroBlockTracker` treat the pre-write entry as vanished without a ref. Debug builds hit `debug_assert!(false, "pomodoro entry vanished without a ref")` at `src/native/capture/pomodoro_blocks.rs:859` and exit 101; release builds drop the `pomodoro_blocks` preview silently (writes are still correct).

Repro (scratch vault, debug build):

\```sh
D=$(mktemp -d); mkdir -p $D/vault
printf '# 2026-10-28\n\n## Pomodoros\n\n- [ ] #task Day task ^daytask\n' > $D/vault/2026-10-28.md
printf -- '- [ ] #task Other ^other\n' > $D/vault/b.md
printf 'relations:\n  cancel_labels:\n    - duplicate of\n' > $D/config.yml
BOB_DIR=$D/vault BOB_DAY_FILE=$D/vault/2026-10-28.md BOB_NOW='2026-10-28 10:00:00' BOB_CONFIG_FILE=$D/config.yml \
  target/debug/bob capture --dry-run -- '@2026-10-28+daytask ~b:other|"duplicate of"'
\# thread 'main' panicked at src/native/capture/pomodoro_blocks.rs:859:9: pomodoro entry vanished without a ref (exit 101)
\```

The same command against the installed release bob prints ok with `"pomodoro_blocks": null`. The phase agent also reproduced it with a non-cancel status gesture on an in-section task (`@day+daytask` toggle), so every status-changing capture gesture shares the guard. The cancel-label commit is only one more caller.

Root cause: the tracker diffs pre/post Pomodoro entries and expects any pre-entry whose line no longer matches to carry an explicit block ref; an in-place status rewrite of a task line scanned as a section entry has none. Fix direction: give status rewrites an explicit block ref, or carve task-line rewrites out of the vanished-entry guard; add a CLI test with a source task inside `## Pomodoros`.

---

\## Bug

- **Location:** `src/native/capture/pomodoro_blocks.rs:859 (PomodoroBlockTracker vanished-entry guard)`

Proposed by bob-cli-dl.3 (capture-cancel phase, PROPOSED FOLLOW-UP note #2); reproduced independently by the bob-cli-dl land agent on bob-cli master 03493169.

Rewriting a task line that lives inside today's `## Pomodoros` section (an open `- [ ] #task ...` entry flipped to `[-]` / `[x]`, or any status flip) makes `PomodoroBlockTracker` treat the pre-write entry as vanished without a ref. Debug builds hit `debug_assert!(false, "pomodoro entry vanished without a ref")` at `src/native/capture/pomodoro_blocks.rs:859` and exit 101; release builds drop the `pomodoro_blocks` preview silently (writes are still correct).

Repro (scratch vault, debug build):

\```sh
D=$(mktemp -d); mkdir -p $D/vault
printf '# 2026-10-28\n\n## Pomodoros\n\n- [ ] #task Day task ^daytask\n' > $D/vault/2026-10-28.md
printf -- '- [ ] #task Other ^other\n' > $D/vault/b.md
printf 'relations:\n  cancel_labels:\n    - duplicate of\n' > $D/config.yml
BOB_DIR=$D/vault BOB_DAY_FILE=$D/vault/2026-10-28.md BOB_NOW='2026-10-28 10:00:00' BOB_CONFIG_FILE=$D/config.yml \
  target/debug/bob capture --dry-run -- '@2026-10-28+daytask ~b:other|"duplicate of"'
\# thread 'main' panicked at src/native/capture/pomodoro_blocks.rs:859:9: pomodoro entry vanished without a ref (exit 101)
\```

The same command against the installed release bob prints ok with `"pomodoro_blocks": null`. The phase agent also reproduced it with a non-cancel status gesture on an in-section task (`@day+daytask` toggle), so every status-changing capture gesture shares the guard. The cancel-label commit is only one more caller.

Root cause: the tracker diffs pre/post Pomodoro entries and expects any pre-entry whose line no longer matches to carry an explicit block ref; an in-place status rewrite of a task line scanned as a section entry has none. Fix direction: give status rewrites an explicit block ref, or carve task-line rewrites out of the vanished-entry guard; add a CLI test with a source task inside `## Pomodoros`.


Debug builds and CLI tests panic (exit 101); release capture output silently omits pomodoro_blocks for the gesture, so Mac previews lose the Pomodoro block.

## Notes

[2026-11-18T02:00:11Z · bob-cli-my.2] ledger-identity dq: status rewrites of #task rows inside ## Pomodoros no longer trip PomodoroBlockTracker. Fix skips non-session entries (no placeholder/time-range) in autodetect post+vanished loops (src/native/capture/pomodoro_blocks.rs). Verified: debug dry-run of exact cancel-label draft '@2026-10-28+daytask ~b:other|duplicate of' exits 0 with BUILD session byte-identical and pomodoro_blocks empty; ordinary '!2026-10-28:daytask' completes to [x] with BUILD unchanged. New CLI tests: cancel_label_on_task_inside_pomodoros_keeps_session_identity, complete_task_inside_pomodoros_keeps_session_identity (tests/cli/capture/relation_successors.rs). Focused suites pass: capture::relation_successors, capture::relations_complete.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dq: Capture status rewrites of a task inside today's ## Pomodoros trip PomodoroBlockTracker's vanished-entry guard (debug panic, release drops pomodoro_blocks) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1bf][1] | Ranking the most impactful open task beads for an impact-ranking research report | 1 |
| read-by | [agent:bob-cli-hj.land][2] | Need the candidate report to judge duplicate for bob-cli-hj follow-up triage | 1 |
| read-by | [agent:bob-cli-mr.land--2][3] | Need T2 candidate status | 3 |
| read-by | [agent:bob-cli-my.2][4] | Need scope and notes for ledger-identity phase | 1 |
| read-by | [agent:bob-cli-my.land][5] | Review all original task notes at landing | 2 |
| read-by | [agent:bob-cli-q5.1.1.land][6] | Check whether the x=build non-entry-headline panic shares root cause | 1 |
| read-by | [agent:bob-cli-re.4][7] | Need sibling PomodoroBlockTracker vanished-entry fix shape | 1 |
| read-by | [agent:research.3b.cdx][8] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |
| read-by | [agent:research.3b.final][9] | Check scope, repo location and conflict surface of contested candidates for the consolidated ranking | 1 |
| read-by | [agent:research.3b.mus][10] | research top beads needs bead detail for ranking | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1bf/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hj.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-mr.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-my.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.1.1.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-re.4/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->

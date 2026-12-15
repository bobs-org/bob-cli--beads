# Bead: bob-cli-ht — x= past record trips PomodoroBlockTracker's rewritten-headline debug assert and reports the pre-rename name when plan.default\_type renames the entry

[Bead Pages](../README.md) / bob-cli-ht

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-hj.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hj.land/README.md) · **Size:** large
**Created:** 2026-11-06 07:40:39 EST · **Closed:** 2026-11-17 21:00:24 EST

## Description

\## Bug

- **Location:** `src/native/capture/pomodoro_blocks.rs:864 (rewritten-headline guard) via src/native/capture/pomodoro_past.rs record + open-name agreement`

Found by the bob-cli-hj land agent on master 7825a98f (debug build) while checking the epic's open-case examples against Bryan's real config. It reproduces with this two-key config:

\```sh
D=$(mktemp -d); mkdir -p $D/vault/2026
printf 'plan:\n  default_type: CHORE\ntypes:\n  CHORE: magenta\n  READ: green\n' > $D/config.yml
printf '## Tasks\n\n- [ ] #task First [created::2026-11-01] ^t1\n- [ ] #task Second [created::2026-11-01] ^t2\n' > $D/vault/bob.md
printf '## Pomodoros\n- [x] (**0730-0800** [t:: 30m]) — PLAN\n- [x] (**0830-0900** [t:: 30m]) — BUILD\n- [ ] () — CHORE\n\t- [[bob#^t1]]\n- [ ] () — READ\n\t- [[bob#^t2]]\n' > $D/vault/2026/20261104.md
BOB_CONFIG_FILE=$D/config.yml BOB_DIR=$D/unused BOB_NOW='2026-11-04 09:13:00' BOB_DAY_FILE=$D/vault/2026/20261104.md \
  target/debug/bob capture -b $D/vault -- 'x=read2'
\# thread 'main' panicked at src/native/capture/pomodoro_blocks.rs:864:21: rewritten pomodoro headline has no ref
\```

The debug panic also hits `x=read4~`, `x=read2~2 x=fix`, and `x=email1 x=read2~2+`, so pinned and unpinned past records both trip it. With a close part (`x=read2=!1`, `x=read2~=!1`) there is no panic, but the output says `recorded READ 0905-0915 · from READ` while the ledger row is written as `- [x] (**0905-0915** [t:: 10m]) — CHORE`. The READ placeholder's only Task Link is the untyped `^t2`, whose effective type is CHORE through `plan.default_type`, so the open-name agreement renames the recorded entry. Without the config (`BOB_CONFIG_FILE` missing) every command records READ correctly and does not panic.

Likely cause: the past record's name-agreement retitle rewrites the recorded entry's headline after (or as) it moves for chronological filing. `PomodoroBlockTracker` then finds a rewritten headline with no block ref and hits the `debug_assert!(false, "rewritten pomodoro headline has no ref")` arm. Two things to fix: the tracker needs a ref for this rewrite, and the summary/JSON `name` must report the name the row was actually written with, or the rename must not happen when the user selected the entry by name. Which one is right depends on decisions:open-pomodoro-names-follow-task-links. Add a CLI test with a config that sets `plan.default_type`.


Debug builds (every `cargo test` CLI run and agent smoke runs) exit 101 on an ordinary `x=name` record whenever the selected placeholder links only untyped tasks and `plan.default_type` differs from its name. In release builds the block preview is silently forced to "unchanged". Both builds tell the user they recorded READ when the ledger now says CHORE.

## Notes

[2026-11-18T02:00:24Z · bob-cli-my.2] ledger-identity ht: x= past record under plan.default_type renames READ to CHORE via open-name agreement. Fix preserves explicit PomodoroBlockRef identity through chronological filing by remapping the created continuation through drain+insert (file_recorded_block now takes old_next and returns new_next; caller maps instead of by-name find which stole an earlier same-name placeholder) and derives past/JSON names from the filed row (settled CHORE, close keeps pomodoro_name READ vs closed_name CHORE). Verified: debug dry-run 'x=read2' exits 0, human 'record CHORE 0905-0915 from READ line 4, next CHORE line 8', JSON pomodoro_name/name CHORE, task_line CHORE, blocks recorded(changed before READ)+next(added) with no unchanged fallback; segment-pinned x=read2~2, chained x=chore1+x=read2, close-part x=read2=!1 all report CHORE. New test: ledger_identity_reports_settled_name_and_keeps_next_identity (tests/cli/capture/pomodoro_past.rs). Focused suites pass: pomodoro_past, pomodoro_past_segment, pomodoro_name, pomodoro_close.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ht: x= past record trips PomodoroBlockTracker's rewritten-headline debug assert and reports the pre-rename name when plan.default_type renames the entry [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-mr.land--2][1] | Need T2 candidate notes and triage | 3 |
| read-by | [agent:bob-cli-my.2][2] | Need scope and notes for ledger-identity phase | 1 |
| read-by | [agent:bob-cli-my.land][3] | Review all original task notes at landing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-mr.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-my.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md

<!-- sase:referenced-by:end -->

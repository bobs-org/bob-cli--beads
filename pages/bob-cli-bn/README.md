# Bead: bob-cli-bn — Start-name again rows list a repeated completed Pomodoro name at its first-seen position, not newest-first

[Bead Pages](../README.md) / bob-cli-bn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-bc.land` · **Size:** small
**Created:** 2026-10-24 16:10:54 EDT · **Closed:** 2026-10-26 08:22:07 EDT

## Description

Proposed by bob-cli-bc.4 note #8 (PROPOSED FOLLOW-UP, Pomodoro themes epic `suggest` phase); triaged by the bob-cli-bc land agent.

Root cause (verified by reading source at master 7e41788c): `today_start_rows` in `src/native/capture_complete/pomodoros.rs` (lines ~274-291) collects completed entries into `again_entries`, and when a key repeats it replaces the entry *in its first-seen vector slot* (`again_entries[position] = entry`) before the vector is reversed. For a day whose completed Pomodoros are A, B, A (in ledger order), the vector ends as [A(latest), B] and `reverse()` yields [B, A], so the start-name menu (`=#`) offers B before A although A is the most recent session. The logic dates from fa717730d (2026-10-03); bc.4 deliberately preserved Today ordering as PT7 requires, so this is not caused by the themes epic.

Fix: when a repeated key is seen, remove the old slot and push the newer entry (or sort `again` rows by latest occurrence), so `again` rows are newest-first. Add a regression test with a completed A, B, A ledger asserting A precedes B in both `bob capture-complete` (pomodoro_start_name) JSON and the shell presenter. Check the shared menu vectors in tests/fixtures/pomodoro_themes/vectors.json (and the byte-identical bob-plugins copy) still pass or are updated together.

---

\## Bug

- **Location:** `src/native/capture_complete/pomodoros.rs::today_start_rows`

Today's ledger has completed Pomodoros named A, then B, then A again; run bob capture-complete -c 2 -f json -- '=#' and see the again rows list B before A, although A is the most recent session.

The most recent completed name sinks below an older one in the Mac Capture, zsh/bash, and Obsidian start-name menus, so re-starting the session you just finished takes extra navigation.

## Notes

[2026-10-26T12:22:07Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.land] Fixed in bob-cli a8ef1718 (batch 11 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.5): today_start_rows removes a repeated completed key's old slot and pushes the newer entry before reversing, so again rows list newest-first; Today ordering (PT7) is unchanged. Regression test pomodoro_start_name_orders_repeated_completed_names_newest_first covers an A, B, A ledger in capture-complete JSON and the shell presenter rows; it failed on the old code. No plugin mirror orders again rows, and the vectors.json menu vectors were unchanged, so bob-plugins needed no change. Lander re-ran the test on master 4ee76d11 (pass); just check passed (exit 0).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-bn: Start-name again rows list a repeated completed Pomodoro name at its first-seen position, not newest-first [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.5][1] | need bug details for start-name-again-order | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][2] | Landing batch 11: verify target task scope before closing | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.land][3] | Batch-11 phase scope and baseline for the successor epic plan | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.land.md

<!-- sase:referenced-by:end -->

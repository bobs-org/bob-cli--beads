# Bead: bob-cli-pe — Task-list child lines open no &/\*/~/@ picker and capture-parse reports no needs, though bob capture accepts the modifier

[Bead Pages](../README.md) / bob-cli-pe

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-on.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.6.1.land.md) · **Size:** medium
**Created:** 2026-11-22 07:10:44 EST · **Closed:** 2026-12-12 15:04:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-on.6.1][1] | Proposing bead: its land agent found this while lifting the two-level cap; the shared admission helper req_bullets::admitted_authored_lines is the place list-item child lines are classified |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-on/bob-cli-on.6.1.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/capture_language/completion.rs completion_field_at_with child-line branch (has_previous_first_level_authored_item); tokens.rs parent_task_selector_tokens; capture-parse needs for list items`

In a vault with `work.md` holding `- [ ] #task Other work ^wo` (on master 2f4fef6d and with the bob-cli-on.6.1 landing applied):

1. `bob capture-complete -f json -c <end> -- $'@work\n- task one\n  - note &wo'` returns `"context": null` with no candidates. The same is true for `*wo`, `~wo`, and `@wo` on the list item's child line, and for a requirement child (`  - [ ] r1 &wo`). The list bullet's own line (`- task one &wo`) does open `task_dependency`.
2. `bob capture-parse -f json -- $'@work\n- task one\n  - note &wo'` emits an `interactive_placeholder` span for `&wo` but reports `"needs": []`.
3. `bob capture --dry-run -f json -- $'@work\n- task one\n  - note &wo'` refuses with "prerequisite selection is incomplete: finish typing the `&note:block-id` modifier". The completed form `  - note &work:wo` is accepted and writes `[dependsOn:: work__wo]`.

So the child-line modifier is valid in execution, but the editor gets no picker and no `needs` entry. The Mac editor cannot complete it.

Likely root cause (completion half): `completion.rs::completion_field_at_with`'s child-line branch drops any nested line with no earlier first-level authored line (`has_previous_first_level_authored_item`). A task-list item's child lines all sit at raw level 2 (the bullet itself is the item line), so every one of them reads as an orphan. `tokens.rs::parent_task_selector_tokens` has the same orphan guard. The `needs` half (placeholder without a need) is unexamined.


Bob Mac Capture and any `capture-complete` client: typing `&`, `*`, `~`, or `@` on a note or requirement under a task-list bullet opens no picker, and `capture-parse` gives no `needs` entry to drive one. The user must type the complete `&note:block-id` by hand. Pre-existing: free-level list child lines behave the same on the pre-landing baseline, so this is not caused by epic bob-cli-on.6.1.

## Notes

[2026-12-12T20:04:47Z · bob-cli-x9.5] Fixed in phase bob-cli-x9.5. Before (a3a3be09): '@work' / '- task one' / '  - note &wo' gave capture-complete context null and capture-parse needs []; 9 new unit tests failed that way. After: &, *, ~, ~~, @ and + on note, requirement, and deeper requirement children (LF and CRLF) open the same picker, rows, and owner as under an ordinary task, and &, *, ~ report task_dependency, blocked_task, relation_target, or relation_label until complete. Real orphans still get nothing. 21 drafts written with both binaries produced identical vault files. just check and docs-check pass.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-pe: Task-list child lines open no &/*/~/@ picker and capture-parse reports no needs, though bob capture accepts the modifier [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.5][1] | Confirm the task bead is still unowned and open before closing it | 2 |
| read-by | [agent:research.6i.cdx][2] | Record current statuses for the independent top-ten recommendation | 2 |
| read-by | [agent:research.6i.final][3] | Lead researcher: verify status/size of candidate beads for consolidated bug-fix ranking | 2 |
| read-by | [agent:research.6i.grk][4] | Verify next-tier product-bug beads for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->

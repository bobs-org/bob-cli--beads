# Bead: bob-cli-27.4.1 — Reorder the adjustment notification test calls

[Bead Pages](../README.md) / [bob-cli-27.4](bob-cli-27.4.md) / bob-cli-27.4.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-27.land` · **Assignee:** `bob-cli-27.4.1` · **Size:** small
**Created:** 2026-09-26 20:02:59 EDT · **Closed:** 2026-09-26 20:15:41 EDT
**Plan:** [202609/fix\_mac\_adjust\_notification\_tests.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/fix_mac_adjust_notification_tests.md)

## Description

fix_calls: put relativeTarget last on the two new NotificationServiceTests capture() calls so Swift accepts them, and confirm the macOS CI test step for that commit is green.

## Notes

[2026-09-27T00:15:41Z · bob-cli-27.4.1] Reordered relativeTarget last on both pomodoro-adjust capture() calls (07cf3cb); fixed mixed-adjust preview test to assert previewResults instead of previewResult?.normalizedCaptures which is definitionally [first] (1856699). macOS CI run 36281769085 green: format, build, test (525 tests), bundle, smoke, install/reinstall all pass.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-27.4.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-27.4.1/README.md) | [bob-cli-27.4.1](bob-cli-27.4.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@07cf3cb`](https://github.com/bobs-org/bob-mac-capture/commit/07cf3cbeeb6da848cefe1bac04f229d7a6666d11) | fix(tests): pass relativeTarget last in pomodoro-adjust capture calls | [bob-cli-27.4.1](bob-cli-27.4.1.md) | 2026-09-26 20:04:42 EDT |
| bob-mac-capture | [`bob-mac-capture@1856699`](https://github.com/bobs-org/bob-mac-capture/commit/18566990c6368841c67eecfef393dafe1c0fa589) | fix(tests): assert mixed adjust preview against previewResults | [bob-cli-27.4.1](bob-cli-27.4.1.md) | 2026-09-26 20:11:55 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-27.4.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-27.4.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-27.4.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-27.4.land/README.md

<!-- sase:referenced-by:end -->

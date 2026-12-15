# Bead: bob-cli-73 — Bob Mac Capture renders bob capture link\_guard results for Blocked link targets

[Bead Pages](../README.md) / bob-cli-73

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6u.land` · **Size:** medium
**Created:** 2026-10-12 18:02:53 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-76][1] | 73 is another Bob Mac Capture rendering change for bob capture project-blocking results |
| related | [bead:bob-cli-7f][2] | Adjacent Mac capture link-guard rendering; the lint break is in the toggle-presentation fixtures, not the missing renderer |
| related | [bead:bob-cli-7l][3] | Mac rendering of bob capture guard/consumption outcomes; the Mac preview needs 7l's structured report |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-76/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7f/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7l/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

In bob-mac-capture, render the capture result's additive link_guard object ({reasons[], promoted[], detail}) for @r+id!, @r:id, ensure-next and close-link gestures, and for new tasks captured unlinked into a Blocked state. Show 'Not linked: <reasons> · promoted <ids>' instead of a link confirmation. The bob-side output must stop claiming a link in existing fields; that part is tracked as remaining bob-cli-6u landing work.

Swift change in the linked bob-mac-capture repo, outside bob-cli-6u's plan. The plan's cli-capture-links step 6 says to record a Bob Mac Capture follow-up when capture output semantics change.

## Notes

[2026-10-12T22:59:21Z · bob-cli-6u.18.3] CLI output contract from bob-cli-6u.18.3: inspect kind, toggle_direction, block_link, day_file, pomodoro_link_action, and link_guard. A consumed Pomodoro-link gesture emits kind="link_guard" and its link_guard result, omitting day_file, block_link, creates_pomodoro, and pomodoro_link_action. Consumed task-toggle/ensure-next output omits toggle_direction and block_link; toggle_behavior can remain for ensure-next, and day_file appears only when existing links were removed. Unknown kind should render without a link-success claim.

[2026-10-13T00:41:38Z · bob-cli-6u.18.7.2] CLI capture JSON contract update: consumed standalone @route:id now uses kind="link_guard" and adds top-level removed_pomodoro_links plus day_file when live links were removed. Native rendering should keep using link_guard.detail/reasons/promoted for status and may read the cleanup count/path; these fields are omitted when no link cleanup occurred.

[2026-10-23T21:19:23Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): mostly done by bob-cli-7b.3 (bob-mac-capture 8f89423, 7b87f79). CaptureLinkGuardPresentation shows Not linked / Would not link with bob's detail for kind link_guard and directionless toggles. Remaining gap: bob also emits link_guard on new-task captures (src/native/capture/plan.rs:1319, 1712), and the Mac presentation returns nil for other kinds, so new tasks captured unlinked into Blocked render nothing. Remaining scope is that new-task case.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-73: Bob Mac Capture renders bob capture link_guard results for Blocked link targets [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-6u.18.3][1] | Need the existing Bob Mac Capture follow-up bead before recording the output fields its renderer should inspect | 1 |
| read-by | [agent:bob-cli-7d.land][2] | Need whether the Mac link-guard render task already covers the Swift literal failure | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][4] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6u.18.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7d.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->

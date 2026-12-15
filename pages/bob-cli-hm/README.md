# Bead: bob-cli-hm — Point Apollo recovery runbook at doctl\_login

[Bead Pages](../README.md) / bob-cli-hm

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.18z--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.18z.md) · **Size:** small
**Created:** 2026-11-05 18:22:15 EST

## Description

After 18w.f0's apollo/recovery.md lands on tailnet's default branch, update One-time authentication to lead with doctl_login and describe its checks for the eight scopes, No expiry, and Apollo visibility. Keep the scope list and manual doctl auth init fallback, add bare doctl_login to Agent policy, and run prettier --check README.md apollo/recovery.md; do not edit tailnet memory because memory_tailnet was declined.

---

\## Feature proposal

Point Apollo's recovery runbook at doctl_login after apollo/recovery.md lands.

The approved plan cannot edit a runbook file that has not landed from 18w.f0, so the doc change must wait for that prerequisite. The follow-up is limited to the runbook; the reviewer declined the tailnet memory edit.

## References

- [plan:202611/doctl\_login\_script.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/doctl_login_script.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-hm: Point Apollo recovery runbook at doctl_login [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:18z--code][1] | Verify the runbook follow-up bead created for the approved doctl_login plan | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.18z.md

<!-- sase:referenced-by:end -->

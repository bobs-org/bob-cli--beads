# Bead: bob-cli-19n.1.2 — Prove that the gateways see Bryan's login

[Bead Pages](../README.md) / [bob-cli-19n.1](bob-cli-19n.1.md) / bob-cli-19n.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.2` · **Size:** small
**Created:** 2026-12-28 15:50:52 EST · **Closed:** 2026-12-28 16:55:31 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

## Description

prove_login: check with a temporary listener that Tailscale Serve passes Bryan's login from the Mac to all three machines. It only observes and records, so it ends without a commit.

## Notes

[2026-12-28T21:55:21Z · bob-cli-19n.1.2--3] LOGIN: PROVEN

Verified Tailscale Serve `Tailscale-User-Login` header injection and spoof resistance on all three machines (`mac`, `apollo`, `athena`) using a throwaway `127.0.0.1` HTTP listener exposed via foreground `tailscale serve --https=10443` (without `--bg`; existing ports 443 and 8443 untouched). All three machines resolve to the same owning Tailscale login (verified via matching SHA-256 hash; login value never logged or written).

From / To probe table (21/21 HTTP 200; every probe passed `login_header_count=1`, `login_header_multiple=false`, `login_equals_owner=true`, `any_equals_spoof=false`, `funnel_header_present=false`, `gateway_rule_passes=true`):

| From | To | Probe | HTTP | Login count | Equals owner | Spoof stripped | Funnel header |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mac | mac | normal | 200 | 1 | yes | n/a | no |
| mac | mac | spoof single (`Tailscale-User-Login: fake-spoof@example.com`) | 200 | 1 | yes | yes | no |
| mac | mac | spoof double (mixed-case duplicate) | 200 | 1 | yes | yes | no |
| athena | mac | normal | 200 | 1 | yes | n/a | no |
| athena | mac | spoof single | 200 | 1 | yes | yes | no |
| apollo | mac | normal | 200 | 1 | yes | n/a | no |
| apollo | mac | spoof single | 200 | 1 | yes | yes | no |
| mac | apollo | normal | 200 | 1 | yes | n/a | no |
| mac | apollo | spoof single | 200 | 1 | yes | yes | no |
| mac | apollo | spoof double (mixed-case duplicate) | 200 | 1 | yes | yes | no |
| athena | apollo | normal | 200 | 1 | yes | n/a | no |
| athena | apollo | spoof single | 200 | 1 | yes | yes | no |
| apollo | apollo | normal | 200 | 1 | yes | n/a | no |
| apollo | apollo | spoof single | 200 | 1 | yes | yes | no |
| mac | athena | normal | 200 | 1 | yes | n/a | no |
| mac | athena | spoof single | 200 | 1 | yes | yes | no |
| mac | athena | spoof double (mixed-case duplicate) | 200 | 1 | yes | yes | no |
| athena | athena | normal | 200 | 1 | yes | n/a | no |
| athena | athena | spoof single | 200 | 1 | yes | yes | no |
| apollo | athena | normal | 200 | 1 | yes | n/a | no |
| apollo | athena | spoof single | 200 | 1 | yes | yes | no |

Tailscale headers observed on all 21 probes: `tailscale-headers-info`, `tailscale-user-login`, `tailscale-user-name`, `tailscale-user-profile-pic`.

Teardown & baseline verification:
- `tailscale serve status --json` matches saved pre-test baselines byte-for-byte on `mac`, `apollo`, and `athena`.
- `OperatorUser` reverted to unset (`None`) on both `apollo` and `athena` (apollo served foreground port 10443 via an approved auto-collecting transient `systemd-run` unit because its existing port 8443 ServeConfig contains a `Path` handler; athena used a temporary operator setting and reverted it via `tailscale set --operator=`).

[2026-12-28T21:55:31Z · bob-cli-19n.1.2--3] LOGIN: PROVEN — all 21 normal and spoofed Tailscale-User-Login probes across mac, apollo, and athena passed with exactly one owner login header and no funnel header; all three hosts restored to byte-identical tailscale serve status --json baselines with OperatorUser unset on apollo and athena.

## Dependencies

- **Blocks:** [bob-cli-19n.1.4](bob-cli-19n.1.4.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [bob-cli-19n.1.5](bob-cli-19n.1.5.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.2.md) | [bob-cli-19n.1.2](bob-cli-19n.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.3][1] | Check prior phase notes per epic plan | 2 |
| read-by | [agent:bob-cli-19n.1.4--1][2] | Login proof this phase depends on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.1.4.md

<!-- sase:referenced-by:end -->

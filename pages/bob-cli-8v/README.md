# Bead: bob-cli-8v — Athena: automatic Plex updates, apt-source alerting, and a Plex sandbox

[Bead Pages](../README.md) / bob-cli-8v

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.110](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.110.md) · **Assignee:** `bob-cli-8v.land`
**Created:** 2026-10-17 12:20:28 EDT · **Closed:** 2026-10-18 10:45:53 EDT
**Plan:** [202610/athena\_plex\_autoupdate\_and\_sandbox.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/athena_plex_autoupdate_and_sandbox.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/athena_plex_autoupdate_and_sandbox.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/athena_plex_autoupdate_and_sandbox.md

<!-- sase:links:end -->

## Description

Plex on athena patches itself from repo.plex.tv, a stale or failing apt source reaches Bryan as an alert within days, and plexmediaserver runs sandboxed with every Plex feature still working; bob-cli-8s and bob-cli-8t are closed.

## Notes

[2026-10-18T14:24:47Z · bob-cli-8v.land] LAND FOLLOW-UP TRIAGE: Used sase_new_task, all-status semantic searches and the full last-week task sweep; reviewed all seven active epic scopes (none causally owns the pre-existing cron/listener/environment gaps). Every child PROPOSED FOLLOW-UP is accounted for: (1) 8v.1 note #3 -> bob-cli-96, bug/medium/ready; live ls/stat confirms root cron links to bryan:bryan 0755 entrypoints. Distinct remediation from 8u supervisor/venv and 1a rsync handling; related links recorded, no duplicate +1. (2) 8v.1 note #4 -> bob-cli-97, bug/large/ready; live ss confirms wildcard 9090/9091/9100, while 9093 is loopback. No claim of public internet reachability. Related to 8r/8u but neither covers these listeners. (3) 8v.1 note #5 -> integration note on bob-cli-8r: reuse the installed athena.apt/Alertmanager email route; declined a new task because this is completed handoff context, not new implementation. Also annotated canceled bob-cli-18 with current delivery resolution, without reopening/+1. (4) 8v.2 note #1 authenticated API remainder and (5) note #2 repeated API/codec/NVENC remainder -> one feature/large/ready task bob-cli-98, related to 8t and attached existing validation artifact; environment limitations predate this epic and approved acceptance explicitly allows reasoned N/A. Declined a second duplicate task. The note #1 client-playback-pending portion is superseded by the completed client answer Played successfully; missing client/resolution/hardware detail is preserved as a limitation, not a reason to rerun that accepted fallback. No user credentials or preferences were changed. Carry these exact outcomes into the eventual epic close note.

[2026-10-18T14:25:44Z · bob-cli-8v.land] LAND AUDIT / REMAINING WORK at bob-cli b2a73b6 and tailnet d95f153 (2026-10-18): read epic, both children and every note, original 8s/8t tasks, approved plan, all installed collector/config/rule sources and active probe source, and completed final sandbox/client/restore gate evidence. Tailnet epic commits are 1657987 (8v.1) and d95f153 (8v.2). Non-epic drift 60d34ae/95c8a50 corrected apt-health docs and exposed real collector defects; preserve their restore ordering/prerequisites and integrate their documented behavior when fixing it. Bob-cli post-start changes are capture open_notes, reference/note snapshots/Mermaid, keychain install diagnostics and docs; none consumes/conflicts with Athena configuration. Fetched both remotes, local heads match base branches. Live read-only verification: all ten tracked etc/usr configuration/source files equal installed files, all nine sources up, orphan files=0, seven rules healthy/inactive, collector Result=success/ExecMainStatus=0, all three timers scheduled, actual unattended allowed origins exactly Plex plus two Debian-Security patterns and Plex candidate accepted, email notifications=5 with zero failures. Probe hashes match recovered record; no Plex restart. Extras/as_found/email/plex_and_security honored; sandbox source and gates satisfy explicit N/A acceptance. Closed 8t after review; 8s was already closed. No epic-symbol entries, no symvision recipe in bob-cli or tailnet. Promtool check/test (7 rules), amtool config and probe compilation pass. No bob-cli implementation files changed; just check-full was not run.

Confirmed remaining epic work: (1) main() sets last_success=now, consecutive_failures=0 and source_up=1 after a global E: APT::Update::Pre-Invoke failure or silent exit 100 with no named source problem. In-memory reproduction starts last_success=100/failures=3 and now=1000000, then observes last_success=1000000/failures=0/up=1 while apt_update_failed=1. No current rule consumes that global metric, so this can hide a persistently broken updater. (2) plex_installed_version queries only ${Version}; a retained version for config-files is incorrectly accepted as installed, contrary to the approved skip-uninstalled rule. (3) The GitHub keyring installed in phase 1 is missing from configuration copies/runbook; current /etc/apt/keyrings/githubcli-archive-keyring.gpg contains unexpired fpr 7F38BBB59D064DBCB3D84D725612B36462313325 and should be mirrored as public key material with restore instructions. Plan a medium tale for these bounded repairs, focused regressions, reviewed installation, current verification and this epic closeout. These are caused by the epic; no separate defect tasks filed. All unrelated proposals were triaged in the preceding note. No parent_bead was shown; recheck after closure.

[2026-10-18T14:28:08Z · bob-cli-8v.land] LANDING HANDOFF: original sandbox task bob-cli-8t is now closed with independent source/live/gate verification; bob-cli-8s and both phases remain closed. Remaining bounded work is recorded in tale sase_plan_athena_apt_health_landing_repairs.md (medium): preserve history on unattributed apt failures, alert on the global failure metric, require actual installed dpkg status, copy the installed public GitHub CLI keyring and update the rebuild runbook, add meaningful offline regressions, install through sase_sudo, then finish this epic closeout. The tale carries every follow-up/decline outcome and concrete epic/plan close commands; no separate land agent or own-SHA dependency is required. Initial validate --explain and revalidate both pass. No implementation file was changed in this landing audit.

[2026-10-18T14:45:53Z · bob-cli-8v.land--1] LANDED. AUDIT: read the epic, both phases (bob-cli-8v.1/.2) with every note, original tasks bob-cli-8s and bob-cli-8t, the approved plan, installed collector/config/probe sources and gate transcripts at bob-cli b2a73b6 / tailnet d95f153. Epic tailnet commits 1657987 (apt-health) and d95f153 (sandbox + recovered probes); non-epic doc commits 60d34ae and 95c8a50 were integrated (their prerequisites, restore ordering and explicit-first-collection/Alertmanager-restart steps kept; their notes exposed the two collector defects). Post-start bob-cli commits (capture open_notes, reference/note snapshots, Mermaid, keychain diagnostics, docs) neither consume nor conflict with the Athena config; at closeout bob-cli (b2a73b6) and tailnet (d95f153) had no new upstream commits; 8s, 8t, 8v.1, 8v.2 all remain closed; no new phase/epic notes since the audit. DECISIONS honored: plex_end_state=as_found (Plex disabled/inactive, MainPID=0), alert_delivery=email, upgrade_scope=plex_and_security, extra_hardening=extras. REPAIRS (tailnet, uncommitted until host commit): (1) athena-apt-source-health attributes failures before mutating history; an unsuccessful run (apt rc!=0 or E: line) naming no source is unverified: source_up=0, last_success and consecutive_failures preserved, new sources seeded from release mtime or 0 with zero failures, athena_apt_update_failed=1, attributed failures and lock-exhaustion exit 75 unchanged; plus new rule AthenaAptUpdateFailing (athena_apt_update_failed==1, for 1h, warning/apt; eight athena.apt rules) with pending/firing/healthy/short-failure/recovery promtool tests. (2) plex_installed_version queries ${db:Status-Status}|${Version} and returns a version only for status installed (config-files/removed/malformed/missing = absent, collect_plex emits no Plex metrics and does no upstream fetch). (3) the public GitHub CLI keyring (fpr 7F38BBB59D064DBCB3D84D725612B36462313325 unexpired, plus the expired older key; sha256 6084d5d7bd8e288441e0e94fc6275570895da18e6751f70f057485dc2d1a811b) copied byte-for-byte to athena/etc/apt/keyrings/githubcli-archive-keyring.gpg with provenance and root:root 0644 / 0755 /etc/apt/keyrings install-before-first-refresh runbook in athena/README.md, athena/apt-health-reference.md and README.md. Added 31 stdlib unittest cases in athena/tests (25 failed against the pre-repair collector, all pass). RESULTS: reviewed sudo install (collector 0755, rules/tests 0644 root:root) completed with exit 0 on every step: promtool check rules (8 rules), promtool test rules SUCCESS, promtool check config valid (2 rule files), amtool check-config SUCCESS, Prometheus reloaded, athena-apt-source-health.service Result=success ExecMainStatus=0. Post-install: cmp shows installed collector, rule file, rule tests and the live keyring identical to the tailnet copies (root:root 755/644/644/644); collection healthy: athena_apt_update_failed 0, all nine sources up=1 with 0 consecutive failures, orphan_list_files 0, warning lines 0, Plex installed 1.43.4.10903-e5521bd8c == upstream, athena_plex_upstream_check_ok 1; Prometheus /api/v1/rules lists all eight athena.apt rules incl. AthenaAptUpdateFailing, health ok/inactive; apt-daily, apt-daily-upgrade and athena-apt-source-health timers scheduled; Alertmanager email notifications_total 5 with every email and webhook failure counter 0; /usr/bin/python3 -I loading /usr/bin/unattended-upgrade shows exactly the Plex origin plus the two Debian-Security patterns and the Plex candidate is in an allowed origin; Plex disabled/inactive, MainPID=0, DevicePolicy=auto, DeviceAllow empty, systemd-analyze security score 3.3 (9.2 before). Also passed pre-install: unit tests, py_compile, promtool check metrics on smoke output, prettier --check, git diff --check, just check in bob-cli (bob-cli unchanged by this tale). just check-full was not run. No synthetic alert sent, no credentials/memory/Plex preferences touched. ACCEPTED SANDBOX LIMITS: authenticated scan, server-side NVENC attribution, codec download and updater checks documented N/A (local token absent), DLNA disabled; client fallback to lower-quality tailnet playback answered Played successfully; client/resolution/hardware details unknown and the fallback is not repeated; library counts stayed 7275/835, no unexpected codec libraries or UPnP 32400 mapping, zero sandbox log matches. TRIAGE OUTCOMES: bob-cli-96 (root hourly cron scripts executing bryan-writable files; bug/medium/ready; distinct from supervisor/venv 8u and rsync handling 1a); bob-cli-97 (wildcard monitoring listeners 9090/9091/9100; bu

… and 891 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-8v.1](bob-cli-8v.1.md) | Unattended Plex upgrades and stale-apt-source alerting (bob-cli-8s) | ✓ closed | medium | 2026-10-17 | 0 | 0 |
| [bob-cli-8v.2](bob-cli-8v.2.md) | systemd hardening drop-in for plexmediaserver (bob-cli-8t) | ✓ closed | medium | 2026-10-17 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8v: Athena: automatic Plex updates, apt-source alerting, and a Plex sandbox [closed]"]
    n1["bob-cli-8v.1: Unattended Plex upgrades and stale-apt-source alerting (bob-cli-8s) [closed]"]
    n2["bob-cli-8v.2: systemd hardening drop-in for plexmediaserver (bob-cli-8t) [closed]"]
    n0 --> n1
    n0 --> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-8v.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8v.2.md) | [bob-cli-8v.2](bob-cli-8v.2.md) | 0 |
| [bbugyi200.athena.bob-cli-8v.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8v.land.md) | [bob-cli-8v](README.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-8v.land--1][1] | Need the parent link | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8v.land.md

<!-- sase:referenced-by:end -->

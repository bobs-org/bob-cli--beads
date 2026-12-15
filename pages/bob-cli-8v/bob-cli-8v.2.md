# Bead: bob-cli-8v.2 — systemd hardening drop-in for plexmediaserver (bob-cli-8t)

[Bead Pages](../README.md) / [bob-cli-8v](README.md) / bob-cli-8v.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.110](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.110.md) · **Assignee:** `bob-cli-8v.2` · **Size:** medium
**Created:** 2026-10-17 12:20:28 EDT · **Closed:** 2026-10-18 10:11:27 EDT
**Plan:** [202610/athena\_plex\_autoupdate\_and\_sandbox.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/athena_plex_autoupdate_and_sandbox.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:3c305894aaf0e720ed2a65ee | attached via sase artifact create --bead |
| related | file:explicit:cc18c67f8a7081fd1c6f1155 | attached via sase artifact create --bead |
| related | file:explicit:e3e34178de2975395e88b160 | attached via sase artifact create --bead |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

plex-sandbox: install the hardening drop-in, validate it against NVENC transcoding, library scans, DLNA, and codec/updater downloads, record before/after security scores, restore Plex's run state, then close bob-cli-8t.

## Notes

[2026-10-17T21:30:39Z · bob-cli-8v.2--3] PROPOSED FOLLOW-UP: finish authenticated Plex API validation and tailnet client playback — the approved sandbox probe passed all namespace checks, preserved library counts at 7275/835, found no UPnP mapping or sandbox log errors, and recorded score 3.3; .LocalAdminToken was absent, leaving library refresh, forced 720p/NVENC, codec download, and updater status N/A, and forced lower-quality tailnet client playback remains pending.

[2026-10-17T21:36:51Z · bob-cli-8v.2--3] PROPOSED FOLLOW-UP: complete authenticated Plex API checks when local token is provisioned — the final sandbox probe passed all namespace checks, preserved 7275/835 library counts, found no UPnP mapping or sandbox log errors, and recorded score 3.3 against the 9.2 baseline; .LocalAdminToken was absent, leaving library refresh, server-side forced 720p/NVENC attribution, and updater status N/A, codecs were absent, and DLNA was disabled; Bryan confirmed forced lower-quality tailnet playback continued successfully, but did not specify client or resolution.

[2026-10-18T13:50:54Z · bob-cli-8v.2] Completion review 2026-10-18: recovered the final probe, client-answer, and state-restore ledgers from completed gate transcripts. Final runtime probe passed all namespace checks; counts remained 7275/835; UPnP mapping absent and sandbox log matches zero. Client gate recorded Played successfully with no client/resolution/hardware detail. Current live read-only checks confirm score 3.3, approved extras and media-bind noexec fix, DevicePolicy=auto, and disabled/inactive. Existing N/A follow-up notes remain valid under the plan acceptance clause. Earlier tailnet configuration copies were never committed and are absent from its current history; recreated installed hardening.conf plus runbook and validation record. Remaining close-out is only recovering exact installed non-secret probe sources from /root via a reviewed read/copy gate, syntax-checking those copies, and committing tailnet through sase_final. No further service start, credential provisioning, or child epic is needed for that bounded remainder.

[2026-10-18T14:11:27Z · bob-cli-8v.2--1] Completed bounded configuration-copy recovery. Approved recovery gate sudo-d344628e-2513-4fa4-9f3b-f5cd711a6a70 ran all five commands with exit 0; installed/staged SHA-256 pairs match. Inspected all three sources for embedded secrets and copied them byte-for-byte into tailnet athena/root/plex-sandbox-8t/: plex_sandbox_probe.sh mode 0755, historical probe.py and gate_helpers.py mode 0644. No credentials or runtime-state files copied. Python compilation (including the primary embedded namespace probe), README --snapshot/--start/--run/--restore dispatch, unchanged apt-health section, and staged/unstaged git diff --check all passed. Preserved the exact installed hardening.conf, runbook, and validation report; tailnet copies are ready for sase_final commit. No epic-symbol entries remain. Prior 2026-10-18 read-only/staged checks verified approved extras, explicit /mnt/hercules/plex noexec, DevicePolicy=auto with empty DeviceAllow, root:root directory 0755/file 0644, systemd-analyze verify and offline security, and score 3.3 versus design baseline 9.2. No bead-listed option dropped; device isolation/allowlists, MemoryDenyWriteExecute, ProcSubset=pid, SystemCallFilter and IPAddressDeny exclusions remain documented for GPU/JIT, proc, syscall compatibility and Plex network access. Historical final feature gate sudo-8c36b7d1-7f7b-4c80-a0a2-fc9f427eba39 exited 0: every namespace check PASS, DB counts 7275/835 unchanged, zero unexpected zz codecs, no UPnP 32400 mapping, zero sandbox log errors. Authenticated refresh/scan, server-side forced 720p/NVENC and updater checks N/A because .LocalAdminToken was absent; codec download unproven because no codec libraries were present; DLNA listeners N/A because DLNA was disabled. Client gate 3d9d9a55-415a-44b3-9085-9c4d5bdf75a5 recorded Played successfully, without client/resolution/hardware details. Restore gate sudo-04870e9c-0c2a-4ad8-a764-f18d730cc5a8 passed; recovery gate reconfirmed inactive/dead/disabled/MainPID=0, honoring as_found. Existing PROPOSED FOLLOW-UP notes retain coverage gaps under the approved N/A acceptance clause. No further runtime validation, service start, privilege or credential changes. Closing only bob-cli-8v.2; bob-cli-8t, bob-cli-8v and ancestor closure remain with the parent land agent.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-8v.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8v.2.md) | [bob-cli-8v.2](bob-cli-8v.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-8v.2--1][1] | Need the phase scope, design file, completed validation, and remaining source-copy work before closing | 1 |
| read-by | [agent:bob-cli-8v.land--1][2] | Closeout recheck of status and notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8v.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8v.land.md

<!-- sase:referenced-by:end -->

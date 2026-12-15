# Bead: bob-cli-15 — Reclaim disk space on / and /mnt/hercules

[Bead Pages](../README.md) / bob-cli-15

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0dy](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.0dy/README.md) · **Assignee:** `bob-cli-15.land`
**Created:** 2026-08-26 08:19:52 EDT · **Closed:** 2026-08-26 10:23:06 EDT
**Plan:** [202608/disk\_space\_reclamation.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/disk_space_reclamation.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/disk_space_reclamation.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202608/disk_space_reclamation.md

<!-- sase:links:end -->

## Description

Both pressured filesystems return to a healthy steady state with durable headroom: `/` drops below 75% used and `/mnt/hercules` below 80% used, the backup system stops storing redundant full copies of regenerable build artifacts, and monitoring alerts before either filesystem fills again.

## Notes

[2026-08-26T14:23:06Z · bob-cli-15.land] Verified all seven phases against the live system, not just their notes.

\## Phase verification (2026-08-26 ~10:20 EDT)

- **15.1 triage** — yearly-2/3/4 and monthly-2/3/4 gone from `/mnt/hercules/backup/home`;
  no dot-prefixed interrupted-rotation leftovers anywhere under `/mnt/hercules/backup`;
  `/mnt/hercules/plex` untouched; array at 528G avail (was 0).
- **15.2 rootreclaim** — APT archives 928K; journald 423.8M with `SystemMaxUse=500M` in
  `/etc/systemd/journald.conf.d/90-bob-rootreclaim.conf`;
  `ARGS="--storage.tsdb.retention.time=30d"` in `/etc/default/prometheus`;
  `snap get system refresh.retain` = 2; `/etc/tmpfiles.d/90-bob-var-tmp.conf` 30d rule with
  `/var/tmp` down to 6.7G; Docker build cache and local volumes both 0B.
- **15.3 plexthumbs** — `GenerateBIFBehavior="never"` in Preferences.xml, 0 `.bif` files
  remain under `Media/`, plexmediaserver active.
- **15.4 buildart** — `sase-core/target` absent; `~/.cargo/config.toml` sets
  `build.target-dir = "/mnt/poseidon/cargo-target"` and is genuinely in force (no repo-local
  `.cargo/config.toml` or `CARGO_TARGET_DIR` override in the checkouts, and no file under a
  per-workspace `target/` has been written since the redirect).
- **15.5 bkexclude + 15.6 bklinkdest** — both landed in `~/Sync/bin/cron.jobs/backup.sh`:
  `--link-dest="${to}"` in `_backup()` plus most-recent-first cross-tier hints in the
  daily/weekly/monthly cron scripts, and the hardlink-corruption constraint documented in
  `_run_rsync()`. Proved `--link-dest` on the real array (ext4 on md0), not only a fixture:
  an unchanged file shared one inode with `links=2` across two rotations while a changed file
  got a fresh inode with the old rotation's content intact. Then caught the live 10:17 hourly
  run in flight and confirmed production hardlinking — `.aspell.en.prepl`, `gtd.log`,
  `.bash_logout`, `sos.yml`, `.NERDTreeBookmarks`, `.tig_history` each shared one inode with
  `links=2` between `home/.hourly` and `home/hourly`. That exactly inverts the defect the plan
  documented (`links=1`, distinct inodes for the same `.bashrc` across seven rotations).
- **15.7 guardrails** — five `athena.disk-space` rules loaded and evaluating
  (`AthenaHercules*` pending at 95.24% used); textfile collector exports both mountpoints;
  weekly cleanup functions present in `weekly_jobs`.

\## Two defects this epic introduced, found and fixed while landing

1. **The disk alerts would have run on frozen data forever.** 15.7 wired the hourly metric
   refresh as a bare `prometheus_disk_space_textfile` in `cron.hourly/hourly_jobs`, but
   run-parts runs `/etc/cron.hourly` with cron's PATH (`/etc/crontab`), which excludes
   `~/Sync/bin/main` — confirmed exit 127 under that exact environment. All five alerts read
   `athena_filesystem_*_bytes` from that textfile, and node_exporter re-serves a stale textfile
   indefinitely, so the alerts would have evaluated the 10:02 values permanently. Fixed by
   calling the collector by absolute path (the same idiom `hourly_backup` uses to source
   `backup.sh`), with a comment explaining why. Re-verified with a real
   `run-parts --report --regex '^hourly_jobs$' /etc/cron.hourly` as root under cron's PATH and
   `cwd=/`: mtime and values advanced.
2. **The new backup excludes were deleting kernel modules and global npm packages from the
   `/usr` rotations.** 15.5 added `--exclude="**/target/"` and `--exclude="**/node_modules/"`
   to the shared `_run_rsync()`, which serves every backup job, not just `/home`. Combined with
   the pre-existing `--delete-excluded` that was actively removing
   `/usr/lib/modules/*/kernel/drivers/target`, `/usr/lib/modules/*/kernel/drivers/nvme/target`,
   `/usr/src/linux-headers-*/include/target`, and `/usr/local/lib/node_modules` (globally
   installed npm CLIs). The plan pre-authorized this branch: "Confirm with the user that no
   tracked, non-regenerable directory named `target` exists... If that is a concern, scope it
   to the known Rust crate roots." Such directories do exist, so I scoped both globs to Bryan's
   home tree (`bryan/**/target/`, `bryan/target/`, `bryan/**/node_modules/`,
   `bryan/node_modules/`) and re-sorted the exclude list. Verified against the live
   `_run_rsync()`: a `/home`-like tree still excludes every `target/` and `node_modules/` under
   `bryan`, while a `/usr`-like tree backs up `drivers/target/mod.ko` and `node_modules/sass/cli.js`
   again. The in-flight 10:17 rotation is running with the corrected list.

\## Integration (step 2)

Nothing to integrate. No commit in the bob-cli repo mentions bob-cli-15, the newest commit
predates the epic (2026-08-25 16:20 vs. epic start 2026-08-26 08:19), and grepping the repo for
hercules / backup.sh / link-dest / cargo-target / node-exporter / disk-space returns nothing.
chezmoi manages 3867 files but none of the paths this epic touched, so no dotfile source needs
updating. This epic's surface is entirely host configuration.

\## Goal status

`/` is at 54% used (400G avail), meeting the `<75%` target. `/mnt/hercules` is at 95% used
(528G avail) and does **not** yet meet `<80%`. That is structural, not unfinished work:
bkexclude and bklinkdest reclaim only as rotations cycle. Eleven `/home` rotations still hold a
`sase-core/target` copy (the audit measured one at 120G); monthly and yearly are already clean.
Hourly clears within ~1-2 days, daily ~5 days, weekly ~4-5 weeks.

I deliberately did not run the plan's optional accelerant (hand-deleting `target/` out of the
existing rotations). It is a multi-hour destructive pass over ~1-1.5T on an array that now has
528G of headroom and working alert rules, and it self-resolves as tiers cycle. bob-cli-1a is the
real risk to that timeline and is filed.

\## Follow-up outcomes

- 15.2's gate-timeout proposal -> **bob-cli-17** (large, ready).
- 15.7's Alertmanager proposal -> **bob-cli-18** (medium, ready).
- 15.7's cargo target sweeper proposal -> **bob-cli-19** (small, ready).
- 15.4's live-workspace `target/` proposal -> **bob-cli-1b** (small, ready); re-measured at
  32.5G across 11 paths.
- New, found while landing -> **bob-cli-1a** (medium, ready): `_backup()` treats rsync's benign
  exit 24 ("some files vanished") as fatal and discards the completed rotation. 1931 occurrences
  in `/var/mail/root`, roughly two thirds of hourly runs. Pre-existing — failures appear well
  before this epic started — but it directly gates the `/mnt/hercules` drain above.
- **Declined:** 15.4's "periodic cargo-sweep-style job". Already implemented by 15.7 as
  `disk_guardrail_cargo_target_sweep` in `weekly_jobs`; only the missing binary remains, which
  bob-cli-19 covers. Filing it again would duplicate that task.
- **Declined:** 15.4's sccache evaluation. The shared `CARGO_TARGET_DIR` from the same phase
  already delivers the cross-checkout artifact reuse sccache was proposed for, and there is no
  measured remaining problem — `/mnt/poseidon/cargo-target` is 754M against a 229G volume.
  Recorded here rather than filed as speculative work.
- No semantic duplicates: searched all task statuses for gate/lock, alertmanager/prometheus,
  cargo-sweep/target, and rsync/backup/hercules terms, and swept every task bead created in the
  last week (one, bob-cli-11, unrelated). The only other in-progress epic, bob-cli-16 (Pomodoro
  bullet moves), has no causal link to any of these.

`sase bead epic-symbols bob-cli-15` reports no entries.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-15.1](bob-cli-15.1.md) | Emergency triage on /mnt/hercules | ✓ closed | small | 2026-08-26 | 0 | 0 |
| [bob-cli-15.2](bob-cli-15.2.md) | Ephemeral cache reclamation on / | ✓ closed | medium | 2026-08-26 | 1 | 0 |
| [bob-cli-15.3](bob-cli-15.3.md) | Plex video preview thumbnails | ✓ closed | small | 2026-08-26 | 1 | 0 |
| [bob-cli-15.4](bob-cli-15.4.md) | Rust and agent-workspace build artifacts | ✓ closed | medium | 2026-08-26 | 1 | 0 |
| [bob-cli-15.5](bob-cli-15.5.md) | Backup exclusion list for regenerable data | ✓ closed | medium | 2026-08-26 | 0 | 0 |
| [bob-cli-15.6](bob-cli-15.6.md) | Hardlinked backup rotations via --link-dest | ✓ closed | medium | 2026-08-26 | 0 | 0 |
| [bob-cli-15.7](bob-cli-15.7.md) | Monitoring, alerting, and regression guards | ✓ closed | small | 2026-08-26 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15: Reclaim disk space on / and /mnt/hercules [closed]"]
    n1["bob-cli-15.1: Emergency triage on /mnt/hercules [closed]"]
    n2["bob-cli-15.2: Ephemeral cache reclamation on / [closed]"]
    n3["bob-cli-15.3: Plex video preview thumbnails [closed]"]
    n4["bob-cli-15.4: Rust and agent-workspace build artifacts [closed]"]
    n5["bob-cli-15.5: Backup exclusion list for regenerable data [closed]"]
    n6["bob-cli-15.6: Hardlinked backup rotations via --link-dest [closed]"]
    n7["bob-cli-15.7: Monitoring, alerting, and regression guards [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n5
    n2 -.-> n7
    n4 -.-> n7
    n5 -.-> n6
    n5 -.-> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15.2/README.md) | [bob-cli-15.2](bob-cli-15.2.md) | 0 |
| [bbugyi200.athena.bob-cli-15.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15.3/README.md) | [bob-cli-15.3](bob-cli-15.3.md) | 0 |
| [bbugyi200.athena.bob-cli-15.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15.4/README.md) | [bob-cli-15.4](bob-cli-15.4.md) | 0 |

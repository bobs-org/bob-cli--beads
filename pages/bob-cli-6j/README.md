# Bead: bob-cli-6j — Mac Homebrew ffmpeg 8.1.2 cannot load libx265.216.dylib so sase listen cannot master MP3s

[Bead Pages](../README.md) / bob-cli-6j

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.6m` · **Size:** small
**Created:** 2026-10-10 16:21:20 EDT · **Closed:** 2026-10-23 17:17:19 EDT

## Description

\## Bug

- **Location:** `/opt/homebrew/bin/ffmpeg` on `mac` (Homebrew `ffmpeg` 8.1.2 linked against `libx265.216.dylib`)

On 2026-10-10, after correcting Bob's `highlights.listen_command` to `sase listen render …`, an isolated `sase listen render -n tone --no-publish` on `mac` synthesized chunks then failed at Master audio:

\```
Could not probe ffmpeg at /opt/homebrew/bin/ffmpeg.
hint: Unset SASE_LISTEN_FFMPEG or install a working ffmpeg.
\```

`ffmpeg -version` fails with:

\```
dyld: Library not loaded: /opt/homebrew/opt/x265/lib/libx265.216.dylib
Referenced from: /opt/homebrew/Cellar/ffmpeg/8.1.2/bin/ffmpeg
\```

`x265` 4.3 is linked and ships `libx265.217.dylib` only. `brew info ffmpeg` shows installed 8.1.2 with a newer bottle 9.0.2 available. `sase listen doctor` still reports `ok: ffmpeg` because it only checks that the binary exists on PATH.

This is separate from the listen_command mismatch (now `listen_command: ok` with executable `sase`). Do not treat it as a Bob or sase-listen code bug. Repair is a Homebrew relink/upgrade of ffmpeg (or restoring a matching x265 dylib). Do not expand the listen_command config tale into that toolchain repair.

Repro:

\```sh
ssh mac
zsh -lic 'ffmpeg -version'
zsh -lic 'sase listen render -n tone --no-publish -o /tmp/tone.mp3 /tmp/tone.md'
\```

Impact: `bob ref create --listen` on the Mac can dispatch `sase listen` but cannot master an MP3 until ffmpeg loads.

---

\## Bug

- **Location:** `/opt/homebrew/bin/ffmpeg on mac (Homebrew ffmpeg 8.1.2 vs x265 4.3)`

zsh -lic 'ffmpeg -version' on mac; dyld misses libx265.216.dylib. sase listen render -n tone --no-publish then fails at Master audio with Could not probe ffmpeg.

bob ref create --listen on the Mac can dispatch sase listen but cannot produce an MP3 until ffmpeg is relinked or upgraded.

## Notes

[2026-10-23T21:17:19Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): on the Mac, `zsh -lic 'ffmpeg -version'` now runs Homebrew ffmpeg 9.0.2_1 (x265 4.2/4.3) with no libx265 dyld error, so sase listen can master MP3s again.

## References

- [plan:202610/fix\_mac\_listen\_command.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/fix_mac_listen_command.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6j: Mac Homebrew ffmpeg 8.1.2 cannot load libx265.216.dylib so sase listen cannot master MP3s [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->

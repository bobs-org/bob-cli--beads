# Bead: bob-cli-125.1.4 — Split bob-cli CI by compiler memory and give macOS its own lane

[Bead Pages](../README.md) / [bob-cli-125.1](bob-cli-125.1.md) / bob-cli-125.1.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.md) · **Assignee:** `bob-cli-125.1.4` · **Size:** medium
**Created:** 2026-12-21 21:02:48 EST
**Plan:** [202612/shorter\_ci\_waits.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md)

## Description

bob-lanes: keep the two large library builds from overlapping, stop cancelling Linux runs, and give macOS a separate workflow.

## Notes

[2026-12-22T04:41:55Z · bob-cli-125.1.1--2] Resource problem handed over from bob-cli-125.1.1, run 50954699437 (branch ci/full/bob-cli-125.1.1, tree 308a6f6b, same files as master 6ba5590d). test (ubuntu-latest) with the extra tools failed 3 of 3 times without running a test. Attempt 1 (02:31:33Z to 02:35:47Z): exit 143 plus 'The runner has received a shutdown signal', 2m42s into compiling. Attempt 3 (04:24:43Z to 04:28:24Z): exit 143, 2m11s into compiling; this log has no shutdown message. Both were compiling bob-obsidian with debug info 2 in one cargo test --workspace. The logs hold no memory samples, so running out of memory is likely but not proven. Attempt 2 (02:46:56Z to 03:32:11Z): 'Install full-test tools' used the whole 45m job limit downloading texlive from azure.archive.ubuntu.com (32 MB took over 3 minutes); attempt 3 installed the same packages in about a minute. The tool install needs its own step limit or a cache, because every full: true Linux job in the split will repeat it. When the split lands, a green ci/full run is the first CI proof of the zsh, pandoc, poppler and TeX tests.

[2026-12-22T05:40:58Z · bob-cli-125.1.2--2] More exit 143 evidence, from the bob-cli-125.1.2 gate on 59e2e985: run 50971965518, job 157359267241, test (ubuntu-latest), 2026-12-22. cargo test started 04:26:43Z, bob-obsidian began compiling 04:26:44Z, and "The runner has received a shutdown signal" came at 04:28:58Z, then exit 143. lint, package and macOS passed in the same run. The job's annotation says only "Process completed with exit code 143", without the shutdown message.

## Dependencies

- **Depends on:** [bob-cli-125.1.1](bob-cli-125.1.1.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-125.1.2](bob-cli-125.1.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-125.1.6](bob-cli-125.1.6.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-125.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-125.1.4/README.md) | [bob-cli-125.1.4](bob-cli-125.1.4.md) | 0 |

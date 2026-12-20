# Bead: bob-cli-11p — sase-bob CI: test\_installed\_sase\_composes\_and\_uses\_the\_plugin\_config\_schema cannot find the sase executable

[Bead Pages](../README.md) / bob-cli-11p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.land/README.md) · **Size:** small
**Created:** 2026-12-20 15:24:22 EST

## Description

Found by the bob-cli-11d land agent while separating epic-caused sase-bob CI failures from older ones.

sase-bob CI on main fails `tests/test_entry_points.py::test_installed_sase_composes_and_uses_the_plugin_config_schema` with `FileNotFoundError: [Errno 2] No such file or directory: 'sase'`. It already failed in pre-epic run 50647964054 (commit 94d0d9a) and still fails in run 50668207839 (15ad1bf). It passes in a local source-backed venv. The test shells out to a bare `sase` executable, which is not on the CI job's PATH because CI never activates the venv. Resolve the executable from the venv the test runs under (for example `Path(sys.executable).parent / "sase"`), or put the venv bin on PATH in `.github/workflows/ci.yml`.

---

\## CI failure

- **Node:** `tests/test_entry_points.py::test_installed_sase_composes_and_uses_the_plugin_config_schema (sase-bob repo)`

Fails in every sase-bob CI run since at least 94d0d9a (run 50647964054) with the same FileNotFoundError for 'sase'

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11p: sase-bob CI: test_installed_sase_composes_and_uses_the_plugin_config_schema cannot find the sase executable [open]"]
```

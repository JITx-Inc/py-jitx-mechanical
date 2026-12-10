# JITX 4.8 validation

Local validation on December 10, 2026, on macOS ARM64, of commit `70d34f7` plus
this record. AI-generated changes and record. The checks below ran on an earlier
build that differed by one docstring line; on `70d34f7`, the offline suite, Ruff
and Pyright were rerun.

## Environment

| Artifact | Tested version |
| --- | --- |
| `jitx` | `4.8.0`, public PyPI wheel, SHA-256 `15f6ff07…a90aabc` |
| `jitxcore` | `4.8.0`, public PyPI wheel, SHA-256 `0f345be3…f4fa6873e` |
| Native runtime | `4.8.0` (`build.version_full` `4.8.0-rc.19`, commit `df9c786c`), confirmed by `jitx runtime introspect` |
| Python | `3.12.13`, `3.13.8`, `3.14.10` |
| ezdxf / pytest / hatch | `1.4.5` / `9.2.0` / `1.18.2` |

Installs used public PyPI only. The JITX main feed carries a different jitx
4.8.0 wheel, which was not tested here.

## Dependency bounds

`jitx>=4.8.0,<5` and `jitxcore>=4.8.0,<5`. The floor is 4.8.0 because DXF export
now calls `design.layers.resolve_range`, which 4.6 does not have.

## Changes for 4.8

- Copper layers and keepout `LayerSet` ranges may name a stackup conductor
  instead of an index. Export resolves them through `design.layers`; before,
  it raised `TypeError`. Fixed layers stay on their layer in bottom-side
  placements.
- Multi-stackup (rigid-flex) designs are rejected. Export had written flex-zone
  copper to the rigid stackup's layers.
- Queried `LayerSet.ranges` is a proxied list; one test now compares it as a list.
- `jitx.JitxDeprecationWarning`, a `FutureWarning` subclass, is an error in tests.

## Executed checks

```sh
uv pip install --index-url https://pypi.org/simple -e '.[dev]' 'jitx==4.8.0' 'jitxcore==4.8.0'
pytest -q -W error::RuntimeWarning -W error::FutureWarning -W error::UserWarning
jitx runtime start --bg   # in a scratch project
JITX_MECHANICAL_RUNTIME_URI=<printed uri> pytest -q tests/test_runtime_capture.py
ruff check src tests && ruff format --check src tests
python -m pyright --pythonpath "$(command -v python)"
python -m build && python -m twine check dist/*
```

- **Suite:** 131 passed and 2 live tests skipped on each Python version. The 2
  live capture tests then passed against the native runtime on each version.
  Ruff and Pyright reported no findings.
- **Live fixed layers:** a scratch script submitted and captured the
  fixed-layer test design. The export put copper and keepouts on the same layers
  as the offline test. The rigid-flex test design was submitted, and the
  plugin's `submitted` hook raised `ExportError`.
- **Release workflow steps:** `hatch fmt --check`, `hatch run types:check`, and
  `hatch test -py 3.12 --cover` (131 passed, 2 skipped) passed, resolving jitx and
  jitxcore 4.8.0.
- **Installed wheel:** the wheel's Python files match `src`, and its metadata
  requires `jitx<5,>=4.8.0` and `jitxcore<5,>=4.8.0`. In a clean Python 3.12
  environment it passed `uv pip check` and `tests/test_plugin.py` (8 tests).
- **CLI exports:** `jitx-mechanical import` generated two boards, each exported
  through the installed `jitx design export dxf`:
  - Inputs: a synthetic EMN with plated, unplated and NPTH holes, a cutout,
    route, via and placement keepouts and a note, imported with
    `--hole-policy component`; and a synthetic DXF with a slot and holes.
  - Python deprecation, runtime and future warnings were errors. The exception was
    Typer 0.25.1's deprecated Click 8.5.1 stream imports.
  - The outputs passed the `ezdxf` audit.
  - A repeat without `--overwrite` exited 1 and left the file unchanged.
    `--overwrite` replaced it.
  - A multi-stackup design exited 1 with "DXF export does not support
    multi-stackup designs" and wrote no file.
- **Back-to-back exports:** 16 consecutive exports, alternating between the two
  designs and each bounded at 90 seconds, finished in under a second each. Each
  design's outputs had identical per-layer entity counts.

## Remaining gates

1. **Batch export is unqualified.** The upstream submit stall recorded for 4.6
   was not retested; these designs have no routes or pours.
2. **No CAD application has opened the output.** Only ezdxf has read it back.
3. **Multi-stackup designs are unsupported**, not exported.
4. **No other platform was tested.** No Linux or Windows run used a runtime.

CI runs the offline suite and the installed-wheel plugin checks. It does not run
the live capture tests or a native runtime.

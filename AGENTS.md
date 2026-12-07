# Agent notes for the MATLAB toolbox

MATLAB binding of nlolib, published as `nlolib.mltbx` on GitHub releases and File Exchange. This
directory is its own repository (`kinsky-main/nlolib-matlab`), mounted in the core repository as
the `matlab/` submodule. The core's `AGENTS.md` still applies; `docs/development.md` covers the
layout, the core pin and releasing.

## Public API

- One entry point, `nlolib.propagate`, with options by name.
- **Operators are function handles only.** Do not add or restore a string or struct-of-strings
  operator API, and do not show one in examples or docs.
- The surface is shared with the Python and Julia bindings: same names, same structure, in each
  language's own style. Change it through the core's `tests/api_surface.json` and
  `docs/binding_api_vocabulary.md` first; `tools/check_api_parity.py` fails on any difference.
- Aim for the feel of MATLAB's own solvers: the user writes ordinary MATLAB expressions and passes
  them in. Do not make users learn a mini-language.
- Minimum supported release is R2023b, on Windows and Linux x86-64. Do not use newer language
  features. landau has R2023b and andriy-pc has R2025b for testing both ends.

## Examples and README

- Examples are short, readable and self-evident: the physics set-up, one `propagate` call, one
  plot. No helper scaffolding, no defensive checks, no optional third-party toolboxes.
- **Run an example before reporting it done**, and check the result is physically right (a soliton
  example must show solitons), not only that it exits without error.
- The README quick start must run exactly as written from a fresh install. When the API changes,
  update the README, `examples/quickstart.m` and `docs/user_guide.md` in the same change.
- When the source-checkout instructions change, follow them from a clean shell before committing.
  "Cannot locate libnlolib.so" means `NLOLIB_LIBRARY` or `nlolib_setup()` was missed.

## Things that have gone wrong

- **Array layout.** A tensor (t, x, y) record is one flat row with t fastest, then y, then x.
  Three examples once flattened these in the wrong order. Reshape with
  `nlolib.tensor_record_view`, which returns `volume(it, iy, ix)`, and test tensor code with a
  field that differs along x and y.
- **Progress output.** Per-update printing filled the Command Window buffer and stalled MATLAB.
  `propagate` now starts the run as a job and prints rate-limited progress from MATLAB while it
  polls; the old progress mex is gone. Keep it that way: never print per step, and do not bring
  back a native progress stream.
- **Headless runs.** Use `matlab -batch` on the hosts. Figures there need `Xvfb` (in
  `~/.local/bin` on andriy-pc).

## Testing

- `tests/run_matlab_tests.m`, or from the core build: `ctest -R test_matlab_bindings` with
  `-DNLOLIB_BUILD_MATLAB_TESTS=ON`.
- Test on andriy-pc when the laptop is busy. It is someone else's workstation and they run MATLAB
  there too: do not install, uninstall or change the toolbox for another user's MATLAB, and do
  not stop MATLAB processes you did not start.

## Versions and releases

- `VERSION` is independent of the core and of the other bindings. It stays on its current line
  (1.20.x) because File Exchange lists the highest version as the latest. Do not reset it.
- `CORE_REF` pins the core commit a release is built from. Move it when a release needs a newer core.
- A release is a bare version tag pushed to this repository. Pushing it publishes, so confirm with
  the user first. Dispatching `release-mltbx.yml` by hand is a dry run.
- Commit and push here first, then move the submodule pointer in the core repository.

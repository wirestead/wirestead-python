# Changelog

All notable changes to Wirestead Python are documented in this file.

## 0.10.3 - Unreleased

### Changed

- Bind to core v0.10.3, a build and packaging release: it configures against
  Boost 1.89+ (wirestead#739) and requires GCC 11+, Clang 15+ or MSVC 2022,
  which the core already needed in practice (wirestead#737). No Python API
  changes.

## 0.10.2 - 2026-11-21

### Changed

- Bind to core v0.10.2, a bug-fix release: an enabled idle timeout no longer
  closes a connection right after data that arrived before the deadline
  (wirestead#726), `LineFramer` keeps a `max_length` line whose delimiter is
  split across reads (wirestead#727), and large frames are staged with far
  fewer reallocations (wirestead#725). No Python API changes.

## 0.10.1 - 2026-10-29

### Added

- CPython 3.14 build, CI, and installed-wheel smoke targets on all wheel platforms.
- Release-blocking Ubuntu 20.04/managed Python 3.12, 22.04/default 3.10,
  24.04/default 3.12, and 26.04/default 3.14 wheel checks on x86_64 and aarch64.
  All combinations passed Release workflow validation on 2026-10-20.

### Changed

- Bind to core v0.10.1, a bug-fix release: it fixes a heap corruption in
  `TcpClient` when its executor was read while `start()` replaced the socket
  (wirestead#717), and a segfault at process exit. No Python API changes.

- Document the Ubuntu LTS and Python lifecycle policy: retain the Python 3.10
  floor, do not restore 3.8/3.9, and require six months' notice plus a minor or
  major release for support removals. Keep the manylinux_2_28 baseline.

## 0.10.0 - 2026-10-02

### Changed

- Bind to core v0.10.0. Python sends still return `bool`; see the entries
  below for what core v0.10 changes underneath. Supported core line is now
  0.10.x. The separate structured-core CI cells are gone, since the release
  core is that API.

- With core v0.10, invalid settings raise `ValueError` instead of being clamped:
  a `backpressure_threshold` outside 1 KiB-100 MiB, and a `Serial` device name
  that is neither `/dev/...` nor `COMn`, which is now checked at construction
  rather than at `start()`. Two tests relied on the old clamping and now use
  values valid under both core generations. The structured-core CI check moves
  to core a5d960a3f.

- Preserve Python bool send/broadcast results when building against core's
  structured SendResult and FanoutResult APIs. Explicit conversion supports
  both the pinned v0.9.6 core and post-D3 core without exposing unregistered
  C++ result types. Broadcast remains true when any target accepts.
- Test both core API generations on Linux, macOS and Windows; align the local
  verification script's pybind11 range with the declared 3.x build requirement.

- Build against pybind11 3.x. `pyproject.toml` had allowed `>=2.13,<4` since the
  bindings landed, but all four CI and release install lines pinned
  `>=2.13,<3`, so the 3.x half of the declared range was never built or tested
  and a Dependabot bump to `>=3.1.0` failed the sdist job with
  `Unmet dependencies: wanted <4,>=3.1.0, found 2.13.6`. Both now say
  `>=3.1.0,<4`, which is one tested range instead of a tested one and an
  aspirational one.

  Verified locally against pybind11 3.1.0: the wheel builds and the full suite
  passes 24/24 with `WIRESTEAD_PYTHON_RUN_LOOPBACK_TESTS=1`, including the
  GIL-release and real-loopback tests. The binding uses no API that 3.x removed.

  Source builds now need pybind11 3.1.0 or newer. Wheels are unaffected.

- Regenerated `src/wirestead/_core.pyi` under pybind11 3.1.0. 3.x annotates
  enum `__eq__`/`__ne__` as overloads and widens integer parameters to
  `typing.SupportsInt | typing.SupportsIndex`, and the stub no longer imports
  `typing_extensions`. Nothing about the runtime API changed; without
  regenerating, CI's "Check type stubs are up to date" step would fail on the
  version bump alone.

## 0.9.6 - 2026-08-30

### Added

- Added a type stub for the compiled extension, `src/wirestead/_core.pyi`, and
  ship it in the wheel. The package already carried a `py.typed` marker, which
  told type checkers to analyze it while every public name came from an
  unstubbed binary extension: mypy reported `Module has no attribute
  "TcpClient"` and one error per symbol used, so the package could not be used
  from a type-checked project at all. The stub is committed rather than
  generated at build time, because the wheels cover four platforms and a
  cross-compiled manylinux aarch64 target; `scripts/generate_stubs.sh`
  regenerates it and CI diffs the result to catch drift.

  Known gap: the stub declares `backpressure_threshold` and
  `backpressure_strategy` as readable, because pybind11 sees a property with a
  getter. Reading either still raises `AttributeError` at runtime, so a type
  checker will not flag a read that fails. Core v0.9.6 adds those getters, so the
  binding can expose real properties; that change is not in this release.

- Added integration coverage asserting that blocking send paths release the GIL,
  covering `TcpServer.send_to`, `UdsServer.send_to`, and `UdsClient.send_line`.
  `Serial`, `UdpServer.send_to`, and every `broadcast` are documented in the
  test module as uncovered, with the measured reason each one cannot be
  exercised.

### Fixed

- Released the GIL around blocking send paths on `Serial.send`/`send_line`,
  `UdsClient.send`/`send_line`, and `send_to` on `TcpServer`, `UdsServer`, and
  `UdpServer`. Under the default `Reliable` backpressure strategy these calls
  block until send-queue pressure is relieved; holding the GIL across that wait
  froze every other Python thread, so the interpreter could not drain the queue
  or call `stop()` to recover. `TcpClient` and `UdpClient` already released the
  GIL and are unaffected.

### Changed

- `broadcast` on `TcpServer`, `UdsServer`, and `UdpServer` also releases the GIL
  around the fan-out. Unlike the paths above this is not a deadlock fix: the
  core delegates `broadcast` to `try_broadcast` even in `Reliable` mode, so it
  never waits on backpressure.

## v0.9.5

Released against Wirestead C++ core v0.9.5.

No Python API changed. The core it binds to lowered its minimum Boost from 1.83
to 1.74 and stopped building tests by default; neither is visible from Python,
and the wheels are unaffected either way since they build the core through vcpkg
with `WIRESTEAD_BUILD_TESTS=OFF` already.

## v0.9.4

Released against Wirestead C++ core v0.9.4.

### Added

- `stats()` and `reset_stats()` on every transport, returning a `RuntimeStats`
  snapshot with the full set of counters: bytes and messages accepted, sent and
  received; failed sends; dropped bytes and messages; backpressure events;
  queued, pending and peak queue bytes; and whether backpressure is currently
  active.

  The C++ core has carried these since before the Python package existed, but
  none of it was bound, so Python callers could configure
  `backpressure_strategy` and subscribe to `on_backpressure` while having no way
  to read the result. That gap was worst under `BackpressureStrategy.BestEffort`,
  where the callback is not a reliable loss signal: dropping is what holds the
  queue below the threshold that would fire it, so a server discarding hundreds
  of megabytes can report `backpressure_events == 0` throughout. Discarded data
  had no observable signal at all from Python. `dropped_bytes` and
  `dropped_messages` now provide one.

## v0.9.3

Release aligned with Wirestead C++ core 0.9.3.

No Python API changed. The core it binds to did: sustained throughput on the
Jetson Orin Nano rose 2.3x to 5.2x on TCP and UDS for payloads from 64 B to
4 KiB, from draining several queued buffers into one scatter-gather write
instead of one send syscall per message, and the receive path no longer
allocates per delivered message. Both reach Python users by rebuilding against
the newer core; nothing in the binding had to change to pick them up.

Core v0.9.3 also collapsed the C++ builder return convention, which is a
breaking change for C++ callers. The Python binding does not use the builder
API, so it is unaffected.

## v0.9.2

Release aligned with Wirestead C++ core 0.9.2.

### Added

- Expanded the wheel build matrix to CPython 3.11 and 3.13, so wheels now cover
  CPython 3.10 through 3.13 across the declared Linux, macOS, and Windows wheel
  targets. v0.9.1 shipped 3.8, 3.10, and 3.12.
- Added a CI check that resolves the `test` extra against the installed
  package's own metadata for the running interpreter, so a dependency floor
  with no distribution for a supported Python version fails CI instead of
  reaching PyPI.
- Added a CI job that builds the source distribution and installs it against a
  Wirestead core checkout. The source distribution is published to PyPI and is
  what `pip` falls back to on platforms without a wheel, but nothing installed
  it before, so a file missing from it would have surfaced only for users.
- Added installed-wheel consumer smoke validation that installs the built wheel
  into a fresh virtual environment from a downloaded artifact, verifies the
  imported module is not coming from the source tree, checks the public version,
  and runs TCP and UDP loopback over `127.0.0.1`.
- Added UDP loopback integration coverage for the Python bindings.
- Added a weekly `vcpkg baseline sync` workflow that proposes a
  `VCPKG_BASELINE` bump as a reviewable pull request, copying the core
  repository's value so that a commit is cleared by the core CI, which builds
  Linux ARM64, before reaching the manylinux aarch64 release wheels here.

### Changed

- Use the runtime `_version.py` value as the package, CMake, test, and wheel
  validation version source, and centralize the compatible core Git ref in
  `WIRESTEAD_CORE_REF`.
- Validate synchronous, asyncio, and installed-wheel UDS loopback behavior on
  Windows instead of excluding Windows from the UDS test suite.
- Aligned PyPI metadata URLs, Python classifiers, README support tables, and CI
  build dependency pins with the current 0.9.x support policy.
- Re-enabled vcpkg package consumption in CI now that `wirestead` is available
  from the official vcpkg registry.
- Pin the `microsoft/vcpkg` checkout used by CI and the release workflow to a
  reviewed commit recorded in `VCPKG_BASELINE`, instead of cloning whatever is
  on its default branch at build time. Release builds of the same commit are
  now reproducible rather than exposed to upstream drift.

### Removed

- Dropped support for Python 3.8 and 3.9. `requires-python` is now `>=3.10`,
  and the wheel, CI, and consumer-smoke matrices no longer build those
  interpreters. Both are past upstream end-of-life (3.8 in October 2024, 3.9 in
  October 2025), the C++ core targets C++20 toolchains that the distributions
  shipping those interpreters do not provide by default, and PyPI download data
  for v0.9.0 and v0.9.1 recorded no installs on either version. `pip` resolves
  existing 3.8 and 3.9 environments to v0.9.1, so they are pinned rather than
  broken.

### Fixed

- A source build that cannot find a Wirestead C++ core now explains why and
  how to supply one, instead of failing with a bare `find_package` error. This
  is the failure users hit when `pip` falls back to the source distribution on
  a platform with no matching wheel.
- Fixed the `test` extra pinning a `pytest-asyncio` floor with no distribution
  for every supported interpreter, which made `pip install wirestead[test]`
  fail to resolve on the Python 3.8 and 3.9 wheels published in v0.9.1.

## v0.9.1

Release aligned with Wirestead C++ core 0.9.1.

### Added

- Published `wirestead` to PyPI. Prebuilt wheels are available for Linux
  (manylinux x86_64 and aarch64), macOS (arm64), and Windows (amd64) on
  Python 3.8, 3.10, and 3.12; `pip install wirestead` no longer requires a
  local C++ toolchain or Wirestead core checkout.

### Removed

- Removed the `unilink` and `unilink_py` source compatibility shims. Import
  `wirestead` instead.

## v0.9.0

Release aligned with Wirestead C++ core 0.9.0.

### Changed

- Renamed the canonical Python distribution and import package to `wirestead`.
- Moved the compiled extension to `wirestead._core`.
- Updated the build to consume the canonical Wirestead C++ package, target, and
  headers.

### Compatibility

- Kept `import unilink` and `import unilink_py` as source compatibility shims
  that re-export the `wirestead` package.
- Kept `UNILINK_CORE_SOURCE_DIR` as a build-time fallback for
  `WIRESTEAD_CORE_SOURCE_DIR`.

## v0.7.4

Release aligned with unilink C++ core 0.7.4.

### Changed

- Synced Python package metadata, runtime version, tests, documentation, and
  CI validation with the unilink C++ core 0.7.4 release line.
- Kept build and release dependency installation aligned with pybind11 2.x.

## v0.7.3

### Changed

- Synced Python package metadata with the unilink C++ core 0.7.3 release line.
- Updated CI to validate against unilink core `v0.7.3`.
- Clarified minor-line compatibility policy for `unilink-python`.

## v0.7.2

Initial split release aligned with unilink C++ core 0.7.2.

### Added

- pybind11 bindings migrated from the unilink core repository.
- scikit-build-core packaging for the `unilink` Python package.
- Local unilink core source build mode through `UNILINK_CORE_SOURCE_DIR`.
- Installed unilink CMake package build mode through `CMAKE_PREFIX_PATH`.
- Compatibility import shim for `unilink_py`.
- Import and API smoke tests.
- Linux, macOS, and Windows CI for Python 3.8, 3.10, and 3.12.

### Notes

- The Python API remains experimental while the unilink C++ public API is
  pre-1.0.
- unilink-python follows the unilink core minor release line. The 0.7.x Python
  package line targets the 0.7.x core line.
- Patch releases may contain Python-only packaging, CI, documentation, or
  binding fixes as long as they remain compatible with the same core minor
  release line.

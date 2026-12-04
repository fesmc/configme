# Changelog

Notable changes to `configme`. Entries before 0.14.0 were reconstructed from
the git history, so they summarise rather than record what was written at the
time.

The project follows [semantic versioning](https://semver.org) loosely: minor
for new capability, patch for fixes and refinements. Functionality changes are
expected to come with a version bump.

## 0.16.3

### Added

- Package `cism` (fesmc/CISM, the fork with kryos' host interface `cism_api`):
  clone-only (CISM builds with CMake by its own scripts) with
  `clone_policy = "prompt"`, in the `kryos` orchestrator's `data_packages`.

## 0.16.2

### Added

- Package `PaleoEmu` (fesmc/PaleoEmu, no configuration: kryos builds its
  Fortran module), in the default set of the `kryos` orchestrator.

## 0.16.1

### Changed

- `kryos` orchestrator: vilma2 and PlasticIceSheet join the default set, so
  `configme install kryos` clones and configures every backend with an
  adapter (the manifest pins their refs; before, they were cloned by hand).

## 0.16.0

### Added

- `configme deps`: generate Fortran module dependency rules (`config/deps.mk`)
  from `module`/`submodule`/`use`/`include` statements, with `vpath`, the
  library object list, and `$(<module>_obj)` selection for a module defined
  in two files (backend + stub).
- `[package.fortran_deps]` / `[orchestrator.fortran_deps]`: generate the
  dependencies during `configme config`/`install`/`upgrade`; fails if the
  template does not include the output file.
- `kryos` orchestrator (fesm-utils, yelmo, FastIsostasy, FastHydrology, chion,
  insol), with dependency generation from `src/`.

## 0.15.7

### Changed

- `yelmox` default package set includes `insol` (yelmox links `libinsol.a`
  instead of vendoring `libs/insol`); the `insol` package is no longer
  described as standalone.

## 0.15.6

### Changed

- `yelmox` `data_link` includes `fesmdata` (FesmData v2 products, `$FESMDATA/products`).

## 0.15.5

### Changed

- `yelmox` default package set includes `chion` (yelmox `surface_method = "chion"`).

## 0.15.4

### Changed

- `vilma2` now clones from `fesmc/vilma2` (repo renamed from `fesmc/vilma`).

## 0.15.2

### Changed

- New VILMA (`fesmc/vilma`) registered as `vilma2` (installs into `vilma2/`),
  pairing with the legacy `vilma1` to avoid ambiguity during the transition.

## 0.15.1

### Changed

- `FastEarth3D` renamed to `vilma` (repo `fesmc/vilma`), both as orchestrator
  and as climber-x component.
- Legacy VILMA (`cxesmc/vilma`) renamed to `vilma1`; climber-x places it at
  `src/vilma1`.

## 0.15.0

### Added

- `aeros` package — fast global atmospheric model (spectral primitive-equation
  core, built as `libaeros.a`). Standalone for now: it is intended to couple to
  climber-x's ocean and to yelmo, but not before its own M4/M5 milestones, so
  it is not yet a component of any orchestrator. Depends on fesm-utils, which
  also supplies the SHTns and FFTW builds it links.

## 0.14.1

### Changed

- `insol` package: dropped the fesm-utils link. The library is now standalone
  (no netCDF, no fesm-utils) after its irradiance side moved to the shared
  orbital solution.

## 0.14.0

### Added

- `insol` package — orbital solution and insolation library. Standalone: not a
  component of any orchestrator, since yelmox vendors the insolation source
  under `libs/insol` rather than consuming the package.
- `chion` package.

## 0.13.3

### Changed

- `configme status`: package-centric table with a tree layout, fewer commands.

## 0.13.2

### Fixed

- Silenced the `runme config init` "Next steps" noise.

## 0.13.1

### Changed

- `configme git` shows a `name:ref` label per repo in fan-out output.

## 0.13.0

### Changed

- Extras default the hpc name and account from an existing config instead of
  asking again.

## 0.12.0

### Added

- `@machine` sentinel in refs, for per-HPC component branches.

## 0.11.0 – 0.11.3

### Added

- `--color` flag; colorized install/upgrade/git/status output.
- `tracer` and `elsa` packages, nested under yelmo.
- Optional CLI ref to pin the orchestrator or component branch.

### Changed

- Manifest ref pins resolve recursively down nested checkouts.

## 0.10.0

### Added

- `fesm-utils` became a makefile-template package emitting MACHINE/COMPILER.

### Changed

- `configme install` front-loads prompts and runs extras before the slow build.

### Removed

- The `build.py` subsystem, now dead.

## 0.9.0 – 0.9.6

### Added

- Data-package model for auxiliary repos, documented in the README.
- `FastEarth3D` orchestrator and package, later moved to the fesmc org.
- `configme check machine` to detect the CPU `-march`.
- `-march` tuning for `awi_albedo` (znver2) and `dkrz_levante` (znver3).
- `--repos` accepts a path, not just a package name.

### Fixed

- Do not trust an old gcc that under-reports `-march`.

## 0.8.0 – 0.8.2

### Added

- `data_packages`, the `prompt` clone policy, and an upgrade reminder.
- Per-repo `protocol` clone-transport override.
- runme/pip tools treated as version-pinnable dependencies.

### Changed

- Package `optional` flag generalized into a `clone_policy` enum.
- `climber-x-input` migrated to a data package; the `git_repo` extra removed.

## 0.7.0 – 0.7.8

### Added

- `--link` / `links.toml` to reuse an existing on-disk package checkout.
- `nest` links, cloning a dependency inside its consumer's checkout.
- `chinook` machine (UAF).
- `configme update <ref>` installs from a branch, tag or SHA.

### Fixed

- 30s hang in `hostname_machine()` on macOS with no PTR record.
- `root_for` treating any cwd containing `.configme/` as the primary checkout.
- Self-referential symlinks refused in `link_external` and `data_link`.
- Loud failure when a `common.mk` exists but the template does not include it.

## 0.5.0 – 0.6.11

### Added

- `configme status`, a read-only inspector, plus a pending block in the
  install/config summaries.
- `configme git`: fan-out of a git command across managed repos.
- `configme install runme` shortcut.
- `FastHydrology` as a managed package, wired into yelmo and yelmox.
- `[package.artifacts]` schema for build-completeness probing.

### Changed

- Re-install is idempotent: set links and built packages are skipped.
- `common.mk` is no longer inlined; the template's own `include` pulls it in.

### Fixed

- `runme_config` targets `.runme/config.toml` (TOML, not JSON).
- Pull skipped on detached HEAD during `configme upgrade`.

## 0.4.0 – 0.4.12

### Added

- `climber-x` onboarding: root layout, yelmo ref, runme/input extras,
  bgc/vilma.
- `configme update`, self-updating via `pip install -U`.
- netCDF library rpath embedded so binaries find shared libs at runtime.

### Changed

- Manifest deps can pin component refs, overriding orchestrator defaults.
- Pinned component refs enforced on existing checkouts.

## 0.2.0 – 0.2.2

### Added

- Per-component git refs, non-GitHub hosts, optional and clone-only packages.
- `configme upgrade` to pull and reconfigure installed stacks.

### Changed

- Primary checkout detected by Makefile template rather than directory name.
- Install summary reports the real build outcome (built/deferred/failed).

## 0.1.0 – 0.1.4

Initial release and early iteration.

### Added

- `configme list`, `netcdf`, `config`, `install`, `init`.
- Makefile generation from a package's `config/Makefile` template plus shared
  machine/compiler fragments, with netCDF auto-detected.
- `.configme` contract, manifest, and multi-package configuration.
- Typed orchestrator extras: `pip_package`, `runme_config`, `data_link`.
- Onboarding for yelmox, yelmo, FastIsostasy, rembo1, coordinates, climber-x.
- Machine/compiler fragment authoring: `show`, `new`, and an escape valve.
- Machine auto-detection from hostname, FQDN, and OS platform.

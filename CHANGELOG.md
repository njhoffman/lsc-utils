# Changelog

All notable changes to lsc-utils. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [semantic versioning](https://semver.org/).

## [Unreleased]

## [0.3.1] - 2026-11-27

### Changed

- `just test` runs through `~/.shell/scripts/test-progress` when it is installed: results
  stream with a live view, and each run is kept in `~/.local/state/test-progress`
  (`TEST_PROGRESS_MODE=pane` or `events just test` picks the view). Without it the recipe
  runs cargo test as before.

## [0.3.0] - 2026-04-15

### Added

- Tree mode (`--tree[=DEPTH]`, `-L`) with a cycle guard.
- `--indicator-style`, and OSC-8 `--hyperlink` wrapping.
- README, and the colorls man page ported.

## [0.2.0] - 2026-04-15

### Added

- The first release: colorls-compatible listings in Rust. Bundled colorls YAML assets with a
  user overlay; theme and icon layers (`--color`, `--dark`, `--light`); grid and
  one-per-line output; long listings (mode bits, sizes, mtime, owner/group, report); sort and
  group flags (`-t`, `-S`, `-X`, `-U`, `--sort`, `-r`, `--sd`, `--sf`); git status through
  libgit2 (`--gs`).

# Changelog

All notable changes to Traktor Bridge are documented here.

This project follows [Semantic Versioning 2.0.0](https://semver.org/):

- **MAJOR**: incompatible public API changes
- **MINOR**: backward-compatible functionality
- **PATCH**: backward-compatible fixes

## [2.2.0] (2027-01-01)

### Changed
- Adopt `abuzucom/agents` v2.92.0. The set covers the policy, its copies,
  the hooks, the checkers, the skills, the policy tests, and five workflows.
  `docs/template-drift.md` lists the local differences.
- Review pull requests with `abuzucom/agents-personas` v1.19.1. The foucault,
  euler, and freeman reviews run on every pull request. The adorno, generay,
  and havel reviews run on a label.
- Rename `readme.md` to `README.md`. The policy tests read that exact name.
- Use a placeholder user name in sample paths. The local path gate rejects
  other names.
- Approve the account name in one tracked compiled Python file.

### Added

- Added a Roadmap section to the README. It links the task index in the
  GitHub issues.

### Fixed

- Prevented export-format changes from dereferencing a nonexistent CDJ model control.
- Aligned M3U UI state handling with the visible `M3U` format name.
- Detected Traktor Pro 4 feature markers even when their XML elements are empty.
- Preserved all PDB track string offsets and rejected rows that cannot fit a page.
- Preserved PDB page sizes and reference table types during serialization.
- Aligned DeviceSQL row index offsets to avoid heap data corruption near page capacity.
- Extracted DeviceSQL page index group size into the named constant `INDEX_GROUP_SIZE`.
- Normalized Windows and POSIX absolute paths before CDJ export.
- Rejected negative conversion track counts and corrected Rekordbox XML time estimates.
- Reported conversion cancellation when cancelled before or during export execution.
- Made track validation tolerate cue dictionaries without a hotcue field.

## [2.1.0] (2026-08-08)

### Added

- Traktor Pro 4/NML v20 parsing support, including flexible beat grids, cue colors, stem metadata, lock metadata, and floating-point playtime.
- Preservation of dynamic smart-list and search expressions during parsing.
- Traktor Pro 4 parser regression test coverage.
- Hashed dependency lockfile in `requirements.lock`.
- `converter_config.example.json` for first-run configuration.

### Changed

- Adopted SemVer with the canonical application version in `version.py`.
- Applied the ABUZUCOM dark visual system with Libre Franklin and Cousine typography.
- Removed improvised emoji and color treatments from the interface.
- Updated ABUZUCOM branding, repository links, licensing, attribution, and documentation.
- Exporters now report failed operations instead of silently returning success.

### Fixed

- Escaped log messages before rendering them as rich text.
- Improved handling of missing source files and failed export writes.

### Security

- Hardened NML XML parsing against external entities, DTDs, network access, and oversized XML trees.
- Added `.gitignore` coverage for local configuration, logs, caches, virtual environments, and generated exports.

### Documentation

- Documented the current Python 3.13+ setup, cross-platform usage, supported NML versions, and known T4 limitations.

[Unreleased]: https://github.com/abuzucom/Traktor-Bridge/compare/v2.1.0...HEAD
[2.1.0]: https://github.com/abuzucom/Traktor-Bridge/releases/tag/v2.1.0

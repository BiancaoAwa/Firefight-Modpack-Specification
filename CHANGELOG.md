# Changelog

## [Unreleased]

## [0.1.0] - 2026-10-20

### Added

- Package layout with the game-native payload under `Mod/`, the metadata file
  `Mod_Information.toml`, `README.md`, `LICENSE` and `DOCS/`.
- Field table for `Mod_Information.toml`, including `spec_version`, the version of this document
  the package conforms to (`"0.1.0"`).
- Rules for localised documentation file names and their resolution order.
- Import procedure for consumers, including the legacy path for packages without metadata.
- Validation table that separates errors from warnings and covers archive entries, payload
  discovery, metadata fields and documentation references.
- Compatibility rules for future changes to the format.
- Translations of the specification: Simplified Chinese at `docs/spec.zh.md`, Traditional Chinese
  with Taiwan usage at `docs/spec.zh-TW.md`, and Russian at `docs/spec.ru.md`.
- Statement that the English text is normative and the translated files follow it.
- Definition of a bundle: an archive carrying several mods belongs to a separate format outside
  this document.

### Changed

- Normative documents are placed under `docs/`; the repository root holds `README.md`,
  `CHANGELOG.md`, `LICENSE` and `.gitattributes`.
- The requirement column of sections 4 to 8 states producer obligations only; a consumer classifies
  a package by the table in section 10, where a specific row takes precedence over a general one.
- Archive entries are limited to store and deflate; symbolic links, encrypted entries and duplicate
  normalised paths are rejected.
- Names fixed by the specification are written in the stated case by producers and matched ASCII
  case-insensitively by consumers.
- `id` must start with a lower case letter or digit; `name` and `description` lengths count Unicode
  characters.
- `spec_version` is a string carrying the version of this document (`"0.1.0"`) in place of a
  separate integer format version.
- `update_code` is merged into `version_code`, which orders releases; releases with the same
  `version_code` are ordered by `version_name` compared component by component.
- `homepage` is replaced by `links`, an optional array of user-facing links with a required `https`
  URL and an optional title.
- `game_version` becomes a table of game releases: `target` (REQUIRED), `min`, `max` and `dev`.
  Game version strings are dotted integers compared component by component.
- The agreement between the `license` field and `LICENSE` is a producer recommendation and not a
  ground for rejection.
- Documentation file stems no longer contain `_`, which is reserved as the language separator.

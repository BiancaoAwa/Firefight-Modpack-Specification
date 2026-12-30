# Changelog

All notable changes to the Firefight Modpack Specification are recorded in this file. The format follows Keep a Changelog, and version numbers follow Semantic Versioning.

## [Unreleased]

## [0.1.0] - 2026-12-31

### Added

- Package layout: one package carries one mod, with the game-native payload under `Mod/`, metadata in `Mod_Information.toml`, and `README.md`, `LICENSE` and `DOCS/` at the package root.
- Field table for `Mod_Information.toml`: `spec_version`, `name`, `version_name`, `version_code`, `game_version`, `authors`, `id`, `license`, `description`, `links` and `docs`.
- `spec_version`, the version of this document the package conforms to (`"0.1.0"`).
- `version_code`, the non-negative integer that orders releases of one mod; releases with the same `version_code` are ordered by `version_name`, compared component by component.
- `game_version`, a table of game releases: `target` (REQUIRED), `min`, `max` and `dev`. Game version strings are dotted integers compared component by component.
- `links`, an optional array of links the consumer presents to the user, each with a required `https` URL and an optional display title.
- `id` starts with a lower case letter or digit; `name` and `description` lengths count Unicode characters.
- `license` as an SPDX licence expression; its agreement with `LICENSE` is a producer recommendation and not a ground for rejection.
- Rules for localised documentation file names and their resolution order; file stems exclude `_`, which is reserved as the language separator.
- Import procedure for consumers, including the legacy path for packages without metadata.
- Validation table for consumers that separates errors from warnings and covers archive entries, payload discovery, metadata fields and documentation references; the requirement column of sections 4 to 8 states producer obligations only, and a specific row takes precedence over a general one.
- Archive rules: entries use the store or deflate method only; symbolic links, encrypted entries and duplicate normalised paths are rejected; names fixed by the specification are written in the stated case by producers and matched ASCII case-insensitively by consumers.
- Compatibility rules for future changes to the format.
- Definition of a bundle: an archive carrying several mods belongs to a separate format outside this document.
- Translations of the specification: Simplified Chinese at `docs/spec.zh.md`, Traditional Chinese with Taiwan usage at `docs/spec.zh-TW.md`, and Russian at `docs/spec.ru.md`; the English text is normative and the translated files follow it.
- Normative documents under `docs/`; the repository root holds `README.md`, `CHANGELOG.md`, `LICENSE` and `.gitattributes`.

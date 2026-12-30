# Changelog

All notable changes to the Firefight Modpack Specification are recorded in this file. The format follows Keep a Changelog, and version numbers follow Semantic Versioning.

## [Unreleased]

## [0.2.0] - 2026-12-31

### Added

- Bundles (`.ffmods`), defined in section 9: a ZIP archive whose root holds one or more member directories, each a package member or a legacy member.
- Package members, read as packages under sections 4 to 8 with the member directory as the package root, and legacy members, read as legacy packages whose payload root is the member directory.
- Bundle layout example in section 9.3 and the bundle import procedure in section 9.4: members are handled in name order, an error rejects only the member it concerns, and the other members are imported.
- Archive classification in section 10, step 2: an archive whose root holds `Mod/` or a metadata file is a package, and an archive holding member directories is a bundle, except a single legacy directory, which stays a legacy package.
- Bundle conditions in the validation table of section 11: a directory that is neither kind is ignored, duplicate `id` across members is a warning, and a consumer without bundle support rejects the bundle and reports it.
- `package root` and `member directory` entries in the terminology table.

### Changed

- Section numbering: bundles are section 9; the import procedure, validation, versioning and out of scope become sections 10 to 13. References throughout the document follow.
- `spec_version` in the metadata example is `"0.2.0"`.
- Out of scope now names nested bundles and dependency resolution between mods instead of bundles in general.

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

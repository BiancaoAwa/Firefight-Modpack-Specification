# Changelog

All notable changes to the Firefight Modpack Specification are recorded in this file. The format follows Keep a Changelog, and version numbers follow Semantic Versioning.

## [Unreleased]

## [0.2.0] - 2026-12-31

### Added

- Bundles (`.ffmods`), defined in section 9: a ZIP archive whose root holds one or more member directories, each a package member or a legacy member; a bundle with one member is still a bundle.
- Package members, read as packages under sections 4 to 8 with the member directory as the package root, and legacy members, read as legacy packages whose payload root is the member directory. Both kinds are recognised by what the member directory directly contains.
- Bundle layout example in section 9.3 and the bundle import procedure in section 9.4: members are handled in name order, an error rejects only the member it concerns, and the other members are imported.
- Bundle import report: each rejected or warned member reports its member directory name, condition and error location, and partial success is allowed. Atomicity applies per member, and only an archive-level error rejects the whole bundle.
- Member identity: the member directory name together with the accepted `id`, or the pair of `name` and archive file name. Two members with the same `id` are imported as separate library entries and never merged or overwritten. The consumer chooses how the key is encoded, but members of one bundle must get different keys; a single-member bundle may omit the member name from its key.
- Archive classification in section 10, step 2: archive metadata of the archiving system is excluded before classification; a root holding `Mod/` or a metadata file is a package, a root holding `mod.txt` is a legacy package, a root holding member directories is a bundle, a single directory at any depth holding `mod.txt` is a legacy package, and anything else is rejected.
- Prohibition on the consumer placing its own files (sidecars, indexes, library metadata) into the payload directory.
- Bundle conditions in the validation table of section 11: archive metadata of the archiving system is ignored silently, an unknown top-level entry is ignored and may be warned, duplicate `id` across members is the warning `dup_id`, and a consumer without bundle support rejects the bundle and reports it.
- Reserved condition names `toomany` and `toobig` for entry, member and size limits, and reference defaults for consumers that set such limits: 32 members, 4096 entries, 256 MiB per entry, 512 MiB or 100 times the archive size, and 512 KiB for a metadata file; checking the declared uncompressed sizes before extraction is recommended.
- `package root` and `member directory` entries in the terminology table.

### Changed

- Section numbering: bundles are section 9; the import procedure, validation, versioning and out of scope become sections 10 to 13. References throughout the document follow.
- `spec_version` in the metadata example is `"0.2.0"`.
- Out of scope now names nested bundles and dependency resolution between mods instead of bundles in general.
- Member directories are recommended to use an ASCII name matching `[A-Za-z0-9][A-Za-z0-9._-]{0,63}`; consumers treat the name as opaque.
- README and `docs/flow.md` describe the current consumers: the mod manager reads single packages only and rejects bundles; the mod editor packs single packages only.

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

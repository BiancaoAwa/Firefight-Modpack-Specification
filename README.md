# Firefight Modpack Format

Defines the package format for Firefight mods: one archive holding one mod's game-ready payload under
`Mod/`, the metadata file `Mod_Information.toml`, and optional documentation under `DOCS/`.

Version 0.1.0. Format version `spec_version = 1`.

A package carries one mod. An archive carrying several mods is a bundle and belongs to a separate
format outside this document.

The English text in `docs/spec.md` is normative; `docs/spec.zh.md` is its Chinese translation.

## Documents

| Path | Content |
| --- | --- |
| `docs/spec.md` | Normative specification, English. |
| `docs/spec.zh.md` | Chinese translation of the specification. |
| `docs/flow.md` | Repository structure, publishing, pending work. |
| `CHANGELOG.md` | Document versions and their entries. |
| `LICENSE` | Licence text, CC BY-SA 4.0. |

## Package layout

```
<name>.ffmod
├── Mod/
│   ├── Data/
│   ├── Images/
│   ├── Sounds/
│   └── mod.txt
├── README.md
├── Mod_Information.toml
├── LICENSE
└── DOCS/
    ├── About.md
    └── About_zh.md
```

## Status

The format is defined; consumers are aligning to it. The Android mod manager is the first consumer.

- The mod manager imports packages through the legacy path and discards archive-root metadata.
- The mod editor's pack step writes no metadata file into the archive; the project's
  `ModInformation.toml` uses the editor's own layout and is not the package metadata file.

The gap list is maintained in `docs/flow.md`.

## Two version numbers

- `spec_version`, an integer in `Mod_Information.toml`, identifies the format. Adding an optional
  field keeps it; a new required field or a change of meaning increments it.
- The document version follows semantic versioning and is recorded in `CHANGELOG.md`. A tag `vX.Y.Z`
  marks a published document version.

## Related repositories

- `BiancaoAwa/Firefight-Mod-Manager-Android` — the in-game Android mod manager, first consumer.
- `BiancaoAwa/firefight-mod-editor-open` — the desktop mod editor.

## Licence

The specification text is licensed under Creative Commons Attribution-ShareAlike 4.0 International.
See `LICENSE`.

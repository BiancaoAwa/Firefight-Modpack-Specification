# Firefight Modpack Format

Defines the package format for Firefight mods: one archive holding one mod's game-ready payload
under `Mod/`, the metadata file `Mod_Information.toml`, and optional documentation under `DOCS/`.
It also defines bundles: one `.ffmods` archive holding several mods, each in its own member
directory (section 9 of the specification).

Version 0.2.0. A package declares `spec_version = "0.2.0"`.

A package carries one mod. A bundle carries one or more mods; each member is a package or a legacy
payload. Bundles nested inside a bundle are outside the specification.

The English text in `docs/spec.md` is normative. Translations: `docs/spec.zh.md` (Simplified
Chinese), `docs/spec.zh-TW.md` (Traditional Chinese, Taiwan usage) and `docs/spec.ru.md` (Russian).

## Documents

| Path | Content |
| --- | --- |
| `docs/spec.md` | Normative specification, English. |
| `docs/spec.zh.md` | Simplified Chinese translation. |
| `docs/spec.zh-TW.md` | Traditional Chinese translation, Taiwan usage. |
| `docs/spec.ru.md` | Russian translation. |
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

## Bundle layout

```
<name>.ffmods
├── example-overhaul/
│   ├── Mod/
│   │   └── mod.txt
│   ├── Mod_Information.toml
│   └── README.md
├── legacy-mod/
│   ├── mod.txt
│   └── Data/
├── README.md
└── LICENSE
```

## Status

The format is defined; consumers are aligning to it. The Android mod manager is the first consumer.

- The mod manager imports packages through the legacy path and discards archive-root metadata.
- The mod manager scans a multi-mod archive for payload directories; it does not yet read bundle
  members as packages under section 9.
- The mod editor's pack step writes no metadata file into the archive; the project's
  `ModInformation.toml` uses the editor's own layout and is not the package metadata file.

The gap list is maintained in `docs/flow.md`.

## Spec version

`spec_version` in `Mod_Information.toml` is the version of this document the package conforms to,
written as `X.Y.Z`. It equals the document version recorded in `CHANGELOG.md`. A tag `vX.Y.Z` marks
a published document version.

## Related repositories

- `BiancaoAwa/Firefight-Mod-Manager-Android` — the in-game Android mod manager, first consumer.
- `BiancaoAwa/firefight-mod-editor-open` — the desktop mod editor.

## Licence

The specification text is licensed under Creative Commons Attribution-ShareAlike 4.0 International.
See `LICENSE`.

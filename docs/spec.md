# Firefight Modpack Format

Version 0.1.0

## 1. Introduction

### 1.1 Purpose

This document defines a package format for distributing Firefight mods: one archive that carries a
single mod's game-ready payload, machine-readable metadata, and optional human documentation.

### 1.2 Scope

The format covers what a mod package contains and how a consumer reads it. It does not define the
content formats of the game itself; a payload consists of files the game already understands.

A package carries exactly one mod. An archive that carries several mods is a bundle; bundles belong
to a separate format and are outside this document.

The format is versioned independently of any game release. A package declares the game release it
targets in its metadata, so one format serves every release.

### 1.3 Audience

Producers write packages: the mod editor, build scripts, and authors who assemble archives by hand.
Consumers read packages: the in-game mod manager and any tool that inspects or installs mods.

### 1.4 Language

The English text of this document is normative. Translations follow it: `docs/spec.zh.md`
(Simplified Chinese), `docs/spec.zh-TW.md` (Traditional Chinese, Taiwan usage) and `docs/spec.ru.md`
(Russian). Where a translation and the English text differ, the English text prevails.

## 2. Conformance

### 2.1 Requirement keywords

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED,
NOT RECOMMENDED, MAY and OPTIONAL are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174]
when, and only when, they appear in all capitals, as shown here.

### 2.2 Conforming package

A package is conforming when it satisfies every MUST and MUST NOT in sections 4 to 8.

### 2.3 Conforming consumer

A consumer is conforming when it satisfies every MUST and MUST NOT in section 9, and classifies every
condition listed in section 10 with the result stated there.

Producers and consumers are independent; a package can be conforming while no conforming consumer
exists.

### 2.4 Producer obligations and consumer verdicts

The requirement column of every table in sections 4 to 8 states what a producer MUST or SHOULD do.
It is not a validation rule for consumers. A consumer classifies a package only by section 10;
where section 10 classifies a missing REQUIRED item as a warning, a consumer imports the package
and does not reject it.

## 3. Terminology

| Term | Definition |
| --- | --- |
| Package | One archive that carries one mod. |
| Payload | The file tree a consumer installs. |
| Payload root | The directory inside the archive that contains the payload. |
| Bundle | An archive that carries more than one mod. A bundle is not a package; it belongs to a separate format outside this document. |
| Consumer | Software that reads packages. |
| Producer | Software or person that writes packages. |
| Legacy package | A package without a metadata file, as produced before this document. |
| Spec version | The string `spec_version` declared inside a package: the version of this document the package conforms to. |
| Document version | The semantic version of this document, recorded in `CHANGELOG.md`; a package declares it as `spec_version`. |

## 4. Package

### 4.1 Archive

A package is a ZIP archive.

- Producers SHOULD name the file with the `.ffmod` extension.
- Consumers MUST accept both `.ffmod` and `.zip` regardless of the extension present.
- Producers MUST compress every entry with the store or deflate method. Consumers MUST support both.
  Encryption and every other compression method are outside this format.

### 4.2 Entry names

Entry names inside the archive are relative paths.

- Producers MUST separate path segments with the forward slash `/`.
- A consumer MUST treat the backslash `\` as an equivalent separator, because archives written on
  some platforms contain it.
- Entry names MUST NOT be absolute, MUST NOT contain a `..` segment, and MUST NOT contain a drive
  letter.
- A single path segment MUST NOT exceed 255 bytes.
- Every entry MUST be a regular file or a directory. Symbolic links are outside this format and MUST
  NOT appear in an archive.
- Two entries MUST NOT name the same path once separators and a trailing slash are normalised.
- Producers MUST write every name this document fixes (`Mod/`, `mod.txt`, `Mod_Information.toml`,
  `ModInformation.toml`, `README.md`, `LICENSE`, `DOCS/`) in the case shown. A consumer MUST match
  these names ASCII case-insensitively and MUST prefer the exact spelling when an exact and a
  differently cased entry both exist.
- A consumer MUST reject the whole archive when any entry violates this section, rather than
  skipping that entry.

### 4.3 Top-level entries

| Path | Requirement | Role |
| --- | --- | --- |
| `Mod/` | REQUIRED | Payload; see section 5. |
| `Mod_Information.toml` | REQUIRED | Metadata; see section 6. |
| `README.md` | RECOMMENDED | Readme for a person who unpacks the archive; see section 8. |
| `LICENSE` | RECOMMENDED; REQUIRED when the package redistributes third-party assets | Licence text; see section 8. |
| `DOCS/` | OPTIONAL | Documentation pages; see section 7. |

A producer MUST NOT place a second payload tree at the archive root. A consumer MUST ignore any
top-level entry outside this table and MUST NOT treat its presence as an error.

### 4.4 Example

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

## 5. Payload

The payload root is the entry `Mod/` at the archive root. A consumer installs the payload so that
its content becomes the content of the game's mod directory. In a legacy package the payload root
is the shallowest directory that directly contains `mod.txt` (section 9).

- `Mod/mod.txt` MUST exist and MUST be a regular file.
- `Mod/mod.txt` keeps the format the game reads. This document does not redefine it. A consumer MAY
  read its `<name>` tag for display. When the tag is absent the consumer MUST fall back to `name`
  from the metadata, and for a legacy package to the archive file name.
- `Mod/Data/`, `Mod/Images/` and `Mod/Sounds/` MAY be present in any combination.
- Paths inside the payload are relative to the payload root.
- The payload MUST NOT contain a nested `Mod/` directory.
- An archive contains at most one directory that directly contains `mod.txt`. More than one makes
  the archive a bundle (section 1.2).

A payload carries files in the game's own formats. Working files of a producer, for example
configuration sources that are compiled into a payload, do not belong in the payload.

## 6. Metadata

### 6.1 Location and encoding

The metadata file is TOML v1.0 encoded as UTF-8 without a byte order mark. It lives at the archive
root, beside the payload.

### 6.2 File name

- A producer MUST name the file `Mod_Information.toml`.
- A consumer MUST also accept `ModInformation.toml`, written without the underscore, and MUST prefer
  the underscored name when both are present.

### 6.3 Fields

In this section `X.Y.Z` denotes three non-negative decimal integers without leading zeros.

| Field | Type | Requirement | Meaning |
| --- | --- | --- | --- |
| `spec_version` | string | REQUIRED | Version of this document the package conforms to, as `X.Y.Z`: the document version in `CHANGELOG.md`. This document is `"0.1.0"`. |
| `name` | string | REQUIRED | Display name, 1 to 64 Unicode characters. |
| `version_name` | string | REQUIRED | Mod version as `X.Y.Z`: three decimal integers without leading zeros. |
| `version_code` | integer | REQUIRED | Non-negative integer that orders releases of one mod; a greater value denotes a newer release. |
| `game_version` | table | REQUIRED | Game releases the payload relates to; see below. |
| `authors` | array of strings | REQUIRED | One or more non-empty author names. |
| `id` | string | OPTIONAL | Stable identifier matching `[a-z0-9][a-z0-9._-]{0,63}`. |
| `license` | string | OPTIONAL | SPDX licence expression, for example `"MIT"`. |
| `description` | string | OPTIONAL | One line of plain text, at most 200 Unicode characters. |
| `links` | array of tables | OPTIONAL | Links the consumer presents to the user; see below. |
| `docs` | array of tables | OPTIONAL | Index of documentation pages; see section 7.3. |

A consumer MUST ignore fields it does not define. A consumer MUST NOT reject a package because an
OPTIONAL field is absent.

When `id` is absent, or is present and ignored under section 10, a consumer identifies the mod by the
pair of its `name` and the archive file name.

`game_version` is a table with the following keys. Each value is a game version string: one or more
non-negative decimal integers without leading zeros separated by dots, for example `"13.2.0"` or
`"13.2.0.0"`. Game version strings are compared component by component from the left as integers;
missing trailing components count as zero.

| Key | Type | Requirement | Meaning |
| --- | --- | --- | --- |
| `target` | string | REQUIRED | Target game version: the release the payload targets. |
| `min` | string | OPTIONAL | Minimum game version: the lowest release the payload is compatible with. |
| `max` | string | OPTIONAL | Maximum game version: the highest release the payload is compatible with. |
| `dev` | string | OPTIONAL | Development game version: the release the producer developed the payload against. Informational. |

A producer MUST NOT set `min` greater than `max` and SHOULD keep `target` between `min` and `max`
when both bounds are present. When `min` or `max` is absent, no bound on that side is declared. A
consumer that knows the running game version SHOULD tell the user when it lies outside the declared
bounds; the mismatch does not reject the package.

Releases of one mod are ordered by `version_code` first. When two packages carry the same
`version_code`, their `version_name` values are compared component by component as integers; the
greater one is the newer release.

Each entry of `links` accepts:

| Field | Type | Requirement | Meaning |
| --- | --- | --- | --- |
| `url` | string | REQUIRED | Absolute `https` URL. |
| `title` | string | OPTIONAL | Display title. Absent means the URL is shown as its own text. |

A consumer that shows package information to a user SHOULD present every accepted link with its
title and URL. A consumer without a link-capable interface MAY ignore the field.

### 6.4 Example

```toml
# Version of this document the package conforms to. REQUIRED. This document is "0.1.0".
spec_version = "0.1.0"

# Stable identifier. OPTIONAL. Must match [a-z0-9][a-z0-9._-]{0,63}.
id = "example-overhaul"

# Display name. REQUIRED. 1 to 64 Unicode characters.
name = "Example Overhaul"

# Mod version. REQUIRED. X.Y.Z, three decimal integers without leading zeros.
version_name = "1.0.0"

# Release order of the mod. REQUIRED. Non-negative; a greater value is a newer release.
version_code = 1

# Authors. REQUIRED. One or more non-empty names.
authors = ["Example Author"]

# Licence. OPTIONAL. SPDX expression; should agree with the LICENSE file.
license = "MIT"

# Description. OPTIONAL. One line of plain text, at most 200 characters.
description = "Replaces unit equipment tables."

# Game releases. REQUIRED table. Every key is a game version string such as "13.2.0" or "13.2.0.0".
# target: target game version, the release the payload targets. REQUIRED.
# min: minimum game version, the lowest compatible release. OPTIONAL.
# max: maximum game version, the highest compatible release. OPTIONAL.
# dev: development game version, the release the producer developed against. OPTIONAL, informational.
[game_version]
target = "13.2.0"
min = "13.2.0"
max = "13.3.0"
dev = "13.2.0"

# User-facing links. OPTIONAL. Each entry: url (REQUIRED, absolute https URL),
# title (OPTIONAL, defaults to the URL).
[[links]]
url = "https://example.invalid/overhaul"
title = "Mod page"

[[links]]
url = "https://example.invalid/overhaul/showcase"
title = "Showcase video"

# Documentation index. OPTIONAL. file is relative to the archive root,
# lang is recommended, title defaults to the file stem.
[[docs]]
file = "DOCS/About.md"
lang = "en"
title = "About"

[[docs]]
file = "DOCS/About_zh.md"
lang = "zh"
title = "关于"
```

## 7. Documentation directory

`DOCS/` holds Markdown pages for readers. Pages are UTF-8 encoded and use the `.md` extension.

### 7.1 File names

| Pattern | Role |
| --- | --- |
| `<stem>.md` | Page without a language tag. Treated as the default page. |
| `<stem>_<lang>.md` | Page localised to `<lang>`. |

`<stem>` matches `[A-Za-z0-9-]{1,64}`. The underscore is reserved as the separator before the
language tag. `<lang>` is a lower case two-letter ISO 639-1 code, optionally followed by `-` and an
upper case two-letter ISO 3166-1 alpha-2 region code, matching `[a-z]{2}(-[A-Z]{2})?`, for example
`zh` or `zh-CN`.

To list a page that the index does not name, a consumer splits the file name at its last underscore.
The part after it, without `.md`, is the language tag when it matches the pattern above, and the
part before it is the stem. A file name with no such suffix is a default page.

### 7.2 Resolution order

A consumer that needs a page in a requested language MUST try these names in order and MUST use the
first that exists:

1. `<stem>_<lang>-<REGION>.md`
2. `<stem>_<lang>.md`
3. `<stem>.md`

If none exists, the page is absent. A consumer MUST NOT fall back to a page with a different stem.

### 7.3 Index

The `docs` array lists the pages a consumer presents first. Each entry accepts:

| Field | Type | Requirement | Meaning |
| --- | --- | --- | --- |
| `file` | string | REQUIRED | Path relative to the archive root with `/` separators and no `..` segment, for example `DOCS/About.md`. |
| `lang` | string | RECOMMENDED | Language tag of the page. |
| `title` | string | OPTIONAL | Display title. Absent means the file stem. |

A page present in `DOCS/` but absent from the index remains valid and readable.

## 8. Readme and licence

`README.md` is Markdown written for a person who unpacks the archive outside the game. It SHOULD
state what the mod changes, which game release it targets, and how to install it. It MUST NOT be the
only place where information a consumer needs is recorded; metadata belongs in the metadata file.

`LICENSE` carries the licence text that applies to the package content. When the `license` field is
present, its SPDX identifier SHOULD agree with the text in `LICENSE`. A consumer cannot verify that
agreement and MUST NOT reject a package because of it.

## 9. Import procedure

A conforming consumer performs these steps in order.

1. Open the archive. Reject it when it is not a readable ZIP, when an entry is encrypted or uses a
   compression method other than store or deflate, or when an entry name violates section 4.2.
2. Determine the payload root:
   - the top-level entry `Mod/` when the archive has one;
   - otherwise the shallowest directory that directly contains `mod.txt`.

   Reject the package when no directory directly contains `mod.txt`, and when top-level `Mod/`
   exists but `Mod/mod.txt` is absent or is not a regular file.

   When the archive contains more than one directory that directly contains `mod.txt`, it is a
   bundle, not a package: reject it under this document. A consumer that also implements the bundle
   format handles such an archive there.

   Entries that are metadata of the archiving system rather than payload do not count when locating
   the payload: the directory `__MACOSX/`, files whose name starts with `._`, and the names
   `.DS_Store`, `Thumbs.db` and `desktop.ini`.
3. Read `Mod_Information.toml`, or `ModInformation.toml` as described in section 6.2. When neither
   exists, the package is a legacy package.
4. Validate the metadata as described in section 10. Reject the package on an error; import it and
   record the condition on a warning.
5. Copy the payload only. A consumer MUST NOT copy `Mod_Information.toml`, `ModInformation.toml`,
   `README.md`, `LICENSE` or `DOCS/` into the game's mod directory.
6. Retain the metadata and the documentation in the consumer's own library, keyed by `id` when it is
   accepted and otherwise by the pair of `name` and the archive file name, in whatever form the
   consumer chooses. Silently discarding them is not permitted; a consumer that cannot store them
   MUST report that.
7. Record the installed `version_code` and `version_name` so that a later package can be compared
   against them: a later package is newer when its `version_code` is greater, or when both values
   are equal and its `version_name` is greater under the comparison in section 6.3.

A consumer MUST NOT modify the payload during import. A consumer that can disable an installed mod
MUST keep the payload unchanged and represent the disabled state outside it.

## 10. Validation

A consumer classifies every condition in this table. A row for a specific condition takes
precedence over a general row.

| Condition | Result |
| --- | --- |
| Archive is not a readable ZIP | error |
| An entry is encrypted or uses a compression method other than store or deflate | error |
| An entry name violates section 4.2, an entry is a symbolic link, or two entries normalise to the same path | error |
| Top-level `Mod/` exists but `Mod/mod.txt` is absent or is not a regular file | error |
| No directory directly contains `mod.txt` | error |
| Nested `Mod/Mod/` directory | error |
| More than one directory directly contains `mod.txt` (the archive is a bundle) | error; the bundle format applies instead |
| Metadata file absent | warning; import as a legacy package with `spec_version` `"0.1.0"` |
| Metadata file is not valid TOML v1.0 or not UTF-8 without a byte order mark | error |
| `spec_version` absent | warning; treated as `"0.1.0"` |
| `spec_version` is not a string matching `X.Y.Z` as defined in section 6.3 | error |
| `spec_version` greater than the consumer's supported version | warning; import continues |
| A REQUIRED field other than `spec_version` is missing or has the wrong type | error |
| `name` is empty or longer than 64 characters | error |
| `version_name` does not match `X.Y.Z` as defined in section 6.3 | error |
| `version_code` is negative | error |
| `game_version` is not a table, `game_version.target` is missing, or `game_version.target` is not a game version string | error |
| `game_version.min`, `game_version.max` or `game_version.dev` is not a game version string | error |
| `game_version.min` is greater than `game_version.max` | error |
| `authors` is empty or contains an empty string | error |
| An OPTIONAL field has a type other than the one declared in section 6.3 | error |
| `id` is a string that does not match the pattern of section 6.3 | warning; the field is ignored, and identity falls back as described in section 6.3 |
| `description` is longer than 200 characters or spans more than one line | error |
| A `links` entry is not a table, or `links[].title` is not a string | error |
| `links[].url` is missing or is not a string | error |
| `links[].url` is not an absolute `https` URL | warning; the entry is ignored |
| `license` is present but `LICENSE` is absent | warning |
| `docs[].file` is not a string, is absolute, uses a separator other than `/`, or contains a `..` segment | error |
| `docs[].file` names an entry that is absent | warning; the entry is ignored |

An error rejects the package. A warning imports it and records the condition for display.

A consumer MAY impose an upper bound on the number of entries or the total uncompressed size and
refuse a package that exceeds it; such a refusal is not a classification in this table.

## 11. Versioning

`spec_version` records the version of this document that a package conforms to. It equals the
document version in `CHANGELOG.md`, so one number serves both roles.

- The document version follows semantic versioning. Adding an OPTIONAL field, or changing wording
  without changing behaviour, increments the minor or patch component. Adding a REQUIRED field,
  removing a field, or changing the meaning of a field increments the major component, or the minor
  component while the major component is zero.
- A consumer declares the highest document version it supports. Versions are compared by their
  integer components, major first, then minor, then patch. A package that declares a higher version
  is imported with a warning, as stated in section 10.
- A package without `spec_version` is treated as version `"0.1.0"`.

Packages written before this document remain importable through the legacy path of section 9 and the
`mod.txt` name fallback of section 5.

## 12. Out of scope

This document does not define:

- bundles of several mods in one archive (section 1.2), which belong to a separate format;
- the internal format of `mod.txt`, which belongs to the game;
- map data, including `CustomMapCodeNames.txt`;
- producer project directories and their working files;
- asset trimming or other redistribution optimisation;
- distribution channels, signatures and update feeds.

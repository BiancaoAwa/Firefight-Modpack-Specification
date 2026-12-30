# Firefight Modpack Format

Version 0.2.0

## 1. Introduction

### 1.1 Purpose

This document defines a package format for distributing one Firefight mod: an archive that carries a
single mod's game-ready payload, machine-readable metadata, and optional human documentation. It
also defines a bundle format for distributing several mods in one archive.

### 1.2 Scope

The format covers what a package or a bundle contains and how a consumer reads it. It does not
define the content formats of the game itself; a payload consists of files the game already
understands.

A package carries exactly one mod. A bundle carries one or more mods in a single archive; section 9
defines it, and each mod in a bundle is a package or a legacy payload. Bundles nested inside a
bundle are outside this document (section 13).

The format is versioned independently of any game release. A package declares the game release it
targets in its metadata, so one format serves every release.

### 1.3 Audience

Producers write packages and bundles: the mod editor, build scripts, and authors who assemble
archives by hand. Consumers read packages and bundles: the in-game mod manager and any tool that
inspects or installs mods.

### 1.4 Language

The English text of this document is normative. Translations follow it: `docs/spec.zh.md`
(Simplified Chinese), `docs/spec.zh-TW.md` (Traditional Chinese, Taiwan usage) and `docs/spec.ru.md`
(Russian). Where a translation and the English text differ, the English text prevails.

## 2. Conformance

### 2.1 Requirement keywords

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED,
NOT RECOMMENDED, MAY and OPTIONAL are to be interpreted as described in BCP 14 [RFC 2119] [RFC 8174]
when, and only when, they appear in all capitals, as shown here.

### 2.2 Conforming package and bundle

A package is conforming when it satisfies every MUST and MUST NOT in sections 4 to 8. A bundle is
conforming when it satisfies every MUST and MUST NOT in section 9 and every package member is a
conforming package.

### 2.3 Conforming consumer

A consumer is conforming when it satisfies every MUST and MUST NOT in section 10, and classifies
every condition listed in section 11 with the result stated there.

Producers and consumers are independent; a package or bundle can be conforming while no conforming
consumer exists.

### 2.4 Producer obligations and consumer verdicts

The requirement column of every table in sections 4 to 9 states what a producer MUST or SHOULD do.
It is not a validation rule for consumers. A consumer classifies a package or a bundle only by
section 11; where section 11 classifies a missing REQUIRED item as a warning, a consumer imports
the package or the member and does not reject it.

## 3. Terminology

| Term | Definition |
| --- | --- |
| Package | One archive that carries one mod. |
| Payload | The file tree a consumer installs. |
| Payload root | The directory inside the archive that contains the payload. |
| Package root | The directory that holds one package: its `Mod/`, metadata file and optional documentation. It is the archive root in a package and a member directory in a bundle. |
| Bundle | An archive that carries one or more mods. Section 9 defines it. A bundle is not a package. |
| Member directory | A directory at the root of a bundle that holds one mod, as a package member or a legacy member (section 9.2). |
| Consumer | Software that reads packages and bundles. |
| Producer | Software or person that writes packages and bundles. |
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

The payload root is the entry `Mod/` at the package root. A consumer installs the payload so that
its content becomes the content of the game's mod directory. In a legacy package the payload root
is the shallowest directory that directly contains `mod.txt` (section 10).

- `Mod/mod.txt` MUST exist and MUST be a regular file.
- `Mod/mod.txt` keeps the format the game reads. This document does not redefine it. A consumer MAY
  read its `<name>` tag for display. When the tag is absent the consumer MUST fall back to `name`
  from the metadata, and for a legacy package to the archive file name.
- `Mod/Data/`, `Mod/Images/` and `Mod/Sounds/` MAY be present in any combination.
- Paths inside the payload are relative to the payload root.
- The payload MUST NOT contain a nested `Mod/` directory.
- A package, and a package member of a bundle, contains at most one directory that directly contains `mod.txt`. More than one makes the archive a bundle (section 9).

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
| `spec_version` | string | REQUIRED | Version of this document the package conforms to, as `X.Y.Z`: the document version in `CHANGELOG.md`. This document is `"0.2.0"`. |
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

When `id` is absent, or is present and ignored under section 11, a consumer identifies the mod by
the pair of its `name` and the archive file name.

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
# Version of this document the package conforms to. REQUIRED. This document is "0.2.0".
spec_version = "0.2.0"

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

## 9. Bundles

### 9.1 Archive and layout

A bundle is a ZIP archive that carries one or more mods.

- Producers SHOULD name the file with the `.ffmods` extension.
- Consumers MUST accept both `.ffmods` and `.zip` regardless of the extension present.
- The archive rules of sections 4.1 and 4.2 apply to a bundle unchanged.

The archive root of a bundle holds:

| Path | Requirement | Role |
| --- | --- | --- |
| `<member>/` | REQUIRED, one or more | Member directory holding one mod; see section 9.2. |
| `README.md` | OPTIONAL | Readme for the bundle as a whole; see section 9.4. |
| `LICENSE` | OPTIONAL | Licence text for the bundle as a whole; see section 9.4. |

The archive root of a bundle MUST NOT contain `Mod/` or a metadata file `Mod_Information.toml` or
`ModInformation.toml`; an archive whose root holds either is a package and is read as one
(section 10). A producer MUST NOT place any other entry at the bundle root that could be taken for
a member directory. A consumer MUST ignore top-level entries that are neither member directories
nor the two optional files, MUST NOT treat their presence as an error, and MAY record a warning for
such an entry. The archiving-system metadata entries excluded in section 10, step 2 are ignored
silently and do not count as members.

Producers SHOULD name each member directory with a single ASCII path segment matching
`[A-Za-z0-9][A-Za-z0-9._-]{0,63}`. A consumer MUST treat the member directory name as an opaque
string, MUST NOT normalise it, and MUST NOT depend on it to locate a member; it locates members by
their content (section 9.2).

### 9.2 Member directories

Each member directory at the bundle root holds one mod. For a package member, the member directory
acts as the package root: `Mod/`, the metadata file, `README.md`, `LICENSE` and `DOCS/` are resolved
relative to it, and sections 4 to 8 apply with the member directory in place of the archive root.

A member directory is one of two kinds:

| Kind | How it is recognised | How it is read |
| --- | --- | --- |
| Package member | It directly contains `Mod/`, directly contains a metadata file `Mod_Information.toml` or `ModInformation.toml`, or both. | As a package under sections 4 to 8, with the member directory as the package root. |
| Legacy member | It directly contains neither `Mod/` nor a metadata file, and it directly contains `mod.txt`. | As a legacy package: its payload root is the member directory itself and its metadata is absent. |

A directory that is neither kind is not a member directory; a consumer MUST ignore it. A member
directory that directly contains `Mod/` and also directly contains `mod.txt` is a package member
with two payload trees, which section 11 rejects.

Members of both kinds MAY be mixed in one bundle. Within one bundle, the `id` of each package member
SHOULD be unique. A consumer identifies a member by its member directory name together with the
identity the member yields under section 6.3: the accepted `id` when present, otherwise the pair of
`name` and the archive file name. Two members that yield the same accepted `id` MUST NOT be merged
and MUST NOT overwrite each other; each is imported as its own library entry and the consumer
records a warning (section 11). A consumer chooses how it encodes the member directory name into a
library key, but two members of one bundle MUST receive different keys; the member directory name
MAY be left out of the key when the bundle has exactly one member.

A bundle carries no metadata file of its own. Each package member declares the document version it
conforms to in its `spec_version` field; a legacy member is treated as version `"0.1.0"`.

### 9.3 Example

```
<name>.ffmods
├── example-overhaul/
│   ├── Mod/
│   │   ├── Data/
│   │   └── mod.txt
│   ├── Mod_Information.toml
│   ├── README.md
│   ├── LICENSE
│   └── DOCS/
│       └── About.md
├── example-vehicles/
│   ├── Mod/
│   │   └── mod.txt
│   ├── Mod_Information.toml
│   └── README.md
├── legacy-mod/
│   ├── mod.txt
│   ├── Data/
│   └── Images/
├── README.md
└── LICENSE
```

### 9.4 Bundle import procedure

A consumer that implements bundles performs these steps in order:

1. Open the archive and apply step 1 of section 10. An archive-level error rejects the whole bundle.
2. Classify the archive under step 2 of section 10. When it is a bundle, every top-level directory
   that satisfies section 9.2 is a member directory.
3. Order the member directories by name in ascending code point order and handle each one:
   - for a package member, perform steps 3 to 7 of section 10 with the member directory as the
     package root and the archive file name as the name used for identity;
   - for a legacy member, import the payload under the legacy path of section 10 with the member
     directory as the payload root and as the source of the name fallback.

   An error in one member rejects that member only; the consumer reports the rejected member and
   continues with the others.
4. Record every warning against the member it concerns. For every rejected member and every member
   with a warning, report the member directory name, the condition and the location of the fault
   (for example `links[0].url`), using the condition names of section 11 where they apply.

Partial success is permitted. Atomicity applies to each member: a member is either imported
completely or leaves nothing behind in the library; members imported before a rejected member are
not rolled back. Only an archive-level error rejects the whole bundle, and then no member is
imported.

A consumer that does not implement bundles rejects an archive that step 2 of section 10 classifies
as a bundle, and reports that the bundle format is not supported. A consumer MUST NOT import a
bundle as a single mod.

Bundle-level `README.md` and `LICENSE` are written for a person who unpacks the archive; a consumer
MAY keep them with the bundle and MUST NOT copy them into the game's mod directory.

## 10. Import procedure

A conforming consumer performs these steps in order.

1. Open the archive. Reject it when it is not a readable ZIP, when an entry is encrypted or uses a
   compression method other than store or deflate, or when an entry name violates section 4.2.
2. Classify the archive and determine the payload root. Archiving-system metadata entries are set
   aside first and take no part in classification or member detection: the directory `__MACOSX/`,
   files whose name starts with `._`, and the names `.DS_Store`, `Thumbs.db` and `desktop.ini`.
   With those set aside, apply these rules in order:
   - If the archive root directly contains `Mod/`, or directly contains a metadata file
     (`Mod_Information.toml` or `ModInformation.toml`), the archive is a package. Its payload root
     is `Mod/` when present; otherwise the shallowest directory that directly contains `mod.txt`.
     Reject the package when no directory directly contains `mod.txt`, and when `Mod/` exists at
     the archive root but `Mod/mod.txt` is absent or is not a regular file. A package whose root
     holds `Mod/` and which also has a directory other than `Mod/` directly containing `mod.txt` is
     rejected.
   - Otherwise, if the archive root directly contains `mod.txt`, the archive is a legacy package
     whose payload root is the archive root.
   - Otherwise, if the archive root directly contains one or more member directories (a directory
     that directly contains `Mod/`, directly contains a metadata file, or directly contains
     `mod.txt`), the archive is a bundle and is handled by section 9.4. A bundle with a single
     member is still a bundle.
   - Otherwise, if exactly one directory at any depth directly contains `mod.txt`, the archive is a
     legacy package whose payload root is that directory.
   - Otherwise, reject the archive.
3. Read `Mod_Information.toml`, or `ModInformation.toml` as described in section 6.2. When neither
   exists, the package is a legacy package.
4. Validate the metadata as described in section 11. Reject the package on an error; import it and
   record the condition on a warning.
5. Copy the payload only. A consumer MUST NOT copy `Mod_Information.toml`, `ModInformation.toml`,
   `README.md`, `LICENSE` or `DOCS/` into the game's mod directory.
6. Retain the metadata and the documentation in the consumer's own library. For a package the key
   is the accepted `id`, or otherwise the pair of `name` and the archive file name; for a bundle
   member the key MUST also distinguish that member from the other members of the same bundle as
   section 9.2 requires. How the key is encoded and stored is the consumer's choice. Silently
   discarding metadata or documentation is not permitted; a consumer that cannot store them MUST
   report that.
7. Record the installed `version_code` and `version_name` so that a later package can be compared
   against them: a later package is newer when its `version_code` is greater, or when both values
   are equal and its `version_name` is greater under the comparison in section 6.3. For a bundle
   member this comparison applies only to later packages with the same member directory name.

A consumer MUST NOT modify the payload during import. A consumer MUST NOT place its own files
(sidecars, indexes or other library metadata) into the payload directory; they belong outside it.
A consumer that can disable an installed mod MUST keep the payload unchanged and represent the
disabled state outside it.

## 11. Validation

A consumer classifies every condition in this table. A row for a specific condition takes
precedence over a general row.

| Condition | Result |
| --- | --- |
| Archive is not a readable ZIP | error |
| An entry is encrypted or uses a compression method other than store or deflate | error |
| An entry name violates section 4.2, an entry is a symbolic link, or two entries normalise to the same path | error |
| The archive classifies neither as a package nor as a bundle under section 10, step 2 | error |
| A package root holds `Mod/` and a directory other than `Mod/` directly contains `mod.txt` | error |
| `Mod/` exists at a package root but `Mod/mod.txt` is absent or is not a regular file | error |
| No directory directly contains `mod.txt` | error |
| A `Mod/` directory nested inside a payload (`Mod/Mod/`) | error |
| Archive is a bundle and the consumer does not implement section 9 | error; report that the bundle format is not supported |
| An archiving-system metadata entry listed in section 10, step 2 | ignored silently before classification; not counted as a member and not reported |
| A top-level entry in a bundle that is neither a member directory nor `README.md` or `LICENSE` | ignored; a consumer MAY record a warning |
| Two bundle members yield the same accepted `id` | warning (`dup_id`); import each member as a separate library entry, never merge or overwrite them |
| A condition in this table applies to a member directory of a bundle | error rejects that member only; a warning is recorded against that member; the other members are imported |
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

An error rejects the package, or the bundle member it concerns. A warning imports it and records
the condition for display. A bundle import report names every rejected and warned member by its
member directory name together with the condition and the location of the fault. The following
condition names are reserved for such reports: `dup_id` for a warning about a duplicate accepted
`id`, `toomany` for an exceeded entry or member count limit and `toobig` for an exceeded size
limit.

A consumer MAY impose an upper bound on the number of entries, on the number of bundle members or
on sizes and refuse a package or bundle that exceeds it; such a refusal is not a classification in
this table and is reported under `toomany` or `toobig`. A consumer that applies limits SHOULD NOT
choose values below these reference defaults: 32 members in a bundle, 4096 entries in the archive,
256 MiB uncompressed for one entry, 512 MiB uncompressed in total or 100 times the archive file
size, whichever is reached first, and 512 KiB for the metadata file. A consumer SHOULD check the
uncompressed size declared in the central directory against its limits before decompressing an
entry.

## 12. Versioning

`spec_version` records the version of this document that a package conforms to. It equals the
document version in `CHANGELOG.md`, so one number serves both roles.

- The document version follows semantic versioning. Adding an OPTIONAL field, or changing wording
  without changing behaviour, increments the minor or patch component. Adding a REQUIRED field,
  removing a field, or changing the meaning of a field increments the major component, or the minor
  component while the major component is zero.
- A consumer declares the highest document version it supports. Versions are compared by their
  integer components, major first, then minor, then patch. A package that declares a higher version
  is imported with a warning, as stated in section 11.
- A package without `spec_version` is treated as version `"0.1.0"`.

Version 0.2.0 adds bundles in section 9 and leaves sections 4 to 8 unchanged; a package written to
0.1.0 remains conforming. A bundle requires a consumer that implements section 9; a consumer that
does not rejects it as stated in section 11.

Packages written before this document remain importable through the legacy path of section 10 and
the `mod.txt` name fallback of section 5.

## 13. Out of scope

This document does not define:

- nested bundles, where a member of a bundle is itself a bundle, and dependency resolution between
  mods;
- the internal format of `mod.txt`, which belongs to the game;
- map data, including `CustomMapCodeNames.txt`;
- producer project directories and their working files;
- asset trimming or other redistribution optimisation;
- distribution channels, signatures and update feeds.

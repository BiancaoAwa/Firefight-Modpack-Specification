# Repository structure, publishing and pending work

## Files

```mermaid
flowchart TD
    subgraph files["Repository files"]
        README["README.md — overview, document index, versioning rules"]
        SPEC["docs/spec.md — normative specification, English"]
        SPECZH["docs/spec.zh.md — Simplified Chinese translation"]
        SPTW["docs/spec.zh-TW.md — Traditional Chinese translation, Taiwan usage"]
        SPRU["docs/spec.ru.md — Russian translation"]
        FLOW["docs/flow.md — this diagram"]
        CHANGELOG["CHANGELOG.md — document versions and entries"]
        LICENSE["LICENSE — CC BY-SA 4.0 text"]
        ATTR[".gitattributes — LF endings for every text file"]
    end

    subgraph artifacts["Build artifacts"]
        NOBUILD["No build step and no generated artifacts"]
        PUBLISH["Publishing: merge a pull request into main, then tag vX.Y.Z on the merge commit"]
        NOBUILD --- PUBLISH
    end

    subgraph pending["Pending"]
        P1["Manager: installZip discards archive-root metadata, so section 9 step 6 of the specification is not implemented"]
        P2["Editor: the pack step writes no metadata file into the archive; it must render Mod_Information.toml at the archive root per section 6, and the archive extension is .zip where section 4.1 prefers .ffmod"]
        P3["Manager: no Markdown renderer, so pages under DOCS cannot be displayed inside the manager"]
        P4["Manager: multi-mod import handles every directory holding mod.txt as a mod; under section 10 such an archive is a bundle and belongs to the separate bundle format"]
        P5["No package validator exists, so the table in section 10 is not enforced by tooling"]
        P6["No sample package is kept in this repository"]
    end

    SPEC --> CHANGELOG
    SPEC --> FLOW
    CHANGELOG --> PUBLISH
    SPEC --> P1
    SPEC --> P2
    SPEC --> P3
    SPEC --> P4
    SPEC --> P5
    CHANGELOG --> P6
```

## Build artifacts

No build step exists. Every file is written and committed as is; nothing is generated, so nothing
has to be kept out of version control beyond editor backups.

Publishing a document version: merge a pull request into `main`, then create a tag `vX.Y.Z` on the
merge commit with the matching `CHANGELOG.md` entry.

## Pending work

| Item | Scope | Reference |
| --- | --- | --- |
| Retain archive-root metadata on import | Mod manager | `docs/spec.md` section 9, step 6 |
| Render `Mod_Information.toml` at the archive root when packing | Mod editor | `docs/spec.md` section 6 |
| Render pages under `DOCS` | Mod manager | `docs/spec.md` section 7 |
| Leave archives with several payload trees to the bundle format | Mod manager | `docs/spec.md` section 10 |
| Validate packages against the table | Tooling | `docs/spec.md` section 10 |
| Ship a sample package | Both consumers | `docs/spec.md` section 4.4 |

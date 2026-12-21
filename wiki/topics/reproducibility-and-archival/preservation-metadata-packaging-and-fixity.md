[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Preservation metadata, packaging and fixity

# Preservation metadata, packaging and fixity

Keeping digital records for decades needs three practical things: [metadata](../../glossary/m.md#metadata) that says what was done to each file, a way to package files so they travel and stay complete, and regular checks that the bits have not changed.
This page covers the PREMIS dictionary, the BagIt and OCFL layouts, the limits of bit preservation, and a five-area scheme of preservation levels.

## In brief

- [Preservation metadata](../../glossary/p.md#preservation-metadata) in PREMIS describes objects, events, agents and rights; software environments are objects that can themselves be preserved.
- A [BagIt](../../glossary/b.md#bagit) bag is a directory with a payload and manifests that list a [checksum](../../glossary/c.md#checksum) for every file; a bag is valid when every checksum verifies.
- [OCFL](../../glossary/o.md#ocfl) stores versioned objects so they can be understood from the files alone, with content addressed by SHA-512 or SHA-256.
- [Fixity](../../glossary/f.md#fixity) checks find corruption; more copies, more independent copies and more frequent audits are safer, but harder as data grow.
- Keeping a petabyte for a century with 50 % probability would need a bit half-life of about 8 × 10^17 years, far beyond verification.
- A tiered matrix sets four levels across storage, integrity, control, metadata and content.
- National schemes add periodic media inspection and migration.

## Preservation metadata

- The PREMIS Data Dictionary 3.0 (2015) turns the OAIS preservation description information into concrete fields [PREMIS 3.0](../../sources/p/premis-data-dictionary-v3_premis_2015.md).
- Its data model has four entities:
  - objects, in the categories intellectual entity, representation, file and bitstream, with fixity, format, size, creating application, [significant properties](../../glossary/s.md#significant-properties), storage and relationships;
  - events, such as ingest, fixity check, migration and [validation](../../glossary/v.md#validation), with date and time, outcome and detail;
  - agents: people, organisations and software, with a version for software agents;
  - rights: statements and granted permissions.
- Version 3 treats environments, the hardware and software needed to use an object, as objects, so they can be described and preserved too.
- It is neutral about implementation and does not cover descriptive or format-specific technical metadata in detail.
- For engineering product data, a NIST paper finds such library standards (Dublin Core, METS, PREMIS) need product-specific descriptive information, and proposes drawing it from [technical data package](../../glossary/t.md#technical-data-package) worksheets [Lubell 2010](../../sources/p/product-data-preservation-metadata_lubell_2010.md).

## Packaging with BagIt

- RFC 8493 defines the BagIt layout for storing and transferring any content without knowing its meaning [RFC 8493 (BagIt)](../../sources/b/bagit-packaging-format_kunze_2018.md):
  - a declaration file, a payload directory, and payload manifests with a checksum per file for one or more algorithms;
  - optional tag manifests, bag metadata (for example the octet and file count) and a fetch file listing payload to be retrieved from URLs.
- A bag is complete when all required parts are present, and valid when it is complete and every checksum verifies.
- Security notes cover special characters in paths and control of fetch URLs; interoperability issues include file-name normalisation across operating systems.
- RO-Crate packages can be stored in a bag; see [Workflow provenance and research objects](workflow-provenance-and-research-objects.md).

## Versioned storage with OCFL

- The Oxford Common File Layout 1.1 stores versioned digital objects on any file system or object store, readable without the original repository software [OCFL 1.1](../../sources/o/ocfl-specification-v11_ocfl_2024.md).
- Five requirements drive it: completeness, parsability, versioning, robustness and storage diversity.
- Each object has version directories v1, v2 and so on, immutable once written, and a JSON inventory.
  - The inventory's manifest maps content digests to stored files; each version's state maps digests to logical paths.
  - [Content addressing](../../glossary/c.md#content-addressing) with SHA-512 (preferred) or SHA-256 detects corruption, verifies migrations and stores unchanged files once.
  - A [sidecar file](../../glossary/s.md#sidecar-file) holds the digest of the inventory itself.
- It does not define what an object is or which metadata it needs; file-system limits such as case sensitivity and path length affect portability.
- A BagIt bag can be stored inside an OCFL object.

## Fixity and bit preservation

- A 2010 paper argues that keeping bits unchanged at today's scale and duration is not a solved problem [Rosenthal 2010](../../sources/b/bit-preservation-solved-problem_rosenthal_2010.md).
  - More copies, more independent copies (technology, location, administration) and more frequent audits are safer, but each gets harder as data grow.
  - Reliability models such as mean time to data loss assume uncorrelated failures and bug-free software, and do not say how much is lost per event.
  - It proposes a "bit half-life" as a first, admittedly inadequate, metric.
  - A petabyte kept for a century with 50 % probability needs a bit half-life of about 8 × 10^17 years, as stated.
  - It recommends accepting that some loss will occur and spending limited funds where they reduce loss most.
- Field studies it reviews show disk, sector, silent-corruption and correlated failures.
- A Japanese standard for scanned documents on optical discs specifies initial and periodic inspection of the media, handling and storage, and media migration [JIS Z 6017:2013](../../sources/j/jis-z-6017-long-term-preservation_jsa_2013.md).
  - It is paywalled; the record holds its contents and scope from the free preview.
  - A library news item, not a primary source, reports that the 2013 revision moved periodic inspection from 3 to about 5 years.
- Checksums inside file formats, such as per-chunk CRCs, are on [Assessing file formats for archiving](archival-format-assessment.md) and [Archiving CT data](../ct-data-formats/ct-data-archival.md).

## Levels of a preservation programme

- The NDSA Levels of Digital Preservation 2.0 (2019) is a matrix of five functional areas by four levels [NDSA Levels 2.0](../../sources/l/levels-digital-preservation-matrix_ndsa_2019.md).
  - Areas: storage, integrity, control, metadata and content. Levels: know, protect, monitor and sustain your content.
  - Storage runs from two complete copies in separate places to at least three copies facing different disaster threats.
  - Integrity information is made and checked on receipt, on copying, at fixed intervals and on events, with verification and repair documented.
  - Control defines and logs the people and software allowed to read, write, move or delete.
  - Content covers documenting and verifying file formats, watching obsolescence, and migration, normalisation or [emulation](../../glossary/e.md#emulation).
- It covers technical aspects only, not policy or funding, and is not a certification.

## Packages in national practice

- A Korean paper proposes replacing an XML-encapsulated national package with a BagIt package zipped to the ISO/IEC 21320-1 profile, with signatures and metadata as separate files [Oh et al. 2016](../../sources/p/preservation-formats-open-formats_oh_2016.md); see [Keeping the evidential value of archived records](evidential-value-over-time.md).
- An Italian index format describes the archival package with volumes, file groups and processes; see [The OAIS reference model](oais-reference-model.md).

## Open-source tools

- BagIt and OCFL tools were named as leads but not surveyed.

## Gaps and open questions

- The PREMIS [ontology](../../glossary/o.md#ontology) page was blocked; a mapping between PREMIS and PROV is listed as a gap.
- No source applies these layouts to CT volumes or [inspection records](../../glossary/i.md#inspection-record).

## See also

- [The OAIS reference model](oais-reference-model.md) — the model PREMIS implements.
- [Provenance models](provenance-models.md) — events and agents in the PROV model.
- [Archiving CT data](../ct-data-formats/ct-data-archival.md) — archiving CT data and integrity inside CT formats.
- [Trustworthy repositories and their certification](trustworthy-repositories.md) — audits that check fixity monitoring.

## Sources

- [Jefferies et al. 2024](../../sources/o/ocfl-specification-v11_ocfl_2024.md) — Oxford Common File Layout Specification, version 1.1 (7 October 2022, updated 7 November 2024)
- [JIS Z 6017:2013](../../sources/j/jis-z-6017-long-term-preservation_jsa_2013.md) — JIS Z 6017:2013 — 電子化文書の長期保存方法 / Document management – Long-term preservation for electronic imaging documents
- [Kunze et al. 2018](../../sources/b/bagit-packaging-format_kunze_2018.md) — The BagIt File Packaging Format (V1.0)
- [Lubell 2010](../../sources/p/product-data-preservation-metadata_lubell_2010.md) — Metadata for Long Term Preservation of Product Data
- [NDSA Levels of Preservation Revisions… 2019](../../sources/l/levels-digital-preservation-matrix_ndsa_2019.md) — Levels of Digital Preservation Matrix V2.0 (October 2019), with Implementation Guide and Working Definitions
- [Oh et al. 2016](../../sources/p/preservation-formats-open-formats_oh_2016.md) — 공개포맷에 기반한 전자기록 보존 포맷 재설계 방향 연구
- [PREMIS Editorial Committee 2015](../../sources/p/premis-data-dictionary-v3_premis_2015.md) — PREMIS Data Dictionary for Preservation Metadata, version 3.0 (June 2015, revised November 2015)
- [Rosenthal 2010](../../sources/b/bit-preservation-solved-problem_rosenthal_2010.md) — Bit Preservation: A Solved Problem? International Journal of Digital Curation 5(1):134–148

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Preservation metadata, packaging, storage layout and fixity", language-sweep "Strategy and media", gaps, terminology); L2 "Preservation metadata, packaging, fixity and formats" and the snowball additions "Packaging, storage layout, bit preservation"
- [areas/T11/digest.md](../../../areas/T11/digest.md) — leads (BagIt and OCFL tools deferred)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.4; § 5.1 blocks T10/T11

<!-- referenced-by:start -->
## Referenced by

- [Archiving and identifying source code](software-source-archival.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: F](../../glossary/f.md)
- [Glossary: O](../../glossary/o.md)
- [Glossary: P](../../glossary/p.md)
- [Migration, emulation and virtualisation](migration-and-emulation.md)
- [Provenance models](provenance-models.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Reproducibility and archival](README.md)
- [The OAIS reference model](oais-reference-model.md)
- [Workflow provenance and research objects](workflow-provenance-and-research-objects.md)
<!-- referenced-by:end -->

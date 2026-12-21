[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › Assessing file formats for archiving

# Assessing file formats for archiving

A file kept for decades is only useful if software can still read it and if its meaning is documented, so archives judge formats against stated sustainability criteria before accepting them.
This page sets out the criteria used by a national library and by French and Korean preservation bodies, and the archival assessments recorded for formats that carry inspection data: CAD, point clouds, images, compressed files and reports.

## In brief

- The Library of Congress judges formats by [format sustainability factors](../../glossary/f.md#format-sustainability-factors): disclosure, adoption, transparency, self-documentation, external dependencies and technical protection.
- A French national centre accepts a format only if its full specification is published, free and without time limit; it runs a five-list watch from "under review" to "obsolete".
- A Korean national standard scores formats on openness, interoperability, adoption and functionality, then on type-specific [significant properties](../../glossary/s.md#significant-properties).
- Library of Congress assessments exist for STEP Part 21 files, LAS 1.4, E57, PLY, JPEG XL, GZIP and PNG; each states no licensing restriction.
- [PDF/A](../../glossary/p.md#pdfa) keeps the visual appearance of page-based documents; one part allows embedded files of any type.
- No assessment of a volumetric CT format was found beyond those on [Archiving CT data](../ct-data-formats/ct-data-archival.md).

## Sustainability factors

- The Library of Congress lists factors that affect whether a format can keep content as an authentic resource, whatever the content type [Library of Congress: sustainability factors](../../sources/f/format-sustainability-factors_loc_2026.md). The record holds six of them:
  - disclosure: complete specifications and [validation](../../glossary/v.md#validation) tools exist and are accessible;
  - adoption: creators, distributors and users use the format as master, delivery or exchange format;
  - transparency: the content is open to analysis with basic tools; encryption is incompatible and compression inhibiting, except for transmission;
  - self-documentation: the [metadata](../../glossary/m.md#metadata) needed to render and understand the content is embedded in the file;
  - external dependencies: on particular hardware, operating system or software;
  - technical protection mechanisms: formats bound to a device or restricting copying or migration are unsuitable.
- Separate "quality and functionality" factors depend on the content category.

## National format policies

- The French national centre for [long-term preservation](../../glossary/l.md#long-term-preservation) of higher-education and research data admits a format only if it can be fully used for an unlimited period [CINES format selection](../../sources/c/cines-format-selection_cines.md).
  - Criteria: published (a proprietary format is allowed if published), widely used, and standardised where possible.
  - Few formats are accepted, to keep logical migration and monitoring manageable; formats are validated at ingest.
  - A format watch runs five lists: under review, potentially acceptable, accepted, threatened by obsolescence, and obsolete (holdings to be migrated).
- The Korean national standard NAK 37:2025 lets each public body choose its preservation formats [NAK 37:2025](../../sources/p/preservation-format-selection-criteria_nak_2025.md).
  - Common criteria: openness, interoperability, adoption and functionality, in 11 sub-criteria scored as yes-or-no questions.
  - Openness asks, among other things, whether the format is analysable with basic tools and whether a standard or open-source code exists.
  - Type-specific criteria list significant properties for documents, audiovisual records and datasets; for databases they include encoding, queries, metadata, [schema](../../glossary/s.md#schema), routines and links.
  - Formats above a threshold become recommended formats, split into preservation formats (internationally standardised) and acceptable formats (not standardised).
  - Thresholds are left to each body; US National Archives transfer tables are cited as a model.
- A German survey found that almost every research discipline has its own metadata and many data formats, often vendor-specific [Neuroth et al. 2012](../../sources/l/lza-forschungsdaten-bestandsaufnahme_neuroth_2012.md).

## Assessed formats for inspection data

- STEP Part 21 file (editions 1994/96, 2002, 2016) [Library of Congress: STEP-file](../../sources/l/loc-step-file-format-description_loc.md):
  - disclosed as an ISO standard; the usual carrier of [STEP](../../glossary/s.md#step) [application protocols](../../glossary/a.md#application-protocol), the clear-text encoding used more than the XML one;
  - full interpretation depends on software that relates the file to its [EXPRESS](../../glossary/e.md#express) schema;
  - the 2016 edition allows [digital signatures](../../glossary/d.md#digital-signature) after the end of the data; STEP is listed as acceptable for 2D and 3D CAD.
- LAS 1.4, a binary [point cloud](../../glossary/p.md#point-cloud) format maintained by the American Society for Photogrammetry and Remote Sensing [Library of Congress: LAS 1.4](../../sources/l/loc-las-1-4-format-description_loc.md):
  - public and intended for use without licence; endorsed as an OGC community standard (2018);
  - coordinates are scaled integers with a per-file scale and offset; richer metadata and [provenance](../../glossary/p.md#provenance) go in variable-length records.
- E57, defined by ASTM E2807 (recorded by designation only) [Library of Congress: E57](../../sources/l/loc-e57-format-description_loc.md):
  - per the Library of Congress, one file combines binary point data and 2D images with an extensible XML section for metadata, rigid-body transforms and a coordinate reference;
  - per the same page, an open-source reference library implements it; the specification text is for purchase and was not read.
- PLY, ASCII and binary variants [Library of Congress: PLY](../../sources/l/loc-ply-format-description_loc.md):
  - openly documented but without formal governance; the most complete specification found is a 1994 university document;
  - a header describes elements and properties, so it can hold point clouds without faces; comments can carry informal provenance;
  - listed as acceptable for scanned 3D objects.
- JPEG XL (ISO/IEC 18181 series) [Library of Congress: JPEG XL](../../sources/l/loc-jpeg-xl-format-description_loc.md):
  - lossless and lossy modes, high [bit depth](../../glossary/b.md#bit-depth), image data separated from metadata;
  - limited adoption at the time; the reference implementation is under Apache-2.0, and no restriction is stated for the coding system.
- GZIP (RFC 1952, a [DEFLATE](../../glossary/d.md#deflate) stream in a wrapper) [Library of Congress: GZIP](../../sources/l/loc-gzip-format-description_loc.md):
  - each member has a header with a modification time and an 8-byte footer with a CRC-32 of the uncompressed data and its length;
  - low transparency, widely adopted; the reference program is under GPL-3.0-or-later; preferred for web archives.
- PNG, a [lossless](../../glossary/l.md#lossless-compression) raster format maintained by a W3C working group [Library of Congress: PNG](../../sources/l/loc-png-format-description_loc.md):
  - chunks each carry a CRC; samples up to 16 bits, which the record notes is relevant to storing CT slices or projections as 2D images;
  - text chunks such as Software, Creation Time and Source can carry provenance, but metadata practice is inconsistent;
  - preferred for photographs and 2D and 3D CAD raster images; 2D only.
- Codec specifications and their open status are on [Compression codecs inside CT formats](../ct-data-formats/compression-codecs.md); HDF5, FITS, netCDF-4 and [BigTIFF](../../glossary/b.md#bigtiff) assessments are on [Archiving CT data](../ct-data-formats/ct-data-archival.md).

## Reports and documents

- ISO 19005 (PDF/A) preserves the static visual appearance of page-based documents [ISO 19005 (PDF/A)](../../sources/i/iso-19005-pdfa_iso_2020.md).
  - Part 3 allows embedded files of any type; Part 4:2020 builds on PDF 2.0 and also allows other content as embedded files or attachments.
  - Search-result summaries, not verified, say Part 4 adds a level for engineering documents with interactive 3D content.
  - Conversion, rendering, storage media and hardware are out of scope; the standard is paywalled.
- An approach that embeds a [machine-readable](../../glossary/m.md#machine-readable) certificate in a PDF/A-3 file is on [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md).
- A Korean paper reports problems with converting documents to a PDF/A-1-based preservation format, and proposes keeping open office formats with records metadata instead [Oh et al. 2016](../../sources/p/preservation-formats-open-formats_oh_2016.md).

## Gaps and open questions

- No Library of Congress description of DICOM, NIfTI, NRRD or Zarr was found.
- No metrology guidance on error bounds for [lossy compression](../../glossary/l.md#lossy-compression) of archived measurement data was found in any language.
- PDF/A and the E57 standard were not read; LoC assessments are the only archival view of point-cloud and mesh formats.

## See also

- [Archiving CT data](../ct-data-formats/ct-data-archival.md) — archival assessments of CT containers and practice.
- [Compression codecs inside CT formats](../ct-data-formats/compression-codecs.md) — codecs inside CT formats.
- [Validating translations and archiving CAD](../cad-and-pmi-inputs/cad-translation-validation-and-archiving.md) — archiving CAD and PMI.
- [Migration, emulation and virtualisation](migration-and-emulation.md) — what to do when a format becomes obsolete.

## Sources

- [CINES – Centre Informatique National de… 2022](../../sources/c/cines-format-selection_cines.md) — File format selection (Expertises – file format – sélection)
- [ISO 19005](../../sources/i/iso-19005-pdfa_iso_2020.md) — ISO 19005 — series, Document management — Electronic document file format for long-term preservation (PDF/A): Part 1
- [Library of Congress 2020](../../sources/l/loc-las-1-4-format-description_loc.md) — LAS (LASer) File Format, Version 1.4 (format description fdd000418, last significant update 2020-01-30, draft status full)
- [Library of Congress 2023a](../../sources/l/loc-e57-format-description_loc.md) — ASTM E57 3D file format (E57) (format description fdd000563, last significant update 2023-02-06, draft status preliminary)
- [Library of Congress 2023c](../../sources/l/loc-jpeg-xl-format-description_loc.md) — JPEG XL Image Coding System (format description fdd000536, last significant update 2023-01-10, draft status preliminary)
- [Library of Congress 2024b](../../sources/l/loc-gzip-format-description_loc.md) — GZIP (format description fdd000599, last significant update 2024-01-30, draft status preliminary)
- [Library of Congress 2025a](../../sources/f/format-sustainability-factors_loc_2026.md) — Sustainability of Digital Formats: Planning for Library of Congress Collections — Sustainability Factors (web page, last updated 2025-02-14)
- [Library of Congress 2025b](../../sources/l/loc-ply-format-description_loc.md) — Polygon File Format (PLY) Family (format description fdd000501, last significant update 2025-02-20, draft status preliminary)
- [Library of Congress 2025c](../../sources/l/loc-png-format-description_loc.md) — PNG (Portable Network Graphics) (format description fdd000153, last significant update 2025-07-14, draft status full)
- [Library of Congress 2026b](../../sources/l/loc-step-file-format-description_loc.md) — STEP-file, ISO 10303-21 (format description fdd000448, last significant update 2026-07-30, draft status preliminary)
- [NAK 2025](../../sources/p/preservation-format-selection-criteria_nak_2025.md) — NAK 37:2025(v2.0) 전자기록물 보존포맷 선정기준 / Selection criteria for preservation format of digital records, version 2.0 (first issued 2022-10-17 as v1.0, NAK notice 2022-5; …
- [Neuroth et al. 2012](../../sources/l/lza-forschungsdaten-bestandsaufnahme_neuroth_2012.md) — Langzeitarchivierung von Forschungsdaten: Eine Bestandsaufnahme
- [Oh et al. 2016](../../sources/p/preservation-formats-open-formats_oh_2016.md) — 공개포맷에 기반한 전자기록 보존 포맷 재설계 방향 연구

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (archival formats, format policy, gaps); L2 "Preservation metadata, packaging, fixity and formats"; snowball and language-sweep additions on format assessments and format policy
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.4; § 4 block T07, block T12 (D4) and stage table (row K); § 5.1 blocks T07 and T09
- [AREAS.md](../../../AREAS.md) — scope additions from B3 and B4 for P0-11 and P0-04

<!-- referenced-by:start -->
## Referenced by

- [Glossary: F](../../glossary/f.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: S](../../glossary/s.md)
- [JT, IGES and 3D PDF](../cad-and-pmi-inputs/lightweight-and-legacy-cad-formats.md)
- [Migration, emulation and virtualisation](migration-and-emulation.md)
- [Preservation metadata, packaging and fixity](preservation-metadata-packaging-and-fixity.md)
- [Reproducibility and archival](README.md)
- [Surface representation (stage K)](../../stages/K-surface-representation.md)
<!-- referenced-by:end -->

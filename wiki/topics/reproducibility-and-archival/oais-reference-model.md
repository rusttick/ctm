[Home](../../README.md) › [Topics](../README.md) › [Reproducibility and archival](README.md) › The OAIS reference model

# The OAIS reference model

The Open Archival Information System model ([OAIS](../../glossary/o.md#oais)) describes what an archive must do so that information stays understandable for a defined group of users over the long term.
Most archive standards in the record, from aerospace CAD archiving to national records rules, are written in its terms, so its vocabulary is the common language of this subject.

## In brief

- An OAIS preserves information for a [designated community](../../glossary/d.md#designated-community) over a time long enough for technology, formats and the community's knowledge to change.
- [Long-term preservation](../../glossary/l.md#long-term-preservation) means keeping information independently understandable, with evidence that supports its [authenticity](../../glossary/a.md#authenticity).
- Information travels in packages: submission (SIP), archival (AIP) and dissemination (DIP) [packages](../../glossary/a.md#archival-information-package).
- Each package joins the data with [representation information](../../glossary/r.md#representation-information) and preservation description information: [provenance](../../glossary/p.md#provenance), context, reference, fixity and access rights.
- Issue 3 (2024) adds [preservation objectives](../../glossary/p.md#preservation-objective), such as being able to re-process a dataset and get the products obtained at ingest.
- The free CCSDS text is the same model as ISO 14721:2025.
- Practice papers map real systems onto the AIP and find that technical [metadata](../../glossary/m.md#metadata), authenticity evidence and scope of control are the hard parts.

## What an OAIS is

- The model is published free as CCSDS 650.0-M-3 (Issue 3, December 2024), the same model as ISO 14721:2025 [OAIS (CCSDS 650.0-M-3)](../../sources/o/oais-reference-model_ccsds_2024.md) [ISO 14721:2025](../../sources/i/iso-14721-oais_iso_2025.md).
  - Issue 1 (2002) became ISO 14721:2003; Issue 2 (2012) became ISO 14721:2012, now withdrawn.
- An OAIS is an archive of people, systems and policies that preserves information for a designated community over the long term.
  - "Long term" is long enough for changing technology, media, formats and the community's knowledge base to matter, possibly indefinitely.
  - Long-term preservation means keeping information independently understandable by the designated community, with evidence supporting its authenticity.
- The model defines mandatory responsibilities, a functional model and an information model.
  - Functions: ingest, archival storage, data management, administration, preservation planning, access, and common services.
  - Actors: producer, consumer and management.
- It is a reference model, not an implementation; conformance is to its information model and mandatory responsibilities.
- Physical objects such as samples are accommodated but not modelled in detail.

## Information packages

- Content information is a data object plus the representation information needed to interpret it: its structure and meaning, possibly through a network of further representation information and rendering software.
- Preservation description information has five parts:
  - provenance: the history of the content;
  - context: how it relates to other information;
  - reference: identifiers;
  - [fixity](../../glossary/f.md#fixity): integrity checks;
  - access rights.
- Packaging information binds the parts; a package description lets users find it.
- Three package types travel through the archive: submission (SIP) from producer to archive, archival (AIP) inside it, and dissemination (DIP) to consumers.

## Issue 3 additions

- Preservation objectives: specific, actionable and measurable aims, such as the ability to re-process a dataset and obtain the expected products, checked against reference results created at ingest.
- A preservation watch function, preservation techniques besides migration, and new types of archive interaction.
- The migration types (refreshment, replication, repackaging, transformation) and preservation of access services by porting, wrapping and [emulation](../../glossary/e.md#emulation) are on [Migration, emulation and virtualisation](migration-and-emulation.md).
- The research asks how preservation objectives relate to re-running an inspection with an archived environment and archived source [Courtès et al. 2024](../../sources/s/source-code-archiving-reproducible-deployment_courtes_2024.md).

## From producer to archive

- A German standard guides the transfer of information objects from a producer into a long-term archive [DIN 31645:2011](../../sources/d/din-31645-transfer-long-term-archives_din_2011.md).
  - Its contents list covers: selecting what to archive, analysing the export, metadata, identification and documenting [significant properties](../../glossary/s.md#significant-properties).
  - It also covers defining transfer packages, [validation](../../glossary/v.md#validation) and its degrees of fulfilment, the transfer agreement and protocol, legal conditions, and cost and staff estimates.
  - It is paywalled; the record holds the contents list.
- The record names the OAIS producer–archive interface standards but does not hold them.

## Packages in practice

- A Japanese study mapped the metadata of an image-digitisation progress-management system onto the elements of an OAIS AIP [Kim et al. 2025](../../sources/o/oais-information-package-historiographical_kim_2025.md).
  - Per its abstract, three issues arose: describing and packaging technical metadata, making the evidence for authenticity explicit, and deciding the range of information the organisation can control.
  - Only the abstract was read.
- An Italian working group defined seven AIP models on the UNI 11386 index format, from one documentary unit per AIP to several, with metadata at volume, file-group or file level [AgID 2022](../../sources/i/interoperabilita-aip-sincro_agid_2022.md).
  - Italian rules make the index mandatory for the AIP and ask that packages exchanged between preservation systems contain AIPs; how evidence is carried is on [Keeping the evidential value of archived records](evidential-value-over-time.md).
- For engineering product data, a NIST paper frames user access for a designated community as "3Rs" [Lubell 2010](../../sources/p/product-data-preservation-metadata_lubell_2010.md):
  - reference: read and render the data faithfully;
  - reuse: open and modify it in a suitable environment;
  - rationale: also explain the design intent.
  - Each level asks for different granularity and packaging.
- A German survey of eleven research disciplines framed its comparison by the OAIS model [Neuroth et al. 2012](../../sources/l/lza-forschungsdaten-bestandsaufnahme_neuroth_2012.md).
  - It argues that the larger risk is not format obsolescence itself but losing the technical environment and the background information needed to interpret data.
  - No engineering or metrology discipline was among the eleven.

## Standards built on OAIS

- The aerospace archiving series [LOTAR](../../glossary/l.md#lotar) normatively references OAIS, and its process parts follow the OAIS functions [EN 9300 (LOTAR)](../../sources/l/lotar-en9300-series_asd_2026.md); see [Validating translations and archiving CAD](../cad-and-pmi-inputs/cad-translation-validation-and-archiving.md).
- The German criteria for trustworthy archives and the Brazilian repository guideline are aligned with OAIS; see [Trustworthy repositories and their certification](trustworthy-repositories.md).
- A German technical guideline defines self-contained AIPs that carry their own [evidence records](../../glossary/e.md#evidence-record); see [Keeping the evidential value of archived records](evidential-value-over-time.md).
- The Korean national archive packages and the Italian index format are national AIP forms; see [Keeping the evidential value of archived records](evidential-value-over-time.md).

## Gaps and open questions

- How OAIS preservation objectives relate to re-running an inspection with an archived environment and source.
- No source in any language describes archiving CT projections or volumes; see [Archiving CT data](../ct-data-formats/ct-data-archival.md).
- The producer–archive interface standards are not in the record.

## See also

- [Trustworthy repositories and their certification](trustworthy-repositories.md) — audits and certification of OAIS-based archives.
- [Preservation metadata, packaging and fixity](preservation-metadata-packaging-and-fixity.md) — PREMIS, BagIt and OCFL, which implement parts of the model.
- [Migration, emulation and virtualisation](migration-and-emulation.md) — the preservation techniques the model names.
- [Validating translations and archiving CAD](../cad-and-pmi-inputs/cad-translation-validation-and-archiving.md) — OAIS applied to CAD and PMI.

## Sources

- [Agenzia per l'Italia Digitale (AgID) 2022](../../sources/i/interoperabilita-aip-sincro_agid_2022.md) — Modelli di interoperabilità tra sistemi di conservazione (Interoperabilità AIP)
- [CCSDS 2024b](../../sources/o/oais-reference-model_ccsds_2024.md) — Reference Model for an Open Archival Information System (OAIS)
- [Courtès et al. 2024](../../sources/s/source-code-archiving-reproducible-deployment_courtes_2024.md) — Source Code Archiving to the Rescue of Reproducible Deployment
- [DIN 31645:2011-11](../../sources/d/din-31645-transfer-long-term-archives_din_2011.md) — DIN 31645:2011-11 — Information und Dokumentation – Leitfaden zur Informationsübernahme in digitale Langzeitarchive / Information and documentation – Guide to the …
- [EN 9300b](../../sources/l/lotar-en9300-series_asd_2026.md) — EN 9300 — series, Aerospace series — LOTAR — LOng Term Archiving and Retrieval of digital technical product documentation such as 3D, CAD and PDM data (ASD-STAN / CEN; …
- [ISO 14721:2025](../../sources/i/iso-14721-oais_iso_2025.md) — ISO 14721:2025 — Space data system practices — Reference model for an open archival information system (OAIS)
- [Kim et al. 2025a](../../sources/o/oais-information-package-historiographical_kim_2025.md) — デジタル資料の長期保存のためのOAIS参照モデルによる情報パッケージの作成：東京大学史料編纂所を事例に
- [Lubell 2010](../../sources/p/product-data-preservation-metadata_lubell_2010.md) — Metadata for Long Term Preservation of Product Data
- [Neuroth et al. 2012](../../sources/l/lza-forschungsdaten-bestandsaufnahme_neuroth_2012.md) — Langzeitarchivierung von Forschungsdaten: Eine Bestandsaufnahme

## Built from

- [areas/P0-11/digest.md](../../../areas/P0-11/digest.md) — L3 overview (topic "Archival reference models and repository trust", language-sweep additions, open questions, terminology); L2 "Archival reference models and trustworthy repositories" and the language-sweep additions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-11; § 3.8

<!-- referenced-by:start -->
## Referenced by

- [Glossary: A](../../glossary/a.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: L](../../glossary/l.md)
- [Glossary: O](../../glossary/o.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: R](../../glossary/r.md)
- [Keeping the evidential value of archived records](evidential-value-over-time.md)
- [Migration, emulation and virtualisation](migration-and-emulation.md)
- [Preservation metadata, packaging and fixity](preservation-metadata-packaging-and-fixity.md)
- [Provenance models](provenance-models.md)
- [Reproducibility and archival](README.md)
- [Trustworthy repositories and their certification](trustworthy-repositories.md)
<!-- referenced-by:end -->

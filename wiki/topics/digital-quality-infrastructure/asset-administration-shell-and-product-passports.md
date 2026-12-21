[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › Asset administration shell and product passports

# Asset administration shell and digital product passports

The [asset administration shell](../../glossary/a.md#asset-administration-shell) (AAS) is an industrial standard for the digital description of one asset, a machine, a product type or a single part, built from [submodels](../../glossary/s.md#submodel) that each hold one kind of data.
The European [digital product passport](../../glossary/d.md#digital-product-passport) (DPP) can be derived from it; this page describes both, the quality submodels that would hold inspection data, and what the research found missing.

## In brief

- One AAS represents exactly one asset, either a type or an instance, with a global asset identifier and any number of specific identifiers.
- Submodels hold typed elements, each of which can point to a dictionary entry that defines its meaning.
- Quality submodels exist for machining quality control, steel inspection documents and digital quality documents.
- An AAS is not itself a passport, but a passport document can be derived from an AAS whose submodels carry the required data.
- European standards for passports cover identifiers at model, batch and item level, and system interoperability; only their scopes were seen.
- No passport example names a submodel for quality or inspection evidence.

## The metamodel

The [metamodel](../../glossary/m.md#metamodel) specification, version 3.2, underlies all submodel templates [AAS metamodel (IDTA-01001)](../../sources/a/aas-metamodel-idta-01001_idta_2026.md):

- One AAS represents exactly one asset, either a type asset or an instance asset, and may point to the AAS it was derived from.
- It carries a [global asset identifier](../../glossary/g.md#global-asset-identifier), whose format follows the [identification link](../../glossary/i.md#identification-link) standard, for example read from a QR code or an RFID tag.
  - It may also carry specific identifiers such as serial number and manufacturer or customer part numbers.
- The AAS, its submodels and concept descriptions are globally identifiable by web addresses, international registration data identifiers or custom identifiers such as [UUIDs](../../glossary/u.md#uuid).
- Submodel elements include property, multi-language property, range, file, reference, relationship, entity, collection, list, operation and event.
  - Each can carry a semantic identifier, for example a dictionary entry of ECLASS or the IEC common data dictionary, and qualifiers.
- Submodel templates are distinguished from instances, and the specification describes how semantic identifiers are matched.
- [Schemas](../../glossary/s.md#schema) exist in XSD, JSON Schema and RDF with SHACL; an AAS can also be serialised as an AASX package.
- The international standard IEC 63278 is related.
- A Python implementation of the metamodel with JSON and XML serialisation and a server is recorded as the [Eclipse BaSyx Python SDK](../../software/eclipse-basyx-python-sdk.md) (MIT).

## Quality submodels

- A machining quality-control submodel holds feature definitions with tolerances and, per measurement, the actual value and an in- or out-of-specification result [IDTA 02049](../../sources/i/idta-02049-quality-control-machining_idta_2025.md).
- A steel submodel represents material inspection documents [IDTA 02032](../../sources/i/idta-02032-inspection-documents-steel_idta_2025.md); see [Material certificates and product inspection documents](../report-formats/material-inspection-documents.md).
- A submodel for [digital quality documents](../../glossary/d.md#digital-quality-document) holds certificates and reports stating [conformity](../../glossary/c.md#conformity), one instance per document [IDTA 02065-1](../../sources/i/idta-02065-digital-quality-documents_idta_2026.md).
  - It reuses the calibration-certificate namespace; only part 1, the core elements, exists.
- A German NDE group mapped the [DICONDE](../../glossary/d.md#diconde) tag tables from the standards' PDF files into AAS submodels per method document [Leinenbach et al. 2026](../../sources/d/diconde-asset-administration-shell_leinenbach_2026.md).
  - DICONDE files were then converted to AAS instances that keep the original [metadata](../../glossary/m.md#metadata) structure; see [DICONDE and DICOM](../ct-data-formats/diconde-and-dicom.md).
- How these submodels could hold CT results is on [Formats for result records](../../stages/result-record-formats.md).

## From shell to passport

- The metamodel's DPP annex maps the European passport standards onto the AAS [AAS metamodel (IDTA-01001)](../../sources/a/aas-metamodel-idta-01001_idta_2026.md):
  - an AAS is not itself a passport; a passport JSON document is derived from an AAS whose submodels carry the required data points plus a passport-metadata submodel;
  - the battery passport is the worked example;
  - two of the standards (access rights, and authentication and integrity) were not yet released.
- A passport-metadata submodel turns an AAS into a passport conforming to the interoperability standard [IDTA 02099-1](../../sources/i/idta-02099-1-digital-product-passport_idta_2026.md):
  - fields include passport identifier, unique product identifier (mapped to the global asset identifier), granularity, schema version, status, last update, operator and facility identifiers;
  - granularity item, model or batch maps to the AAS asset kinds instance, type and batch;
  - a list of content specifications names the submodels that make up the passport, such as nameplate, technical data, handover documentation, condition, material composition and circularity;
  - type-level submodels can be reused by batch or item passports in the AAS, which the European standard itself does not support;
  - the European standard has no explicit versioning, only a last-update date.
  - No submodel for quality or inspection evidence is named in its examples.

## European passport standards

- EN 18219 sets principles for [unique identifiers](../../glossary/u.md#unique-identifier) of products, economic operators and facilities used in passports [EN 18219](../../sources/e/en-18219-dpp-unique-identifiers_cen_2026.md).
  - It covers uniqueness, persistence, syntax, granularity (model, batch, item), interoperability and openness.
  - Only its scope was seen; it is paywalled.
- EN 18223 covers semantic description of a product, a common information model for data dictionaries, metadata models and layered interoperability [EN 18223](../../sources/e/en-18223-dpp-system-interoperability_cen_2026.md).
  - A related standard in the series sets JSON as the exchange syntax, with XML and JSON-LD by content negotiation.
  - Only its scope was seen.
- The EU regulation behind passports, the ESPR, was not read.

## The standards landscape

- A report for the European Commission lists 186 European and international standards and 78 from other bodies relevant to passports [DPP standards landscape (StandICT.eu 2023)](../../sources/d/dpp-standards-landscape_walshe_2023.md).
- It groups them under seven needs:
  - [data carriers](../../glossary/d.md#data-carrier) (2D codes, RFID, print quality); unique identifiers and their verification; the link from physical product to digital representation;
  - access rights; interoperability (semantics, protocols, data models); data storage; and authentication, integrity, security and privacy.
- Entries include the identification-link and AAS standards, data-dictionary standards, identifier standards, W3C [decentralised identifiers](../../glossary/d.md#decentralised-identifier) and [verifiable credentials](../../glossary/v.md#verifiable-credential), and an aerospace sector entry.
- The authors call their relevance assessment a first, non-exhaustive view; it predates the EN 18216–18246 series.

## Gaps and open questions

- No passport or AAS example carries [first article](../../glossary/f.md#first-article), inspection or CT evidence.
- Later parts of the quality-documents submodel are not published.
- The handover-documentation submodel and the AAS package format were not searched.
- EN 18219, EN 18223 and the ESPR were seen only by scope or not at all.

## See also

- [Identifiers for instruments, artefacts and documents](identifiers-for-instruments-and-documents.md) — identifiers that tie parts and instruments to their shells.
- [Reference-material documents, conformity certificates and test reports](reference-material-and-conformity-documents.md) — the document types quality submodels would hold.
- [QIF results and statistics](../report-formats/qif-results-and-statistics.md) — the other machine-readable carrier of measured part results.
- [Results data model (stage S)](../../stages/S-results-data-model.md) — where a CT result record would sit.

## Sources

- [Eclipse BaSyx Python SDK](../../software/eclipse-basyx-python-sdk.md)
- [EN 18219:2026](../../sources/e/en-18219-dpp-unique-identifiers_cen_2026.md) — EN 18219:2026 — Digital product passport — Unique identifiers
- [EN 18223:2026](../../sources/e/en-18223-dpp-system-interoperability_cen_2026.md) — EN 18223:2026 — Digital Product Passport — System interoperability
- [Gayko et al. 2023](../../sources/d/dpp-standards-landscape_walshe_2023.md) — Report of TWG Digital Product Passport: Landscape of Digital Product Passport Standards, V1.0
- [Industrial Digital Twin Association 2025a](../../sources/a/aas-metamodel-idta-01001_idta_2026.md) — Specification of the Asset Administration Shell — Part 1: Metamodel, IDTA-01001, version 3.2 (Antora source in repository admin-shell-io/aas-specs-metamodel, commit …
- [Industrial Digital Twin Association 2025b](../../sources/i/idta-02032-inspection-documents-steel_idta_2025.md) — IDTA 02032 Inspection Documents of Steel Products, Version 1.0 (May 2025)
- [Industrial Digital Twin Association 2025c](../../sources/i/idta-02049-quality-control-machining_idta_2025.md) — IDTA 02049 Quality Control for Machining, Version 1.0 (2025-12-02)
- [Industrial Digital Twin Association 2026a](../../sources/i/idta-02065-digital-quality-documents_idta_2026.md) — IDTA 02065-1 Submodel Digital Quality Documents — Part 1: Core elements, Version 1.0 (March 2026)
- [Industrial Digital Twin Association 2026b](../../sources/i/idta-02099-1-digital-product-passport_idta_2026.md) — IDTA 02099-1 Digital Product Passport — Part 1: Metadata, version 1.0.1 (2026-07-08; 1.0 released 2026-05-28)
- [Leinenbach et al. 2026](../../sources/d/diconde-asset-administration-shell_leinenbach_2026.md) — DICONDE in the Asset Administration Shell: Concepts and Data Workflows for Semantic Interoperability in NDE. Research and Review Journal of Nondestructive Testing …

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topic 6 (AAS and DPP); L2 "AAS and DPP"; gap list
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (AAS and DPP)

<!-- referenced-by:start -->
## Referenced by

- [Digital maturity of the quality infrastructure and machine-readable standards](digital-maturity-and-machine-readable-standards.md)
- [Digital quality infrastructure](README.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: S](../../glossary/s.md)
- [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md)
- [Identifiers for instruments, artefacts and documents](identifiers-for-instruments-and-documents.md)
- [Ontologies and semantic approaches for certificates](ontologies-for-certificates.md)
- [Reference-material documents, conformity certificates and test reports](reference-material-and-conformity-documents.md)
<!-- referenced-by:end -->

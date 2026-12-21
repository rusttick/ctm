[Home](../../README.md) › [Topics](../README.md) › [Report and output formats](README.md) › Digital certificates and reports as outputs

# Digital certificates and reports as outputs

Certificates and [test reports](../../glossary/t.md#test-report) are moving from paper and PDF to [machine-readable](../../glossary/m.md#machine-readable) files that software can check, sign and import.
This page covers what the research records about such files as outputs of a measurement or inspection; the wider digital [quality infrastructure](../../glossary/q.md#quality-infrastructure) (identifiers, signing services, data spaces) has its own folder, [Digital quality infrastructure](../digital-quality-infrastructure/README.md).

## In brief

- The [digital calibration certificate](../../glossary/d.md#digital-calibration-certificate) is an XML [schema](../../glossary/s.md#schema) with [administrative data](../../glossary/a.md#administrative-data), results, optional comment and document parts, and an optional signature.
- In an industrial trial two certificates valid against the schema still failed automated import, because their structures differed.
- The same pattern has been applied to reference-material documents, certificates of [conformity](../../glossary/c.md#conformity) and test reports for additively made parts.
- An [asset administration shell](../../glossary/a.md#asset-administration-shell) [submodel](../../glossary/s.md#submodel) holds "quality documents" for the ISO/IEC 17000 family of certificates and reports.
- Korea now distributes test reports from seven accredited bodies as signed electronic documents; China has a draft information model for electronic test reports.
- No source makes a [first article](../../glossary/f.md#first-article) report or a CT result into one of these formats.

## The digital calibration certificate

The schema (version 3.3.0, LGPL-3.0) has four parts, which it calls rings [DCC schema (PTB)](../../sources/d/dcc-xsd_ptb_2024.md):

- Administrative data: the software that made the certificate, a [unique identifier](../../glossary/u.md#unique-identifier), dates of issue, receipt and calibration, country and language codes.
  - It also holds links to a previous or amended certificate, the laboratory, responsible persons and main signer, the customer, and the items with maker, model and owner.
- Measurement results: methods, software, measuring equipment, influence conditions, and results as [D-SI](../../glossary/d.md#d-si) quantities with [metadata](../../glossary/m.md#metadata).
- An optional free comment, and an optional document part, for example an embedded human-readable PDF.
- An optional XML [digital signature](../../glossary/d.md#digital-signature).

Statements carry a norm or reference, a [traceability](../../glossary/t.md#traceability) flag, validity, the responsible authority and a conformity value: pass, fail, conditionalPass, conditionalFail, noPass or noFail.
The schema notes funding from two research projects; tools in the publisher's repositories (validator, examples, viewer) were not inspected.

### Experience in use

A consortium built a fully digital two-link temperature traceability chain with schema version 2.4.0 [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md):

- certificates were made by web form and by export from a laboratory database, then validated against the schema;
- organisation-level [digital seals](../../glossary/e.md#electronic-seal) in XAdES form, stated as eIDAS-compliant, were applied and checked after cloud transfer;
- a human-readable view was rendered by XSLT, and certificates were imported into a calibration management system.
- Two certificates, both valid against the schema, failed automated import because their structures differed; the authors call for use-case "good practice" sub-schemas.
- Stated gaps: D-SI lost numeric [resolution](../../glossary/r.md#resolution) (1.00 stored as 1), and there was no field for the reference instrument's calibration due date.
- Limits: a demonstration PKI only; long-term storage out of scope; the end user's own process measurements were not in the chain.

Two more papers were recorded but blocked: an overview of the certificate for an end-to-end digital quality infrastructure, and a PDF/A-3 container that embeds the XML in an archival PDF [Hackel et al. 2023](../../sources/d/dcc-end-to-end-quality-infrastructure_hackel_2023.md) [Boschung et al. 2021](../../sources/p/pdfa3-dcc_boschung_2021.md).

## Other certificate types on the same pattern

- The [digital reference material document](../../glossary/d.md#digital-reference-material-document) turns reference-material certificates into XML objects on the certificate and D-SI approach [Prellwitz et al. 2025](../../sources/d/digital-reference-material-document_prellwitz_2025.md).
  - Containers: administrative data, materials, property values with units and uncertainties, statements, comment, embedded documents and several XML signatures.
  - The toolkit has a schema at version 0.2.0, an XSLT view and an online authoring prototype; integrity, issuer identity and sovereign sharing are open.
- The [digital certificate of conformity](../../glossary/d.md#digital-certificate-of-conformity) is a modular XML schema for conformity-assessment results under ISO/IEC 17065 [D-CoC (PTB)](../../sources/d/digital-certificate-of-conformity_ptb_2026.md).
  - First profiles cover [legal metrology](../../glossary/l.md#legal-metrology) and explosion protection, focused on EU-type examination certificates; schema version and licence are not stated.
- An asset administration shell submodel holds [digital quality documents](../../glossary/d.md#digital-quality-document): certificates and reports stating conformity of an asset [IDTA 02065-1](../../sources/i/idta-02065-digital-quality-documents_idta_2026.md).
  - One submodel instance per document; part 1 has the core elements common to the ISO/IEC 170xx family and reuses the calibration-certificate namespace.
  - Later parts are planned for [conformity assessment](../../glossary/c.md#conformity-assessment), reference materials, testing and verification.
- Machine-readable steel [material certificates](../../glossary/m.md#material-certificate) are on [Material certificates and product inspection documents](material-inspection-documents.md).

## Digital test reports

- A German project built a machine-readable [digital test report](../../glossary/d.md#digital-test-report) for additively made parts, using the calibration-certificate schema as container [Laquai & Krasniqi 2026](../../sources/d/digital-test-report-additive-parts-dcc_laquai_2026.md).
  - A test platform with the part and specimens is built repeatedly with different parameters; the results to be documented set the report structure.
  - Only the abstract was read.
- A Chinese group-standard draft specifies basic information for electronic test reports [T/CAS draft (CAS 2020)](../../sources/e/electronic-test-report-basic-information_cas_2020.md).
  - Its information summary groups basic data, commissioning party, testing body, sample, test items, security data, attachments and platform data.
  - An electronic seal is embedded when the report is generated, against tampering. The text was seen only through search extracts.
- Korea moved test reports of seven accredited bodies from paper to electronic documents on a national e-trade platform [MOTIE 2025](../../sources/d/digital-test-report-distribution-utradehub_motie_2025.md).
  - Receivers are the national power utility, five generating companies and the energy agency; about 2 million reports a year.
  - Reports go into an electronic document wallet with real-time [authenticity](../../glossary/a.md#authenticity) checks; encryption, [blockchain](../../glossary/b.md#blockchain) and electronic signatures are named.
  - No data format or schema is named.

## Gaps and open questions

- Which certificate type, if any, carries a first article or [inspection report](../../glossary/i.md#inspection-report).
- No link from machine-readable certificates to CT [reference objects](../../glossary/r.md#reference-object) or CT results was found.
- The D-CoC specification and the PDF/A-3 container paper were not read.
- How certificate statuses (conditional pass and fail) map onto QIF characteristic statuses.

## See also

- [Digital quality infrastructure](../digital-quality-infrastructure/README.md) — certificates, units, identifiers and signing in full.
- [Formats for result records](../../stages/result-record-formats.md) — certificates among the carriers of a CT result record.
- [Uncertainty in reports and result formats](uncertainty-in-report-formats.md) — how D-SI and other formats write uncertainty.
- [Electronic records, signatures and data integrity](electronic-records-and-data-integrity.md) — seals, signatures and tamper evidence of reports.

## Sources

- [Boschung et al. 2021](../../sources/p/pdfa3-dcc_boschung_2021.md) — PDF/A-3 solution for digital calibration certificates
- [CAS 2020](../../sources/e/electronic-test-report-basic-information_cas_2020.md) — T/CAS XXXX—2020 电子检验检测报告基础信息规范 (征求意见稿) (English: Specification of basic information for electronic inspection and testing reports, public-comment draft)
- [Hackel et al. 2023](../../sources/d/dcc-end-to-end-quality-infrastructure_hackel_2023.md) — The Digital Calibration Certificate (DCC) for an End-to-End Digital Quality Infrastructure for Industry 4.0
- [Industrial Digital Twin Association 2026a](../../sources/i/idta-02065-digital-quality-documents_idta_2026.md) — IDTA 02065-1 Submodel Digital Quality Documents — Part 1: Core elements, Version 1.0 (March 2026)
- [Laquai & Krasniqi 2026](../../sources/d/digital-test-report-additive-parts-dcc_laquai_2026.md) — Entwicklung eines digitalen Prüfberichts für additiv gefertigte Bauteile
- [MOTIE 2025](../../sources/d/digital-test-report-distribution-utradehub_motie_2025.md) — 시험인증서도 디지털 유통 개시한다 — 디지털시험성적서 유통 업무협약식 개최 (English: Digital distribution of test certificates begins — MOU on distribution of digital test reports)
- [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md) — Digital Calibration Certificate in an industrial application
- [Physikalisch-Technische Bundesanstalt 2019](../../sources/d/dcc-xsd_ptb_2024.md) — DCC — Digital Calibration Certificate XML Schema Definition, version 3.3.0 (dcc.xsd), importing the D-SI schema (https://ptb.de/si/v2.2.1/SI_Format.xsd) and W3C XML …
- [Physikalisch-Technische Bundesanstalt 2026](../../sources/d/digital-certificate-of-conformity_ptb_2026.md) — Digital Certificate of Conformity (D-CoC)
- [Prellwitz et al. 2025](../../sources/d/digital-reference-material-document_prellwitz_2025.md) — The Digital Reference Material Document: From Paper Certificates to Interoperable Data Objects in Digital Quality Infrastructure

## Built from

- [areas/P0-05/digest.md](../../../areas/P0-05/digest.md) — L2 "Digital certificates and quality documents", "Electronic records and signatures"; language sweep "Digital and tamper-evident reports"; leads handed on
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-05 (digital certificates, tamper evidence / digital reports); § 5.1 block T09 (P0-12 item)

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing data and build records](additive-manufacturing-data-records.md)
- [Assessing file formats for archiving](../reproducibility-and-archival/archival-format-assessment.md)
- [Electronic records, signatures and data integrity](electronic-records-and-data-integrity.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Generating, validating and revising certificates](../digital-quality-infrastructure/certificate-generation-validation-and-revision.md)
- [Glossary: D](../../glossary/d.md)
- [Good-practice certificates and the refType vocabulary](../digital-quality-infrastructure/good-practice-certificates-and-reftypes.md)
- [Machine-readable statements of conformity](../digital-quality-infrastructure/machine-readable-conformity-statements.md)
- [Material certificates and product inspection documents](material-inspection-documents.md)
- [National programmes for digital certificates](../digital-quality-infrastructure/national-digital-certificate-programmes.md)
- [National report conventions](national-report-conventions.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
- [Reference-material documents, conformity certificates and test reports](../digital-quality-infrastructure/reference-material-and-conformity-documents.md)
- [Report and output formats](README.md)
- [Reports of laboratories and inspection bodies](laboratory-and-inspection-body-reports.md)
- [Results data model (stage S)](../../stages/S-results-data-model.md)
- [Results data model and records](../../threads/results-and-records.md)
- [The digital calibration certificate: concept and structure](../digital-quality-infrastructure/dcc-concept-and-structure.md)
- [Uncertainty in reports and result formats](uncertainty-in-report-formats.md)
- [Using certificates automatically](../digital-quality-infrastructure/automated-use-of-certificates.md)
- [Virtual reference objects and digital records](../reference-objects/virtual-reference-objects.md)
<!-- referenced-by:end -->

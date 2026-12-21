[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › Generating, validating and revising certificates

# Generating, validating and revising certificates

A [machine-readable](../../glossary/m.md#machine-readable) certificate must be produced from the laboratory's data, checked before anyone relies on it, carried to the user, and replaced when it is corrected.
This page gathers what the research recorded on each of these steps for the [digital calibration certificate](../../glossary/d.md#digital-calibration-certificate); signing is on [Signatures, seals and time stamps for quality documents](signatures-seals-and-time-stamps.md).

## In brief

- Laboratories fill certificates from spreadsheets, databases, web forms or wizards; most sources start from a template.
- [Schema validation](../../glossary/s.md#schema-validation) catches structural errors; logical rules, such as dates in the right order, need [Schematron](../../glossary/s.md#schematron).
- A certificate can name its schema version and location, so a receiver can fetch the right schema automatically.
- Certificates valid against the schema can still fail import, so [validation](../../glossary/v.md#validation) alone does not ensure that software understands them.
- One prototype keeps every version of a certificate in a temporal database and shows differences between versions.
- A signature cannot mark a certificate as superseded; one project added a revision database run by the laboratory.

## Generating certificates

- A UK national institute filled a minimal, schema-valid template from two spreadsheet workbooks, one for [administrative data](../../glossary/a.md#administrative-data) and one for results [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md).
  - Software converted XML elements to nested dictionaries and back, then validated the file against the D-SI and certificate schemas.
  - Tools named: Python with the open-source openpyxl and xmlschema libraries.
  - The workbooks were filled by hand, which the authors call error-prone; signatures and security were not addressed.
- A Czech pilot attached the XML part to the laboratories' existing spreadsheet templates and exported it as a separate file [ÚNMZ pilot (Korčák 2025)](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md).
  - The accredited human-readable certificate stayed unchanged; the first mass template was to go live in two laboratories in December 2025.
- An industrial trial made certificates by web form and by export from a laboratory database [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md); see [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md).
- China's national institute generates certificates through microservices with a REST interface for machines and a web wizard for people [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md).
  - Services include template management, generation, verification, schema management, a calibration calculation tool and identifier management.
- Colombia's national institute builds web apps meant to emit structured, machine-readable files, including XML during reference-material characterisation [Paredes et al. 2025](../../sources/m/metrological-information-management-system-r-shiny_paredes_2025.md).
- Authoring tools recorded: the [GEMIMEG tool](../../software/gemimeg-tool.md) (EUPL-1.2) and the schema itself, [DCC XSD](../../software/dcc-xsd.md) (LGPL-3.0).

## Validating certificates

A PTB team describes two layers of validation [Söylev Öktem et al. 2023](../../sources/d/dcc-xml-validation-methods_soylevoktem_2023.md):

- [XSD](../../glossary/s.md#schema) validation catches structural errors: missing mandatory fields, misspelt or misplaced elements, wrong data types and wrong multiplicity.
- It cannot check logical or integrity rules, for example that the begin date is not after the end date.
- Such rules are written in Schematron, an ISO standard, as XPath assertions grouped into patterns, each with a role such as warning or error.
- PTB built a Schematron tool from open-source parts; the rule set is not published in the paper.

Other sources add to this:

- A process-monitoring demonstrator reads the schema version and location from the certificate's preamble, downloads that schema and validates against it [Brunner et al. 2026](../../sources/a/automated-traceability-process-monitoring-dcc_brunner_2026.md).
  - This checks structure and terminology only.
- A German project's receiving software checked well-formedness, validated against the schema and verified the signature, including the [accreditation](../../glossary/a.md#accreditation) symbol [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md).
- In an industrial trial two schema-valid certificates failed automated import because their structures differed [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md); restricted good-practice forms answer this ([Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md)).
- A Mexican laboratory's online validator checks the issuer against a list of signatories and that the signing certificate is valid [Medrano Montoya & González de la Cruz 2022](../../sources/d/digitalizacion-certificados-calibracion_medrano_2022.md).

## Carrying certificates without a network

A Chinese group stores certificates on RFID tags fixed to the instrument [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md):

- A reduced profile keeps administrative data and results and drops the comment, document and signature; it still validates against schema 3.2.1.
- The XML is compressed with zlib and split across a group of 13.56 MHz tags, each segment numbered; the reader reorders, joins and decompresses.
- Compression reduced the PTB good-practice examples by about 77–83 %, from 15–35 kB to 3.5–6.6 kB.
- Integrity and [authenticity](../../glossary/a.md#authenticity) of the tag-borne file are not addressed, because the signature is removed.

Tags and other [data carriers](../../glossary/d.md#data-carrier) are also discussed on [Identifiers for instruments, artefacts and documents](identifiers-for-instruments-and-documents.md).

## Versions and revisions

- The common administrative core has a revision number and the number of the first certificate issued, both optional [DKD-E 0-2](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md).
- A university and NMI prototype stores certificate XML in a relational database without depending on the schema [Galpin et al. 2023](../../sources/d/dcc-modifications-tracking-viewing_galpin_2023.md).
  - Each node is labelled, and transaction-time columns keep every change instead of overwriting it.
  - The web view shows the current certificate, its state at a past time, and differences between two versions.
  - The authors frame this as [provenance](../../glossary/p.md#provenance): successive calibrations of an artefact differ in data and in who signed them.
  - It is a single-certificate prototype; editing, validation, signing and multi-certificate comparison were left for later.
  - Provenance models, and a Python library for the W3C model, [prov](../../software/prov.md) (MIT), are on [Provenance models](../reproducibility-and-archival/provenance-models.md).
- NIST updates 150–200 reference-material certificates a year and needs links to historical versions [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md).
- A signature can be revoked only as a whole and only for the future, so it cannot mark one certificate as superseded [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md).
  - The project added a revision database hosted by the laboratory.
  - For each certificate it stores the [unique identifier](../../glossary/u.md#unique-identifier), certificate number, issue date and a [hash](../../glossary/h.md#hash) of the customer order number.
  - A revised certificate is entered as valid and the old entry marked invalid; data stay with the laboratory, with data protection given as the reason.
- A Turkish proposal adds revisions as new ledger entries and chains each new certificate of an instrument to the hash of the previous one [Danacı & Aydemir 2024](../../sources/d/dcc-dtr-sharing-metrology-network_danaci_2024.md); see [Using certificates automatically](automated-use-of-certificates.md).

## Gaps and open questions

- No published Schematron rule set for certificates was found.
- How a receiver learns that a certificate has been withdrawn is solved only by project prototypes.
- No source signs a reduced, tag-borne certificate.
- The archival PDF/A-3 container was not read; long-term keeping of signed records is on [Keeping the evidential value of archived records](../reproducibility-and-archival/evidential-value-over-time.md).

## See also

- [The digital calibration certificate: concept and structure](dcc-concept-and-structure.md) — the structure being generated and validated.
- [Using certificates automatically](automated-use-of-certificates.md) — what receivers do once a certificate is valid.
- [Electronic records, signatures and data integrity](../report-formats/electronic-records-and-data-integrity.md) — rules for electronic records and audit trails.
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — provenance and tamper evidence of result records.

## Sources

- [Brunner et al. 2026](../../sources/a/automated-traceability-process-monitoring-dcc_brunner_2026.md) — Towards fully automated metrological traceability in process monitoring: a demonstrator approach highlighting the benefits of Digital Calibration Certificates (DCCs)
- [Danacı & Aydemir 2024](../../sources/d/dcc-dtr-sharing-metrology-network_danaci_2024.md) — Investigation of Digital Calibration Certificate - Digital Test Report Sharing in Metrology Network
- [DCC XSD](../../software/dcc-xsd.md)
- [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md) — DIGITAL NIST: An examination of the obstacles and opportunities in the digital transformation of NIST's reference materials
- [Galpin et al. 2023](../../sources/d/dcc-modifications-tracking-viewing_galpin_2023.md) — Tracking and viewing modifications in digital calibration certificates
- [GEMIMEG tool](../../software/gemimeg-tool.md)
- [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md) — Design and Implementation of Digital Calibration Certificate for RFID Tag Storage
- [Korčák 2025](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md) — Závěrečná zpráva k úkolu Programu rozvoje metrologie 2025: VII/9/25 Tvorba číselníků měřidel s jejich specifikacemi MPE a MPL pro DCC a jejich zpracování na straně …
- [Krah et al. 2024](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md) — Common requirements for machine-readable certificates in the ISO 17000 series
- [Medrano Montoya & González de la Cruz 2022](../../sources/d/digitalizacion-certificados-calibracion_medrano_2022.md) — Digitalización de certificados de calibración en los laboratorios de metrología ante la norma NMX-EC-17025-IMNC-2018
- [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md) — Digital Calibration Certificate in an industrial application
- [Paredes et al. 2025](../../sources/m/metrological-information-management-system-r-shiny_paredes_2025.md) — A proof of concept for a Metrological Information Management System (MIMS) based on Open-Source R-Shiny
- [prov](../../software/prov.md)
- [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md) — DCC Use Case: Vollständig digitale Rückführungskette vom nationalen Metrologieinstitut über Kalibrierlabor in die Industrie (DCC2Ind)
- [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md) — Case study on the generation and use of digital calibration certificates
- [Söylev Öktem et al. 2023](../../sources/d/dcc-xml-validation-methods_soylevoktem_2023.md) — Validation methods in the preparation of XML-based Digital Calibration Certificates (DCCs)
- [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md) — The architecture of the metrological digital certificate system based on the SI Digital Framework

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L2 "DCC practice and case studies", "DCC lifecycle, validation and provenance"; language-sweep additions (revision database, RFID, national programmes)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (DCC lifecycle and validation)

<!-- referenced-by:start -->
## Referenced by

- [Accreditation in the trust chain](accreditation-in-the-trust-chain.md)
- [Digital quality infrastructure](README.md)
- [Glossary: S](../../glossary/s.md)
- [Identifiers for instruments, artefacts and documents](identifiers-for-instruments-and-documents.md)
- [The digital calibration certificate: concept and structure](dcc-concept-and-structure.md)
- [Using certificates automatically](automated-use-of-certificates.md)
<!-- referenced-by:end -->

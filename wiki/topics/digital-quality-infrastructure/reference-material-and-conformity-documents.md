[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › Other digital quality documents

# Reference-material documents, conformity certificates and test reports

The [calibration certificate](../../glossary/c.md#calibration-certificate) was the first quality document to get a [machine-readable](../../glossary/m.md#machine-readable) form, and the same approach is being extended to certificates of reference materials, certificates of [conformity](../../glossary/c.md#conformity), verification certificates and [test reports](../../glossary/t.md#test-report).
This page describes those document types as the research recorded them, and the open question of which of them, if any, would carry a [first article](../../glossary/f.md#first-article) or [inspection report](../../glossary/i.md#inspection-report).

## In brief

- A German expert report fixes administrative fields shared by all machine-readable certificates of the ISO/IEC 17000 family.
- NIST found the calibration certificate unsuitable for reference-material certificates and called for a separate [schema](../../glossary/s.md#schema).
- The [digital reference material document](../../glossary/d.md#digital-reference-material-document) and the [digital certificate of conformity](../../glossary/d.md#digital-certificate-of-conformity) follow the calibration-certificate pattern; the conformity specification was not read.
- China's national institute plans separate schemas for test reports, verification certificates and reference-material certificates.
- A machine-readable [digital test report](../../glossary/d.md#digital-test-report) format is not yet internationally agreed; one German project used the calibration schema for additively made parts.
- Only part 1 of the [asset administration shell](../../glossary/a.md#asset-administration-shell) [submodel](../../glossary/s.md#submodel) for [digital quality documents](../../glossary/d.md#digital-quality-document) exists.
- Which document type would carry a first article or inspection report is an open question in the record, not a conclusion.

## A shared administrative core

- The German calibration service's first expert report covers all certificate types of the ISO/IEC 17000 family [DKD-E 0-2](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md):
  - calibration and test reports (ISO/IEC 17025), reference-material certificates (ISO 17034), proficiency-test reports (ISO/IEC 17043);
  - product-certification certificates (ISO/IEC 17065) and EU-type examination certificates.
- It harmonises the administrative fields only; results differ too much in meaning between the standards.
- Product certification depends on certification programmes, which limits harmonisation there.
- The field list is on [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md).

## Reference-material certificates

- NIST ran a pilot in 2022 to produce digital calibration reports and digital certificates of analysis for its Standard Reference Materials [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md):
  - over 1100 materials in about 30 categories;
  - it found the calibration certificate, built around ISO/IEC 17025, unsuitable for the content of reference-material certificates;
  - it called for a separate schema, to be compared later with the calibration certificate for reusable parts.
- Challenges listed by NIST:
  - certificates for a whole batch versus serialised certificates per unit, which are private to the customer and need access control;
  - values given as single values, several values or DNA sequences; demand for non-SI units; special characters;
  - 150–200 revised certificates a year, with links to history; figures and photos; human-readable versions still needed.
- Germany's materials institute turns reference-material certificates into XML documents on the calibration-certificate and D-SI approach [Prellwitz et al. 2025](../../sources/d/digital-reference-material-document_prellwitz_2025.md).
  - Its containers, toolkit and open issues are on [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md).
- Colombia's national institute aims to produce digital certificates of reference materials from its web apps, linked to [SI Reference Point](../../glossary/s.md#si-reference-point) identifiers [Paredes et al. 2025](../../sources/m/metrological-information-management-system-r-shiny_paredes_2025.md).
  - Most parts were still in development, and the national standards and [accreditation](../../glossary/a.md#accreditation) bodies were not yet involved.

## Certificates of conformity

- PTB's [digital certificate of conformity](../../glossary/d.md#digital-certificate-of-conformity) is a modular XML schema for conformity-assessment results under ISO/IEC 17065 [D-CoC (PTB)](../../sources/d/digital-certificate-of-conformity_ptb_2026.md).
  - First profiles are for [legal metrology](../../glossary/l.md#legal-metrology) and explosion protection, focused on EU-type examination certificates.
  - The specification is hosted on an EU platform that needs a login; it was not read.
- The asset administration shell submodel for digital quality documents covers certificates and reports stating conformity of an asset [IDTA 02065-1](../../sources/i/idta-02065-digital-quality-documents_idta_2026.md).
  - Part 1 holds the core common to the ISO/IEC 170xx family; parts for testing, verification and [conformity assessment](../../glossary/c.md#conformity-assessment) are planned but not published.
  - See [Asset administration shell and digital product passports](asset-administration-shell-and-product-passports.md).

## Test and verification documents

- China's national institute gives each certificate type its own schema and meta-model [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md):
  - calibration certificate, digital test report, digital verification certificate and digital reference-material certificate; "digital conformance" is also shown.
- A Turkish paper notes that a machine-readable test-report format is not yet internationally agreed [Danacı & Aydemir 2024](../../sources/d/dcc-dtr-sharing-metrology-network_danaci_2024.md).
  - It lists the ISO/IEC 17025 report contents such a file must carry.
- A Czech pilot could not verify the digital test-report step, because commercial instrument databases could not hold certificate data [ÚNMZ pilot (Korčák 2025)](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md).
  - The pilot used calibration request and answer messages of the German tool's data structure.
- A German project built a test report for additively made parts in the calibration-certificate schema; only the abstract was read [Laquai & Krasniqi 2026](../../sources/d/digital-test-report-additive-parts-dcc_laquai_2026.md).
- Korean digital test reports, which are signed electronic documents with no named schema, are on [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md).
- Machine-readable steel [material certificates](../../glossary/m.md#material-certificate) are on [Material certificates and product inspection documents](../report-formats/material-inspection-documents.md).

## Which document would carry an inspection report

The record keeps this as a question:

- The calibration certificate is for calibration; the certificate of conformity is for product certification.
- Measured results of parts are held by a machining quality-control submodel [IDTA 02049](../../sources/i/idta-02049-quality-control-machining_idta_2025.md) and by QIF; see [QIF results and statistics](../report-formats/qif-results-and-statistics.md).
- A steel inspection-document submodel exists for material certificates [IDTA 02032](../../sources/i/idta-02032-inspection-documents-steel_idta_2025.md).
- No source makes a first article report or a CT inspection result into any of these document types.
- The first-article forms themselves are on [First article and approval report forms](../report-formats/fai-and-approval-report-forms.md).

## Gaps and open questions

- The conformity-certificate specification was not read.
- The planned submodel parts for testing, verification and conformity assessment are not published.
- No agreed machine-readable format exists for test reports or inspection reports.
- NIST's companion papers on digital calibration reports were not searched.

## See also

- [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md) — these documents as output formats, with the reference-material document in detail.
- [Records, reports and certificates](../report-formats/inspection-records-reports-and-certificates.md) — record, report and certificate as document classes.
- [First article records and reports](../first-article-inspection/fai-records-and-reports.md) — what a first article report holds.
- [Results data model (stage S)](../../stages/S-results-data-model.md) — the record a CT result feeds.

## Sources

- [Danacı & Aydemir 2024](../../sources/d/dcc-dtr-sharing-metrology-network_danaci_2024.md) — Investigation of Digital Calibration Certificate - Digital Test Report Sharing in Metrology Network
- [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md) — DIGITAL NIST: An examination of the obstacles and opportunities in the digital transformation of NIST's reference materials
- [Industrial Digital Twin Association 2025b](../../sources/i/idta-02032-inspection-documents-steel_idta_2025.md) — IDTA 02032 Inspection Documents of Steel Products, Version 1.0 (May 2025)
- [Industrial Digital Twin Association 2025c](../../sources/i/idta-02049-quality-control-machining_idta_2025.md) — IDTA 02049 Quality Control for Machining, Version 1.0 (2025-12-02)
- [Industrial Digital Twin Association 2026a](../../sources/i/idta-02065-digital-quality-documents_idta_2026.md) — IDTA 02065-1 Submodel Digital Quality Documents — Part 1: Core elements, Version 1.0 (March 2026)
- [Korčák 2025](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md) — Závěrečná zpráva k úkolu Programu rozvoje metrologie 2025: VII/9/25 Tvorba číselníků měřidel s jejich specifikacemi MPE a MPL pro DCC a jejich zpracování na straně …
- [Krah et al. 2024](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md) — Common requirements for machine-readable certificates in the ISO 17000 series
- [Laquai & Krasniqi 2026](../../sources/d/digital-test-report-additive-parts-dcc_laquai_2026.md) — Entwicklung eines digitalen Prüfberichts für additiv gefertigte Bauteile
- [Paredes et al. 2025](../../sources/m/metrological-information-management-system-r-shiny_paredes_2025.md) — A proof of concept for a Metrological Information Management System (MIMS) based on Open-Source R-Shiny
- [Physikalisch-Technische Bundesanstalt 2026](../../sources/d/digital-certificate-of-conformity_ptb_2026.md) — Digital Certificate of Conformity (D-CoC)
- [Prellwitz et al. 2025](../../sources/d/digital-reference-material-document_prellwitz_2025.md) — The Digital Reference Material Document: From Paper Certificates to Interoperable Data Objects in Digital Quality Infrastructure
- [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md) — The architecture of the metrological digital certificate system based on the SI Digital Framework

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topics 2 and 5 (reference-material and conformity documents); L2 "Reference-material and conformity certificates"; open question on the FAI document type
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (reference-material and conformity certificates; open question); § 5.1 block T09; § 6.2 (test report / inspection report / certificate)

<!-- referenced-by:start -->
## Referenced by

- [Asset administration shell and digital product passports](asset-administration-shell-and-product-passports.md)
- [Digital quality infrastructure](README.md)
- [Glossary: S](../../glossary/s.md)
<!-- referenced-by:end -->

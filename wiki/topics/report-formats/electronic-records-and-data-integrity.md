[Home](../../README.md) › [Topics](../README.md) › [Report and output formats](README.md) › Electronic records, signatures and data integrity

# Electronic records, signatures and data integrity

When [inspection records](../../glossary/i.md#inspection-record) and reports are electronic, rules decide whether they count: who may change them, how a signature is bound to them, how long they are kept and how a reader can tell they are genuine.
This page sets out those rules and the national practice the research found; the technical means of [tamper evidence](../../glossary/t.md#tamper-evidence) ([hash chains](../../glossary/h.md#hash-chain), logs, ledgers) are on [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md).

## In brief

- US rules accept [electronic records](../../glossary/e.md#electronic-record) and signatures in place of paper if systems are validated, changes leave an [audit trail](../../glossary/a.md#audit-trail) and signatures cannot be copied off.
- A Spanish [accreditation](../../glossary/a.md#accreditation) guide asks inspection bodies to keep the data that let a result be reproduced, and to check system-generated reports against the original data.
- The 2026 inspection-body standard adds a clause on data control and digital systems.
- Report formats and national rules use electronic seals, qualified electronic signatures, inspector stamps and digital signatures over the whole report.
- Korean and Japanese work addresses forged or altered [test reports](../../glossary/t.md#test-report) and quality records.
- Retention periods range from what the customer requires to ten years and more.

## US rules for electronic records and signatures

21 CFR Part 11 sets when the US regulator accepts electronic records and signatures in place of paper [21 CFR Part 11](../../sources/c/cfr21-part11-electronic-records_fda_2026.md).

Controls for closed systems (§ 11.10):

- system [validation](../../glossary/v.md#validation) and the ability to detect altered records;
- accurate and complete copies, both human-readable and electronic;
- records protected and retrievable through the retention period, with access limited to authorised people;
- secure, computer-generated, time-stamped audit trails that do not hide earlier entries;
- checks on the sequence of operations, on authority and on devices; trained staff, accountability policies and change control of documentation.

Open systems add encryption and digital signature standards (§ 11.30).
A signed record shows the printed name of the signer, the date and time and the meaning of the signature (review, approval, responsibility, authorship), also in any printout (§ 11.50).
Signatures are linked to their records so that they cannot be cut out, copied or transferred (§ 11.70).

## Data integrity for accredited bodies

A Spanish accreditation guide on [data integrity](../../glossary/d.md#data-integrity) asks bodies to show that data are attributable, traceable, accurate and retrievable over their life; it names ALCOA and ALCOA+ [G-ENAC-24](../../sources/d/data-integrity-guide-g-enac-24_enac_2022.md).
Its annex for inspection bodies asks for:

- an inventory of computer systems and data-generating equipment, with validation or verification records and revalidation after relevant changes;
- integrity of data from equipment the body does not own, and controlled identification of items;
- inspection records that also keep the "dynamic data", the data that let the result be reproduced from the primary data;
- an automatic record of user and date-time for electronic records, and changes traceable to originals;
- reports checked against originals or, if a system generates them, validated consistency between report and original electronic data;
- security of electronic transmission in proportion to risk, and approval by a legally valid [electronic signature](../../glossary/d.md#digital-signature);
- traced reissues and corrections.
- General-purpose commercial software without customisation is taken as validated; customised software must be validated.

- The 2026 edition of the inspection-body standard strengthens data and information control, with a clause on digital systems, AI and remote inspection, per the Spanish accreditation body [ISO/IEC 17020](../../sources/i/iso-iec-17020_iso_2012.md).
- The accreditation policy for inspection bodies asks for secure, controlled access to electronic seals and authorisations [ILAC-P15](../../sources/i/ilac-p15-iso17020-application_ilac_2020.md).

## Signatures and seals in practice

- Aerospace first-article forms accept electronic identification and signature [9102 forms (IAQG 2020)](../../sources/a/as9102-forms_iaqg_2020.md).
- The Italian accreditation body accepts a digital signature over the whole document as the mark of a report's end [Scognamiglio 2024](../../sources/t/test-report-requirements-findings_accredia_2024.md).
- Russian electronic verification certificates, notices and protocols carry an enhanced [qualified electronic signature](../../glossary/q.md#qualified-electronic-signature) [Order No. 2510](../../sources/v/verification-procedure-certificate-content-order-2510_minpromtorg_2020.md).
- A Chinese draft for electronic test reports embeds an [electronic seal](../../glossary/e.md#electronic-seal) when the report is generated [T/CAS draft (CAS 2020)](../../sources/e/electronic-test-report-basic-information_cas_2020.md).
- A Chinese military procedure uses inspector stamps as the means of signature [NUAA 2018](../../sources/i/inspection-process-control-procedure_nuaa_2018.md).
- Certificate [schemas](../../glossary/s.md#schema) use XML signatures; one industrial trial used organisation-level seals in XAdES form [DCC schema (PTB)](../../sources/d/dcc-xsd_ptb_2024.md) [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md).

## Against forged and altered reports

- A Korean defence agency study addresses forged or altered test reports for military supplies [Lee et al. 2016](../../sources/t/test-report-anti-forgery-architecture-defence_lee_2016.md).
  - It proposes one system from test request to report issue, with receipt [time stamps](../../glossary/t.md#time-stamp) applied through electronic signatures so that reports carry legal force.
  - Reports link to contract numbers; the agency can check [authenticity](../../glossary/a.md#authenticity) and collect statistics. Only the abstract was seen.
- Korea's digital test-report distribution names encryption, blockchain and electronic signatures, with real-time authenticity checks [MOTIE 2025](../../sources/d/digital-test-report-distribution-utradehub_motie_2025.md).
- A Japanese prototype writes asphalt-plant quality-control test data (Marshall stability) to a [blockchain](../../glossary/b.md#blockchain)-based system to raise their reliability [Yokoyama et al. 2024](../../sources/b/blockchain-quality-records-asphalt-plant_yokoyama_2024.md).
  - The abstract states that the effect was confirmed in a demonstration; the design is not described.
- A Chinese medical-device rule asks for reports without alterations and a signed declaration of authenticity from the applicant [NMPA 2021](../../sources/m/medical-device-self-test-report-framework_nmpa_2021.md).

## Retention

- US electronic records stay retrievable through their retention period [21 CFR Part 11](../../sources/c/cfr21-part11-electronic-records_fda_2026.md).
- US nuclear rules leave retention duration, location and responsibility to the applicant; records must be identifiable and retrievable [10 CFR 50 App. B](../../sources/c/cfr10-part50-appb-qa-criteria_nrc_2026.md).
- The oil-and-gas quality standard raised its [retention period](../../glossary/r.md#retention-period) from 5 years to 10, per secondary sources [API Spec Q1](../../sources/a/api-spec-q1-oil-gas-qms_api_2023.md).
- The German automotive volume on documented information classifies records and limits archiving to what law demands [VDA Band 1](../../sources/v/vda1-documented-information-retention_vda_2026.md).
  - A contract clause seen in search results cites a 15-year duty for proof documents with reference to it; this was not verified.
- NATO final-inspection rules ask for kept documented information of inspection and test that shows [conformity](../../glossary/c.md#conformity) [ČOS 051673 (AQAP-2131)](../../sources/a/aqap-2131-final-inspection-test-cos-051673_uos_2021.md).
- First-article retention values are on [First article records and reports](../first-article-inspection/fai-records-and-reports.md).

## Gaps and open questions

- The data clause of the 2026 inspection-body standard and the guide's annex for that edition were not read.
- What "dynamic data" means for a CT measurement, whose primary data are projections and volumes, is not stated by any source.
- No source signs or archives CT volumes or projection sets.

## See also

- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — provenance models, time stamps, hash chains and ledgers.
- [Digital certificates and reports as outputs](digital-certificates-and-reports.md) — signed machine-readable certificates and reports.
- [Archiving CT data](../ct-data-formats/ct-data-archival.md) — archiving CT data.
- [Archiving quality and measurement records](../reproducibility-and-archival/quality-and-measurement-record-archiving.md) — data-integrity rules, archive and true copies for measurement records.

## Sources

- [10 CFR Part 50 Appendix B](../../sources/c/cfr10-part50-appb-qa-criteria_nrc_2026.md) — US NRC. 10 — CFR Part 50 Appendix B — Quality Assurance Criteria for Nuclear Power Plants and Fuel Reprocessing Plants
- [21 CFR Part 11](../../sources/c/cfr21-part11-electronic-records_fda_2026.md) — US FDA. 21 — CFR Part 11 Electronic Records; Electronic Signatures
- [API Specification Q1](../../sources/a/api-spec-q1-oil-gas-qms_api_2023.md) — API Specification Q1, Specification for Quality Management System Requirements for Manufacturing Organizations for the Petroleum and Natural Gas Industry, 10th 
- [CAS 2020](../../sources/e/electronic-test-report-basic-information_cas_2020.md) — T/CAS XXXX—2020 电子检验检测报告基础信息规范 (征求意见稿) (English: Specification of basic information for electronic inspection and testing reports, public-comment draft)
- [ENAC 2022](../../sources/d/data-integrity-guide-g-enac-24_enac_2022.md) — G-ENAC-24 Guía para el aseguramiento de la integridad de datos, Rev. 4, marzo 2022, Serie 0 (English: Guide to assuring data integrity)
- [IAQG 2020](../../sources/a/as9102-forms_iaqg_2020.md) — 9102 Form 1 (Part Number Accountability), Form 2 (Product Accountability — Materials, Special Processes, and Functional Testing), Form 3 (Characteristic Accountability, …
- [ILAC 2020a](../../sources/i/ilac-p15-iso17020-application_ilac_2020.md) — ILAC-P15:05/2020 Application of ISO/IEC 17020:2012 for the Accreditation of Inspection Bodies
- [ISO/IEC 17020:2012](../../sources/i/iso-iec-17020_iso_2012.md) — ISO/IEC 17020:2012 — Conformity assessment — Requirements for the operation of various types of bodies performing inspection
- [Lee et al. 2016](../../sources/t/test-report-anti-forgery-architecture-defence_lee_2016.md) — 군수품 시험성적서 위·변조 방지 시스템 아키텍처에 대한 연구 (A study on test report information service architecture for preventing forgery and alteration in defense industry)
- [Minpromtorg 2020](../../sources/v/verification-procedure-certificate-content-order-2510_minpromtorg_2020.md) — Приказ от 31.07.2020 № 2510 «Об утверждении порядка проведения поверки средств измерений, требований к знаку поверки и содержанию свидетельства о поверке» (English: …
- [MOTIE 2025](../../sources/d/digital-test-report-distribution-utradehub_motie_2025.md) — 시험인증서도 디지털 유통 개시한다 — 디지털시험성적서 유통 업무협약식 개최 (English: Digital distribution of test certificates begins — MOU on distribution of digital test reports)
- [Nanjing University of Aeronautics and… 2018b](../../sources/i/inspection-process-control-procedure_nuaa_2018.md) — 检验过程控制程序 (English: Inspection process control procedure)
- [NMPA 2021](../../sources/m/medical-device-self-test-report-framework_nmpa_2021.md) — 医疗器械注册自检管理规定 (English: Provisions on self-testing for medical device registration), Announcement 2021 No. 126 of 2021-10-21; read copy: public-comment draft …
- [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md) — Digital Calibration Certificate in an industrial application
- [Physikalisch-Technische Bundesanstalt 2019](../../sources/d/dcc-xsd_ptb_2024.md) — DCC — Digital Calibration Certificate XML Schema Definition, version 3.3.0 (dcc.xsd), importing the D-SI schema (https://ptb.de/si/v2.2.1/SI_Format.xsd) and W3C XML …
- [Scognamiglio 2024](../../sources/t/test-report-requirements-findings_accredia_2024.md) — Rapporto di prova: requisiti e criticità (English: Test report: requirements and critical points)
- [VDA QMC 2026](../../sources/v/vda1-documented-information-retention_vda_2026.md) — VDA Band 1 — Dokumentierte Information und Aufbewahrung / Volume 1 — Documented Information and Retention
- [Yokoyama et al. 2024](../../sources/b/blockchain-quality-records-asphalt-plant_yokoyama_2024.md) — アスファルト混合所の品質管理のためのブロックチェーン技術を活用した情報システムのプロトタイプ開発と実証 (English: Prototype development and demonstration of an information system using blockchain technology for quality …
- [Úřad pro obrannou standardizaci 2021b](../../sources/a/aqap-2131-final-inspection-test-cos-051673_uos_2021.md) — ČOS 051673, 1. vydání, Změna 1: Požadavky NATO na ověřování kvality při výstupní kontrole a zkoušení (implements NATO AQAP-2131(C) NATO Quality Assurance Requirements …

## Built from

- [areas/P0-05/digest.md](../../../areas/P0-05/digest.md) — L2 "Electronic records and signatures"; language sweep "Record retention and data integrity", "Digital and tamper-evident reports"
- [overviews/P0.md](../../../overviews/P0.md) — § 3.8; § 4 block T09 ("Absorbed: P0-21") and the disposition of merged proposals (P0-21); § 5.2 (17020:2026 data clause)
- [AREAS.md](../../../AREAS.md) — proposed area P0-21 (integrity, data control and tamper evidence of records)

<!-- referenced-by:start -->
## Referenced by

- [Accreditation in the trust chain](../digital-quality-infrastructure/accreditation-in-the-trust-chain.md)
- [Archiving quality and measurement records](../reproducibility-and-archival/quality-and-measurement-record-archiving.md)
- [Digital certificates and reports as outputs](digital-certificates-and-reports.md)
- [Generating, validating and revising certificates](../digital-quality-infrastructure/certificate-generation-validation-and-revision.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: E](../../glossary/e.md)
- [Glossary: Q](../../glossary/q.md)
- [Glossary: R](../../glossary/r.md)
- [National report conventions](national-report-conventions.md)
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Record and document requirements by sector](sector-record-requirements.md)
- [Report and output formats](README.md)
- [Reports of laboratories and inspection bodies](laboratory-and-inspection-body-reports.md)
- [Reproducibility and archival](../reproducibility-and-archival/README.md)
- [Results data model and records](../../threads/results-and-records.md)
- [Signatures, seals and time stamps for quality documents](../digital-quality-infrastructure/signatures-seals-and-time-stamps.md)
<!-- referenced-by:end -->

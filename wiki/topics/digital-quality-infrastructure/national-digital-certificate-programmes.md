[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › National programmes

# National programmes for digital certificates

Digital certificates are developed mostly by [national metrology institutes](../../glossary/n.md#national-metrology-institute), calibration services and [accreditation](../../glossary/a.md#accreditation) bodies, each in its own national setting of laws, signature infrastructures and laboratory practice.
This page lists, country by country, what the research recorded about these programmes; the technical subjects are on the other pages of this folder.

## In brief

- Germany has the densest record: the [schema](../../glossary/s.md#schema), good-practice guides, a refType vocabulary, a digital accreditation symbol and a traceability-chain project.
- China's national institute has a three-layer architecture with separate schemas for calibration, test, verification and reference-material documents.
- Case studies and demonstrators came from the UK, Finland and elsewhere in Europe; the US contributed a reference-material pilot.
- Brazil signs XML certificates under its national PKI; Colombia, Mexico, Czechia, Italy and Türkiye report pilots, concepts or positions.
- Japanese articles of a 2023 special issue were read only from [metadata](../../glossary/m.md#metadata).
- Searches in Russian, Korean, French, Polish and Ukrainian found no new sources on digital certificates.

## Germany

- PTB publishes the certificate schema and the D-SI [DCC schema (PTB)](../../sources/d/dcc-xsd_ptb_2024.md) [D-SI guide](../../sources/d/dsi-guide_hutzschenreuter_2020.md); see [The digital calibration certificate: concept and structure](dcc-concept-and-structure.md).
- The German calibration service issues expert reports on [good-practice certificates](../../glossary/g.md#good-practice-certificate) and keeps the [refType](../../glossary/r.md#reftype) vocabulary [DKD-E 0-2](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md) [DKD refType vocabulary](../../sources/d/dkd-reftype-vocabulary-tematres_dkd_2026.md); see [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md).
- The accreditation body DAkkS offers a [digital accreditation symbol](../../glossary/d.md#digital-accreditation-symbol) in seal certificates [Deutsche Akkreditierungsstelle 2024](../../sources/d/digital-accreditation-symbol_dakks_2026.md); see [Accreditation in the trust chain](accreditation-in-the-trust-chain.md).
- A project ran one certificate from PTB through a calibration laboratory to industry [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md).
- The GEMIMEG-II project put the certificate at the centre of networked measurement systems; its status paper was blocked [Engel 2023](../../sources/g/gemimeg-ii-metrology-digital_engel_2023.md).
- A PTB project of the QI-Digital initiative built a [digital test report](../../glossary/d.md#digital-test-report) for additively made parts [Laquai & Krasniqi 2026](../../sources/d/digital-test-report-additive-parts-dcc_laquai_2026.md).
- PTB also develops the [digital certificate of conformity](../../glossary/d.md#digital-certificate-of-conformity), piloted in a QI-Digital hydrogen refuelling-station project [D-CoC (PTB)](../../sources/d/digital-certificate-of-conformity_ptb_2026.md).
- The materials institute BAM leads the [digital reference material document](../../glossary/d.md#digital-reference-material-document) [Prellwitz et al. 2025](../../sources/d/digital-reference-material-document_prellwitz_2025.md) and a process-monitoring demonstrator [Brunner et al. 2026](../../sources/a/automated-traceability-process-monitoring-dcc_brunner_2026.md).

## Other European case studies

- The UK's National Physical Laboratory ran a case study with a composites manufacturing centre [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md).
- A university and national-institute prototype tracks versions of certificates [Galpin et al. 2023](../../sources/d/dcc-modifications-tracking-viewing_galpin_2023.md).
- A consortium of a national institute, an instrument maker, a pharmaceutical user, a university and a software company built a two-link [traceability](../../glossary/t.md#traceability) chain [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md).
- In Finland, Aalto University and PTB built the smart-crane demonstrator [Mustapää et al. 2022](../../sources/s/secure-exchange-metrological-data-crane_mustapaa_2022.md) [Mustapää 2022](../../sources/m/metrology-digitalisation-iiot-thesis_mustapaa_2022.md).

## United States

- NIST piloted digital certificates of analysis for its Standard Reference Materials and found that they need their own schema [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md).
- NIST's papers on digital calibration reports were not searched.

## China

- NIM describes a three-layer architecture for "metrological digital certificates" built on the SI Digital Framework [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md):
  - an SI core ([SI Reference Point](../../glossary/s.md#si-reference-point), D-SI), a service layer and an application layer, plus security services;
  - the service layer holds terminology services (digital VIM and GUM ontologies), data services (digital [key comparison](../../glossary/k.md#key-comparison) database and CMCs, digital UTC) and certificate services;
  - each certificate type has its own schema: [calibration certificate](../../glossary/c.md#calibration-certificate), [test report](../../glossary/t.md#test-report), verification certificate and reference-material certificate;
  - design principles include "FAIR+T", with T for traceability, and the rule that every term, quantity and unit traces to the SI core;
  - stated difficulties: changing technology, meta-model versions that change with rules and new certificate types, and coordination among many parties.
- NIM and a South China centre store certificates on RFID tags [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md).
- A university and NIM built an [ontology](../../glossary/o.md#ontology) of measurement terms for certificates [Wang et al. 2024b](../../sources/d/dcc-measurement-terminology-ontology_wang_2024.md); see [Ontologies and semantic approaches for certificates](ontologies-for-certificates.md).

## Japan

Four articles of a 2023 special issue of the Japanese instrument and control society's journal were found; their PDFs could not be fetched, so only metadata and abstracts were read:

- an AIST overview of digital transformation in metrology, with remote calibration, [blockchain](../../glossary/b.md#blockchain) and [digital twins](../../glossary/d.md#digital-twin) as keywords [Takatsuji 2023](../../sources/m/metrology-dx-thinking_takatsuji_2023.md);
- an AIST account of the CIPM digital-SI work, covering quantities, units and scales [Hosaka 2023](../../sources/d/digital-si-representation-quantities-units_hosaka_2023.md);
- a PTB article on [digital calibration certificates](../../glossary/d.md#digital-calibration-certificate) and an easy-to-use program for them [Krah & Schönhals 2023](../../sources/d/dcc-in-metrology-sice_krah_2023.md);
- an AIST proposal of "independence availability": a data set should carry enough about itself, a "passport for measurement data", to be reused elsewhere [Fujimoto et al. 2023](../../sources/m/measurement-data-independence-availability_fujimoto_2023.md).
  - It includes the range over which the data validly apply, and is framed for materials informatics.

## Latin America

- Brazil: Inmetro moved certificates from paper to signed PDF during the pandemic and now produces XML certificates signed in XAdES under the national PKI [Saboia L. Souza 2025](../../sources/d/dcc-ontologies-ai-agents-inmetro_saboia_2025.md).
  - It plans an ontology of its certificate quantities and tests a language-model agent; two certificate types were ready.
- Colombia: the national institute builds a metrological information management system of R and Shiny web apps [Paredes et al. 2025](../../sources/m/metrological-information-management-system-r-shiny_paredes_2025.md).
  - The aim is to move from spreadsheets fed by hand from paper certificates to digital calibration and reference-material certificates.
- Mexico: a laboratory built a prototype for issuing about 6000 accredited calibration reports a year as signed electronic documents [Medrano Montoya & González de la Cruz 2022](../../sources/d/digitalizacion-certificados-calibracion_medrano_2022.md).
  - It is not a [machine-readable](../../glossary/m.md#machine-readable) format; it mentions that the national metrology centre CENAM was moving to digital reports in 2022.

## Europe beyond Germany

- Czechia: a pilot for the national standards and metrology office worked from the instrument owner's side with three accredited laboratories [ÚNMZ pilot (Korčák 2025)](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md).
  - Three instrument types were covered: a non-automatic balance, a micrometer and a pressure gauge.
  - Certificates were kept compatible with the German tool, including its calibration request and answer messages.
  - It proposes a national instrument identifier; see [Identifiers for instruments, artefacts and documents](identifiers-for-instruments-and-documents.md).
  - Consensus with the national metrology institute and accreditation body is still needed.
- Italy: the accreditation body ACCREDIA presented digital certificates and an [eAttestation](../../glossary/e.md#eattestation) with a digital accreditation mark [Manta 2024](../../sources/c/certificato-taratura-digitale_manta_2024.md).
  - An earlier ACCREDIA article and earlier slides found by search no longer opened.
- Türkiye: TÜBİTAK UME proposes sharing certificates and test reports on a consortium blockchain [Danacı & Aydemir 2024](../../sources/d/dcc-dtr-sharing-metrology-network_danaci_2024.md).
  - It was developing software that writes certificate XML in the PTB schema; blockchain testing had not started.
- Spain and Portugal: the research found no source from either country; the Spanish- and Portuguese-language sources come from Latin America.

## Korea, Russia and others

- Korean searches gave no new source on digital calibration certificates.
  - Korea distributes test reports of accredited bodies as signed electronic documents; see [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md).
- A Russian metrology journal site was unreachable; Russian, French, Polish and Ukrainian searches gave nothing new.

## Gaps and open questions

- The Japanese special-issue articles and the Russian journal were not read.
- Chinese and Colombian journal papers and two Inmetro documents on signing could not be read.
- No national programme names CT, CT [reference objects](../../glossary/r.md#reference-object) or dimensional [inspection reports](../../glossary/i.md#inspection-report).

## See also

- [National report conventions](../report-formats/national-report-conventions.md) — national rules for reports and certificates.
- [National adoptions and guidance on uncertainty and conformity](../uncertainty-and-conformity/national-uncertainty-and-conformity-guidance.md) — national guidance on uncertainty and conformity.
- [Accreditation of CT laboratories](../ct-standards-and-verification/accreditation-of-ct-laboratories.md) — accreditation of CT laboratories by country.

## Sources

- [Brunner et al. 2026](../../sources/a/automated-traceability-process-monitoring-dcc_brunner_2026.md) — Towards fully automated metrological traceability in process monitoring: a demonstrator approach highlighting the benefits of Digital Calibration Certificates (DCCs)
- [Danacı & Aydemir 2024](../../sources/d/dcc-dtr-sharing-metrology-network_danaci_2024.md) — Investigation of Digital Calibration Certificate - Digital Test Report Sharing in Metrology Network
- [Deutsche Akkreditierungsstelle 2024](../../sources/d/digital-accreditation-symbol_dakks_2026.md) — The digital accreditation symbol — Machine-readable and technically verifiable; and FAQ on the digital accreditation symbol
- [Deutscher Kalibrierdienst 2023](../../sources/d/dkd-reftype-vocabulary-tematres_dkd_2026.md) — Metrology Database — DKD refType vocabulary (TemaTres 3.6)
- [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md) — DIGITAL NIST: An examination of the obstacles and opportunities in the digital transformation of NIST's reference materials
- [Engel 2023](../../sources/g/gemimeg-ii-metrology-digital_engel_2023.md) — GEMIMEG-II — How metrology can go digital 
- [Fujimoto et al. 2023](../../sources/m/measurement-data-independence-availability_fujimoto_2023.md) — 計測データの効率的な活用を実現する独立可用性 [Independence availability of measurement data for effective use of measurement results]
- [Galpin et al. 2023](../../sources/d/dcc-modifications-tracking-viewing_galpin_2023.md) — Tracking and viewing modifications in digital calibration certificates
- [Hosaka 2023](../../sources/d/digital-si-representation-quantities-units_hosaka_2023.md) — 国際単位系に基づく量・単位のデジタル表現に向けて [Towards digital representations of the core metrological terms based on the SI]
- [Hutzschenreuter et al. 2020](../../sources/d/dsi-guide_hutzschenreuter_2020.md) — SmartCom Digital System of Units (D-SI) Guide for the use of the metadata-format used in metrology for the easy-to-use, safe, harmonised and unambiguous digital transfer …
- [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md) — Design and Implementation of Digital Calibration Certificate for RFID Tag Storage
- [Korčák 2025](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md) — Závěrečná zpráva k úkolu Programu rozvoje metrologie 2025: VII/9/25 Tvorba číselníků měřidel s jejich specifikacemi MPE a MPL pro DCC a jejich zpracování na straně …
- [Krah & Schönhals 2023](../../sources/d/dcc-in-metrology-sice_krah_2023.md) — Digital Calibration Certificates in Metrology
- [Krah et al. 2024](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md) — Common requirements for machine-readable certificates in the ISO 17000 series
- [Laquai & Krasniqi 2026](../../sources/d/digital-test-report-additive-parts-dcc_laquai_2026.md) — Entwicklung eines digitalen Prüfberichts für additiv gefertigte Bauteile
- [Manta 2024](../../sources/c/certificato-taratura-digitale_manta_2024.md) — Il Certificato di Taratura Digitale
- [Medrano Montoya & González de la Cruz 2022](../../sources/d/digitalizacion-certificados-calibracion_medrano_2022.md) — Digitalización de certificados de calibración en los laboratorios de metrología ante la norma NMX-EC-17025-IMNC-2018
- [Mustapää 2022](../../sources/m/metrology-digitalisation-iiot-thesis_mustapaa_2022.md) — Digitalisation of metrology for improving trustworthiness and management of measurement data in industrial IoT systems
- [Mustapää et al. 2022](../../sources/s/secure-exchange-metrological-data-crane_mustapaa_2022.md) — Secure Exchange of Digital Metrological Data in a Smart Overhead Crane
- [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md) — Digital Calibration Certificate in an industrial application
- [Paredes et al. 2025](../../sources/m/metrological-information-management-system-r-shiny_paredes_2025.md) — A proof of concept for a Metrological Information Management System (MIMS) based on Open-Source R-Shiny
- [Physikalisch-Technische Bundesanstalt 2019](../../sources/d/dcc-xsd_ptb_2024.md) — DCC — Digital Calibration Certificate XML Schema Definition, version 3.3.0 (dcc.xsd), importing the D-SI schema (https://ptb.de/si/v2.2.1/SI_Format.xsd) and W3C XML …
- [Physikalisch-Technische Bundesanstalt 2026](../../sources/d/digital-certificate-of-conformity_ptb_2026.md) — Digital Certificate of Conformity (D-CoC)
- [Prellwitz et al. 2025](../../sources/d/digital-reference-material-document_prellwitz_2025.md) — The Digital Reference Material Document: From Paper Certificates to Interoperable Data Objects in Digital Quality Infrastructure
- [Saboia L. Souza 2025](../../sources/d/dcc-ontologies-ai-agents-inmetro_saboia_2025.md) — DCC, Ontologias e Agentes de IA. Presentation slides, Inmetro (Dimci, Metrologia para Transformação Digital), August 2025
- [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md) — DCC Use Case: Vollständig digitale Rückführungskette vom nationalen Metrologieinstitut über Kalibrierlabor in die Industrie (DCC2Ind)
- [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md) — Case study on the generation and use of digital calibration certificates
- [Takatsuji 2023](../../sources/m/metrology-dx-thinking_takatsuji_2023.md) — 計測のDXについて考える [Thinking about the digital transformation of metrology]
- [Wang et al. 2024b](../../sources/d/dcc-measurement-terminology-ontology_wang_2024.md) — Design and Implementation of an Ontology for Measurement Terminology in Digital Calibration Certificates
- [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md) — The architecture of the metrological digital certificate system based on the SI Digital Framework

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topic 9 (national DCC programmes); L2 language-sweep additions; terminology; gaps after the language sweep; saturation note
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (national programmes)

<!-- referenced-by:start -->
## Referenced by

- [Digital quality infrastructure](README.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
<!-- referenced-by:end -->

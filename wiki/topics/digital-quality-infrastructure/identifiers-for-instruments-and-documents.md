[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › Identifiers for instruments, artefacts and documents

# Identifiers for instruments, artefacts and documents

A digital chain from a part to its inspection result, and from the result to the instruments and certificates behind it, holds only if every object in it has an identifier that stays the same and can be resolved.
This page gathers the identifiers the research recorded for certificates, physical objects, instruments, units and issuers, and the carriers that attach them to things.

## In brief

- A laboratory's certificate number is not globally unique, so one guide recommends a random [UUID](../../glossary/u.md#uuid) beside it.
- The [identification link](../../glossary/i.md#identification-link) standard makes a physical object's identifier also a web link to its digital information.
- The [asset administration shell](../../glossary/a.md#asset-administration-shell) carries a global asset identifier and specific identifiers such as serial numbers.
- Passport identifiers work at three levels: model, batch and single item.
- A Czech proposal gives measuring instruments an open national identifier with a [check character](../../glossary/c.md#check-character), carried in a DataMatrix code.
- A research-data group defined [persistent identifiers for instrument instances](../../glossary/p.md#pidinst).
- Units, constants and [quantity kinds](../../glossary/q.md#quantity-kind) get web addresses as identifiers; [decentralised identifiers](../../glossary/d.md#decentralised-identifier) need no central registry.

## Identifiers of certificates

- The pressure guide recommends a random UUID in 8-4-4-4-12 form as the certificate's [unique identifier](../../glossary/u.md#unique-identifier) [DKD-E 6-1](../../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md).
  - It adds tagged identifications for the certificate identifier, the certificate number required by ISO/IEC 17025 and the order number.
- The common administrative core has a certificate number, an optional revision number and the number of the first certificate issued [DKD-E 0-2](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md).
- A revision database stores identifier, certificate number, issue date and a [hash](../../glossary/h.md#hash) of the order number for each certificate [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md).
- China's national institute gives certificates DOIs and runs an identifier-management service [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md).
- The certificate's item data can hold identifiers issued by the customer, which a receiver used to find the asset record [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md).

## Identifiers of physical objects

- IEC 61406-1 sets minimum requirements for a globally unique identifier of a physical object that is at the same time a link to its digital information [IEC 61406-1](../../sources/i/iec-61406-1-identification-link_iec_2022.md).
  - The string has the format of a URL and is attached machine-readably as a 2D symbol or an NFC tag.
  - It applies to objects supplied as individual units by a manufacturer with a unique identity; it does not regulate nameplate content.
  - Only the scope was seen; the standard is paywalled. A second part for types, lots and batches exists but was not searched.
- The asset administration shell carries a [global asset identifier](../../glossary/g.md#global-asset-identifier) in the identification-link format, and specific identifiers such as serial and part numbers [AAS metamodel (IDTA-01001)](../../sources/a/aas-metamodel-idta-01001_idta_2026.md).
  - Shells, [submodels](../../glossary/s.md#submodel) and concept descriptions are identified by web addresses, registration data identifiers or UUIDs.
- The European passport identifier standard covers products, economic operators and facilities [EN 18219](../../sources/e/en-18219-dpp-unique-identifiers_cen_2026.md):
  - product identifiers at three levels: model, batch and individual item;
  - schemes with issuing agencies, self-issuing systems or both.
- The passport-metadata submodel maps the product identifier to the global asset identifier and the granularity to type, batch or instance [IDTA 02099-1](../../sources/i/idta-02099-1-digital-product-passport_idta_2026.md).
- STEP and QIF keep persistent UUIDs on the product, each characteristic and each feature, from design to results; see [Linking the definition to inspection data](../cad-and-pmi-inputs/definition-to-inspection-links.md) [CAx Implementor Forum and Digital Metrology… 2026](../../sources/r/rp-cross-domain-exchange-downstream_caxif_2026.md).

## Identifiers of measuring instruments

- A research-data working group defined persistent, resolvable identifiers for instrument instances [Stocker et al. 2020](../../sources/p/persistent-identification-instruments_stocker_2020.md):
  - from 10 use cases it collected 43 [metadata](../../glossary/m.md#metadata) properties; common ones are identifier, name, description, type, owner, manufacturer and date;
  - its [schema](../../glossary/s.md#schema) adds model, related identifiers, alternate identifiers such as the serial number, and measured variables;
  - it was prototyped on DOIs and on Handles; DOI metadata lacked an "instrument" type and a "was used in" relation;
  - calibration and configuration metadata are outside the core schema.
- A Czech pilot proposes an open national identifier for measuring instruments, assigned to existing instruments rather than by makers [ÚNMZ pilot (Korčák 2025)](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md):
  - G for gauge (R reserved for certified reference materials), a two-letter country code, a marking-version letter and 8 hexadecimal digits;
  - a check character by ISO/IEC 7064 MOD 37,36, for example GCZA123456783;
  - carried in a DataMatrix code, with a central registration authority, a request process and access control.
- A Turkish paper notes that instruments are often already identified by barcode or DataMatrix [Danacı & Aydemir 2024](../../sources/d/dcc-dtr-sharing-metrology-network_danaci_2024.md).
- The crane demonstrator's records name the source device and the measured object [Mustapää et al. 2022](../../sources/s/secure-exchange-metrological-data-crane_mustapaa_2022.md).

## Identifiers of units, quantities and issuers

- Every unit, prefix, constant and decision in the [SI Reference Point](../../glossary/s.md#si-reference-point) has a resolvable web address used as a [persistent identifier](../../glossary/p.md#persistent-identifier) [SI Reference Point (BIPM)](../../sources/s/si-reference-point_bipm_2026.md).
- The metrology-information-layer proposal gives each quantity kind an identifier that can be a lightweight persistent identifier, such as a DOI-structured registry entry [Kuster 2023](../../sources/m/metrology-information-layer_kuster_2023.md).
- Colombia's national institute plans to link outputs to SI Reference Point identifiers for units and for the capabilities behind each service [Paredes et al. 2025](../../sources/m/metrological-information-management-system-r-shiny_paredes_2025.md).
- A decentralised identifier resolves to a document with the controller's keys and service endpoints, without a central registry [DID Core (W3C)](../../sources/d/decentralized-identifiers-did-core_w3c_2022.md).
  - [Resolution](../../glossary/r.md#resolution) returns version metadata, so earlier versions can be retrieved.
- The German [accreditation](../../glossary/a.md#accreditation) number is encoded in a fixed pattern in the seal certificate; see [Accreditation in the trust chain](accreditation-in-the-trust-chain.md) [DAkkS TSPS](../../sources/d/dakks-trust-service-practice-statement_dakks_2026.md).
- Identifiers for software source code are on [Archiving and identifying source code](../reproducibility-and-archival/software-source-archival.md) [SWHID.org 2025](../../sources/s/swhid-specification-v12_swhid_2025.md).

## Carriers

- The passport standards landscape lists [data carriers](../../glossary/d.md#data-carrier) (2D codes, RFID, print quality) and the link from product to digital representation among its needs [DPP standards landscape (StandICT.eu 2023)](../../sources/d/dpp-standards-landscape_walshe_2023.md).
- A Chinese group stores a reduced certificate on a group of 13.56 MHz RFID tags on the instrument [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md); see [Generating, validating and revising certificates](certificate-generation-validation-and-revision.md).

## Gaps and open questions

- GS1 Digital Link, ISO/IEC 15459 and the second part of IEC 61406 were not searched; GS1 was skipped until its IP terms are checked.
- No source gives identifiers to CT [reference objects](../../glossary/r.md#reference-object), CT systems or CT data sets.
- How an identifier on a scanned part would link to its CT result and the certificates behind it is not described in the record.

## See also

- [Linking the definition to inspection data](../cad-and-pmi-inputs/definition-to-inspection-links.md) — identifiers from design to inspection results.
- [Asset administration shell and digital product passports](asset-administration-shell-and-product-passports.md) — the shells and passports these identifiers point into.
- [FAIR principles for data, software and measurements](../reproducibility-and-archival/fair-for-data-and-software.md) — persistent identifiers in FAIR data practice.
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — identifiers in the provenance of result records.

## Sources

- [Bernien et al. 2026](../../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md) — Anleitung zur Nutzung des DCC Schemas für die Erstellung eines digitalen Kalibrierscheins für Druck- und Vakuummessgeräte
- [BIPM / CIPM Forum on Metrology and… 2024](../../sources/s/si-reference-point_bipm_2026.md) — SI Reference Point, version 1.0.0 (first stable release announced 2026-06-18): knowledge graphs (TTL) of the SI Brochure, documentation and web services
- [CAx Implementor Forum and Digital Metrology… 2026](../../sources/r/rp-cross-domain-exchange-downstream_caxif_2026.md) — Recommended Practices for Cross-Domain Exchange for Downstream Uses
- [Danacı & Aydemir 2024](../../sources/d/dcc-dtr-sharing-metrology-network_danaci_2024.md) — Investigation of Digital Calibration Certificate - Digital Test Report Sharing in Metrology Network
- [EN 18219:2026](../../sources/e/en-18219-dpp-unique-identifiers_cen_2026.md) — EN 18219:2026 — Digital product passport — Unique identifiers
- [Gayko et al. 2023](../../sources/d/dpp-standards-landscape_walshe_2023.md) — Report of TWG Digital Product Passport: Landscape of Digital Product Passport Standards, V1.0
- [IEC 61406-1:2022](../../sources/i/iec-61406-1-identification-link_iec_2022.md) — IEC 61406-1:2022 — Identification Link — Part 1: General requirements
- [Industrial Digital Twin Association 2025a](../../sources/a/aas-metamodel-idta-01001_idta_2026.md) — Specification of the Asset Administration Shell — Part 1: Metamodel, IDTA-01001, version 3.2 (Antora source in repository admin-shell-io/aas-specs-metamodel, commit …
- [Industrial Digital Twin Association 2026b](../../sources/i/idta-02099-1-digital-product-passport_idta_2026.md) — IDTA 02099-1 Digital Product Passport — Part 1: Metadata, version 1.0.1 (2026-07-08; 1.0 released 2026-05-28)
- [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md) — Design and Implementation of Digital Calibration Certificate for RFID Tag Storage
- [Korčák 2025](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md) — Závěrečná zpráva k úkolu Programu rozvoje metrologie 2025: VII/9/25 Tvorba číselníků měřidel s jejich specifikacemi MPE a MPL pro DCC a jejich zpracování na straně …
- [Krah et al. 2024](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md) — Common requirements for machine-readable certificates in the ISO 17000 series
- [Kuch et al. 2026](../../sources/d/dakks-trust-service-practice-statement_dakks_2026.md) — Trust Service Practice Statement (TSPS) of DAkkS — Policy for attribute confirmations in seal certificates entailing the digital accreditation symbol
- [Kuster 2023](../../sources/m/metrology-information-layer_kuster_2023.md) — Toward a metrology-information layer for digital systems
- [Mustapää et al. 2022](../../sources/s/secure-exchange-metrological-data-crane_mustapaa_2022.md) — Secure Exchange of Digital Metrological Data in a Smart Overhead Crane
- [Paredes et al. 2025](../../sources/m/metrological-information-management-system-r-shiny_paredes_2025.md) — A proof of concept for a Metrological Information Management System (MIMS) based on Open-Source R-Shiny
- [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md) — DCC Use Case: Vollständig digitale Rückführungskette vom nationalen Metrologieinstitut über Kalibrierlabor in die Industrie (DCC2Ind)
- [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md) — Case study on the generation and use of digital calibration certificates
- [Sporny et al. 2022](../../sources/d/decentralized-identifiers-did-core_w3c_2022.md) — Decentralized Identifiers (DIDs) v1.0: Core architecture, data model, and representations
- [Stocker et al. 2020](../../sources/p/persistent-identification-instruments_stocker_2020.md) — Persistent Identification of Instruments
- [SWHID.org 2025](../../sources/s/swhid-specification-v12_swhid_2025.md) — SoftWare Hash IDentifier (SWHID) Specification, version 1.2 (Publicly Available Specification used as the starting point of ISO/IEC 18670:2025)
- [Xiong et al. 2025](../../sources/m/metrological-digital-certificate-architecture_xiong_2025.md) — The architecture of the metrological digital certificate system based on the SI Digital Framework

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topic 7 (persistent identifiers); L2 "Persistent identifiers"; language-sweep additions (identifiers); gap list
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (persistent identifiers); § 3.8

<!-- referenced-by:start -->
## Referenced by

- [Archiving and identifying source code](../reproducibility-and-archival/software-source-archival.md)
- [Asset administration shell and digital product passports](asset-administration-shell-and-product-passports.md)
- [Digital quality infrastructure](README.md)
- [Formats for result records](../../stages/result-record-formats.md)
- [Generating, validating and revising certificates](certificate-generation-validation-and-revision.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: P](../../glossary/p.md)
- [Linking the definition to inspection data](../cad-and-pmi-inputs/definition-to-inspection-links.md)
- [National programmes for digital certificates](national-digital-certificate-programmes.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [The digital calibration certificate: concept and structure](dcc-concept-and-structure.md)
<!-- referenced-by:end -->

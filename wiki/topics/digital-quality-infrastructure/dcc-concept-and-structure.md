[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › The digital calibration certificate

# The digital calibration certificate: concept and structure

A [digital calibration certificate](../../glossary/d.md#digital-calibration-certificate) (DCC) is a [calibration certificate](../../glossary/c.md#calibration-certificate) written as a structured file, so that software can read the results, units and uncertainties without a person retyping them.
This page describes the idea behind it, the parts the file is built from and the tools the research recorded; the schema's own fields are listed on [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md).

## In brief

- The DCC was conceived in 2019 as a certificate covering every reporting item of ISO/IEC 17025, in four layers.
- The layers are [administrative data](../../glossary/a.md#administrative-data), measurement results, free comments and an optional human-readable document.
- Results follow the [D-SI](../../glossary/d.md#d-si) rules for value, unit and [uncertainty](../../glossary/u.md#uncertainty); the rest of the file may hold extra information.
- The published form is an [XML](../../glossary/x.md#xml) [schema](../../glossary/s.md#schema) with an optional [XML signature](../../glossary/d.md#digital-signature); the concept itself is not tied to XML.
- Which administrative fields are mandatory is fixed by the schema; a German expert report harmonises a core for all certificate types.
- The general schema leaves much open, so communities agree restricted "good practice" forms; see [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md).

## The founding concept

A project note from 2019 set out the structure [Wiedenhöfer et al. 2019](../../sources/d/dcc-universal-structure_wiedenhoefer_2019.md):

- A certificate should cover every item that ISO/IEC 17025 requires in a calibration report.
- It has four layers, later called rings:
  - administrative data, which is mandatory: the software that made it, core data such as language and dates, the calibrated items, the laboratory, responsible persons, the customer and statements;
  - calibration results, split into a regulated part that follows the D-SI rules and an unregulated part for extra information;
  - individual information: comments, tables and graphics in any format;
  - an optional attachment with a human-viewable file, such as a PDF, that machines are not expected to read.
- It names framework conditions: long-term readability, integrity and [authenticity](../../glossary/a.md#authenticity), a stable format, electronic signatures and cross-border recognition.
  - Further conditions: privacy, interoperability, verification and [validation](../../glossary/v.md#validation), and withdrawal of certificates.
- The concept is stated to be independent of programming language and of the choice between XML and [JSON](../../glossary/j.md#json).
- The note is a concept only; it gives no schema details.

## The schema as published

- The schema is published by PTB as an XML Schema Definition that imports the D-SI schema and the W3C signature schema [DCC schema (PTB)](../../sources/d/dcc-xsd_ptb_2024.md).
  - The code is recorded as [DCC XSD](../../software/dcc-xsd.md) (LGPL-3.0); the field-by-field content is on [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md).
- Sources in the record work with several schema versions:
  - 3.0.0-rc.2 in a crane demonstrator [Mustapää et al. 2022](../../sources/s/secure-exchange-metrological-data-crane_mustapaa_2022.md);
  - 3.1.2 in an NMI case study and a versioning prototype [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md) [Galpin et al. 2023](../../sources/d/dcc-modifications-tracking-viewing_galpin_2023.md);
  - 3.2.1 for certificates stored on RFID tags [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md);
  - 3.3.0 for [gauge blocks](../../glossary/g.md#gauge-block) and at Brazil's national institute [DKD-E 4-3](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md) [Saboia L. Souza 2025](../../sources/d/dcc-ontologies-ai-agents-inmetro_saboia_2025.md);
  - 3.4.0-rc.2 for standard resistors [DKD-E 1-1](../../sources/d/dcc-standard-resistors-dkd-e-1-1_schuur_2026.md).
- A versioning prototype kept working across a schema version change; the change also revealed a missing compulsory element in its test certificate [Galpin et al. 2023](../../sources/d/dcc-modifications-tracking-viewing_galpin_2023.md).

## Administrative data

- An NMI case study lists the mandatory children of the administrative part: the generating software, core data, items, calibration laboratory, responsible persons and customer [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md).
  - Statements are optional at that level.
- Core data hold the country code, the languages used and required, a [unique identifier](../../glossary/u.md#unique-identifier), begin and end dates of the calibration and its location.
  - Optional core data: further identifications, the receipt date and a reference to a previous report.
- Items can carry identifiers issued by the customer; the same study used them to find the asset record on the user's side.
- A German expert report fixes the fields that every [machine-readable](../../glossary/m.md#machine-readable) certificate of the ISO/IEC 17000 family must treat alike [DKD-E 0-2](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md):
  - type of certificate, certificate number, name and address of the issuer and date of issue, each marked "shall" (cardinality 1);
  - revision number and number of the first certificate issued, each marked "should" (cardinality 0..1).
  - The same core is meant for calibration and [test reports](../../glossary/t.md#test-report), reference-material certificates, proficiency-test reports and product certificates.
- Begin and end performance dates are mandatory in the temperature guide [DKD-E 5-3](../../sources/d/dcc-temperature-humidity-dkd-e-5-3_bunger_2026.md).
- A pressure guide recommends a random [UUID](../../glossary/u.md#uuid) as the unique identifier, because a laboratory's certificate number is not globally unique [DKD-E 6-1](../../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md).
  More on identifiers is on [Identifiers for instruments, artefacts and documents](identifiers-for-instruments-and-documents.md).

## Measurement results

- A result block in the pressure guide holds results, [influence conditions](../../glossary/i.md#influence-quantity), the calibration medium, methods used, measurement [metadata](../../glossary/m.md#metadata) and [conformity](../../glossary/c.md#conformity) [DKD-E 6-1](../../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md).
- That guide asks each result to carry its own methods, software and equipment, so it stays complete when read alone, and accepts the duplication.
- Results in the gauge-block guide are D-SI real values in metres with an [expanded uncertainty](../../glossary/s.md#standard-uncertainty), [coverage factor](../../glossary/c.md#coverage-factor) and coverage probability [DKD-E 4-3](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md).
- Reference standards and their own certificates are listed as measuring equipment, which writes the [traceability chain](../../glossary/c.md#calibration-hierarchy) into the file.
- How the D-SI writes numbers and units is on [The digital SI: values, units and uncertainty for machines](digital-si-and-units.md); how meaning is attached to each value is on [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md).

## The human-readable part

- The concept keeps a [human-readable form](../../glossary/h.md#human-readable-form), such as a PDF, as an optional attachment beside the machine-readable data [Wiedenhöfer et al. 2019](../../sources/d/dcc-universal-structure_wiedenhoefer_2019.md).
- The NMI case study left the optional comment and the encoded human-readable document out of scope [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md).
- A reduced profile for RFID tags drops the comment, the document and the signature, and still validates against the schema [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md).
  - A good-practice humidity certificate with an embedded PDF stayed about 1.5 MB after compression.
- NIST found that human-readable versions are still needed for its digital reference-material certificates [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md).
- One recorded approach embeds the XML in an archival PDF/A-3 file; the paper was blocked and not read [Boschung et al. 2021](../../sources/p/pdfa3-dcc_boschung_2021.md).
- A PTB article in a Japanese journal points to work on a human-readable form of the DCC; only its abstract and references were seen [Krah & Schönhals 2023](../../sources/d/dcc-in-metrology-sice_krah_2023.md).

## Tools and project overviews

- The [GEMIMEG tool](../../software/gemimeg-tool.md) is a graphical tool for creating and reading DCCs, recorded under EUPL-1.2; the web application it wraps is not in the public repository.
- The PTB article in the Japanese journal describes an easy-to-use program for writing and reading DCCs, by its abstract [Krah & Schönhals 2023](../../sources/d/dcc-in-metrology-sice_krah_2023.md).
- A status paper of the German GEMIMEG-II project, with the DCC at its centre, was blocked and not read [Engel 2023](../../sources/g/gemimeg-ii-metrology-digital_engel_2023.md).
- An overview of the DCC for an end-to-end digital [quality infrastructure](../../glossary/q.md#quality-infrastructure) was also blocked [Hackel et al. 2023](../../sources/d/dcc-end-to-end-quality-infrastructure_hackel_2023.md).
- How certificates are generated, validated and revised is on [Generating, validating and revising certificates](certificate-generation-validation-and-revision.md).

## Gaps and open questions

- The concept names withdrawal of certificates, but the schema has no means to mark a certificate as superseded; see [Accreditation in the trust chain](accreditation-in-the-trust-chain.md).
- Whether the human-readable attachment and the machine-readable data agree is not checked by any source read.
- The research found no DCC for a CT system, a CT [reference object](../../glossary/r.md#reference-object) or a CT result.
- The project overviews (Hackel 2023, Engel 2023) and the PDF/A-3 container paper were not read.

## See also

- [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md) — the schema's fields and industrial trials, as an output format.
- [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md) — the restricted forms and shared tags built on this structure.
- [The digital SI: values, units and uncertainty for machines](digital-si-and-units.md) — how values, units and uncertainties are written.
- [Formats for result records](../../stages/result-record-formats.md) — the certificate among the carriers of a CT result record.
- [Traceability and the calibration hierarchy](../uncertainty-and-conformity/traceability-and-calibration-hierarchy.md) — the chain of calibrations a certificate documents.

## Sources

- [Bartl et al. 2024](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md) — Instructions on how to use the DCC schema to create a digital calibration certificate for gauge blocks
- [Bernien et al. 2026](../../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md) — Anleitung zur Nutzung des DCC Schemas für die Erstellung eines digitalen Kalibrierscheins für Druck- und Vakuummessgeräte
- [Boschung et al. 2021](../../sources/p/pdfa3-dcc_boschung_2021.md) — PDF/A-3 solution for digital calibration certificates
- [Bünger et al. 2026](../../sources/d/dcc-temperature-humidity-dkd-e-5-3_bunger_2026.md) — Anleitung zur Nutzung des DCC-Schemas für die Erstellung eines digitalen Kalibrierscheins für Temperatur- und Feuchtemessgrößen
- [DCC XSD](../../software/dcc-xsd.md)
- [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md) — DIGITAL NIST: An examination of the obstacles and opportunities in the digital transformation of NIST's reference materials
- [Engel 2023](../../sources/g/gemimeg-ii-metrology-digital_engel_2023.md) — GEMIMEG-II — How metrology can go digital 
- [Galpin et al. 2023](../../sources/d/dcc-modifications-tracking-viewing_galpin_2023.md) — Tracking and viewing modifications in digital calibration certificates
- [GEMIMEG tool](../../software/gemimeg-tool.md)
- [Hackel et al. 2023](../../sources/d/dcc-end-to-end-quality-infrastructure_hackel_2023.md) — The Digital Calibration Certificate (DCC) for an End-to-End Digital Quality Infrastructure for Industry 4.0
- [Kan et al. 2024](../../sources/d/dcc-rfid-tag-storage_kan_2024.md) — Design and Implementation of Digital Calibration Certificate for RFID Tag Storage
- [Krah & Schönhals 2023](../../sources/d/dcc-in-metrology-sice_krah_2023.md) — Digital Calibration Certificates in Metrology
- [Krah et al. 2024](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md) — Common requirements for machine-readable certificates in the ISO 17000 series
- [Mustapää et al. 2022](../../sources/s/secure-exchange-metrological-data-crane_mustapaa_2022.md) — Secure Exchange of Digital Metrological Data in a Smart Overhead Crane
- [Physikalisch-Technische Bundesanstalt 2019](../../sources/d/dcc-xsd_ptb_2024.md) — DCC — Digital Calibration Certificate XML Schema Definition, version 3.3.0 (dcc.xsd), importing the D-SI schema (https://ptb.de/si/v2.2.1/SI_Format.xsd) and W3C XML …
- [Saboia L. Souza 2025](../../sources/d/dcc-ontologies-ai-agents-inmetro_saboia_2025.md) — DCC, Ontologias e Agentes de IA. Presentation slides, Inmetro (Dimci, Metrologia para Transformação Digital), August 2025
- [Schüür et al. 2026](../../sources/d/dcc-standard-resistors-dkd-e-1-1_schuur_2026.md) — Anleitung zur Nutzung des DCC-Schemas für die Erstellung eines digitalen Kalibrierscheins für Normalwiderstände
- [Smith et al. 2024](../../sources/d/dcc-generation-use-case-study_smith_2024.md) — Case study on the generation and use of digital calibration certificates
- [Wiedenhöfer et al. 2019](../../sources/d/dcc-universal-structure_wiedenhoefer_2019.md) — Document describing a universal and flexible structure for digital calibration certificates (DCC)

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topic 1 (DCC structure and practice); L2 "DCC concept and structure", "DCC practice and case studies"; gap list
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (DCC concept and practice)

<!-- referenced-by:start -->
## Referenced by

- [Digital quality infrastructure](README.md)
- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Formats for result records](../../stages/result-record-formats.md)
- [Generating, validating and revising certificates](certificate-generation-validation-and-revision.md)
- [Glossary: A](../../glossary/a.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: H](../../glossary/h.md)
- [Good-practice certificates and the refType vocabulary](good-practice-certificates-and-reftypes.md)
- [National programmes for digital certificates](national-digital-certificate-programmes.md)
- [Topics](../README.md)
- [Traceability and the calibration hierarchy](../uncertainty-and-conformity/traceability-and-calibration-hierarchy.md)
<!-- referenced-by:end -->

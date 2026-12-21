[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › Good-practice certificates and refTypes

# Good-practice certificates and the refType vocabulary

The general certificate [schema](../../glossary/s.md#schema) allows the same calibration to be written in many ways, so software from one laboratory may not understand a certificate from another.
German expert reports therefore fix a restricted "good practice" form for each kind of calibration, and tag each value with a term from a shared vocabulary, the [refType](../../glossary/r.md#reftype).

## In brief

- A first expert report harmonises the administrative core of all [machine-readable](../../glossary/m.md#machine-readable) certificates of the ISO/IEC 17000 family.
- [Good-practice certificates](../../glossary/g.md#good-practice-certificate) exist for [gauge blocks](../../glossary/g.md#gauge-block), standard resistors, temperature and humidity, and pressure and vacuum.
- Meaning is carried by refType attributes from a live [controlled vocabulary](../../glossary/c.md#controlled-vocabulary) of 459 terms; id and refId attributes link parts of the file.
- The length part of the vocabulary covers gauge blocks only: no terms for form, position, coordinate or CT [measurands](../../glossary/m.md#measurand) were found.
- Two papers on dimensional certificates for coordinate metrology and a CMM [hole plate](../../glossary/h.md#hole-plate) were blocked and not read.
- A general-conventions report that all later reports cite was not found and is probably unpublished.

## Why a restricted form is needed

- The gauge-block report argues that the general schema is too free for machine interpretation [DKD-E 4-3](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md).
  - Each measurement community must agree a restricted structure and shared semantic tags.
- In an industrial trial, two certificates valid against the schema still failed automated import because their structures differed [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md); see [Digital certificates and reports as outputs](../report-formats/digital-certificates-and-reports.md).
- A Czech pilot found that accredited certificates for the same instrument type differ in the number and spread of points and in the parameters evaluated [ÚNMZ pilot (Korčák 2025)](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md).

## A common administrative core

- The first report of the German calibration service's series fixes [administrative data](../../glossary/a.md#administrative-data) shared by all certificate types of the ISO/IEC 17000 family [DKD-E 0-2](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md).
  - It covers calibration and [test reports](../../glossary/t.md#test-report), reference-material certificates, proficiency-test reports, product-certification certificates and EU-type examination certificates.
  - For each term it gives a description, the clauses in each standard, and a cardinality: 1 for "shall", 0..1 for "should".
- The results part is not harmonised there, because the standards differ more in meaning.
- The report notes that refTypes do not yet exist for the other certificate types.
- An [asset administration shell](../../glossary/a.md#asset-administration-shell) [submodel](../../glossary/s.md#submodel) reuses the same core idea for quality documents [IDTA 02065-1](../../sources/i/idta-02065-digital-quality-documents_idta_2026.md); see [Asset administration shell and digital product passports](asset-administration-shell-and-product-passports.md).
- A report on general conventions, including [conformity](../../glossary/c.md#conformity) statements, is cited by all 2026 reports but was not found.

## refType, id and refId

- refType attributes carry shared meaning; id and refId attributes create links that the XML tree cannot [express](../../glossary/e.md#express) [DKD-E 4-3](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md).
  - Results point to the calibrated item: a single gauge block, or a set through sub-items.
  - Results point to statements, such as "traceable to the SI" or "within the laboratory's [CMC](../../glossary/c.md#calibration-and-measurement-capability)", through [metadata](../../glossary/m.md#metadata) that are true or false.
- The resistor report restates the roles: id and refId make internal links only, with no harmonised names; refTypes carry shared semantics [DKD-E 1-1](../../sources/d/dcc-standard-resistors-dkd-e-1-1_schuur_2026.md).
  - One element may carry several refTypes, separated by spaces.
  - Reading rule "local before global": a statement attached to one result overrides a certificate-wide one.
  - Namespaces used are declared in the file and linked to the vocabulary.

## The vocabulary

The shared vocabulary is kept by the German calibration service in a thesaurus tool with a web service and a [SPARQL](../../glossary/s.md#sparql) endpoint [DKD refType vocabulary](../../sources/d/dkd-reftype-vocabulary-tematres_dkd_2026.md):

- It held 459 terms when read; it is live, changed on the day it was read, and not versioned in the service output.
- Three top terms: refType namespaces; a measurand taxonomy (so far electromagnetic quantities and a template); and 36 usage rules.
  - A usage rule states where a refType may appear, for example in a measurement result, a decision-rule statement or an influence condition.
- Namespaces include basic, math, length, mass, pressure, temperature, humidity, force, torque, flow, pH and others.
- The basic namespace (52 terms) includes conformity terms, [traceability](../../glossary/t.md#traceability) and scope flags, and identifiers such as certificate, serial and order number.
  - The conformity terms are on [Machine-readable statements of conformity](machine-readable-conformity-statements.md).
- The length namespace (19 terms) covers gauge blocks only: central length, deviation from nominal length, upper and lower deviation, accuracy class, wringability and similar.

## Guides by field

### Gauge blocks

The first dimensional guide builds on schema 3.3.0 and D-SI 2.2.1 [DKD-E 4-3](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md):

- Results are [D-SI](../../glossary/d.md#d-si) values in metres with expanded [uncertainty](../../glossary/u.md#uncertainty), [coverage factor](../../glossary/c.md#coverage-factor) and a coverage probability of about 95 % (k = 2).
- The accuracy class of ISO 3650 is a character list with a pass or fail element and the governing standard; the class of a set is a separate result.
- Methods refer to the guideline VDI/VDE/DGQ 2618-3.1.
- Reference standards and their own certificates are listed under measuring equipment.
- Influence conditions record the minimum and maximum ambient temperature, or the object temperature.
- Some refTypes were not yet released when the report appeared, and material names were not yet standardised.
- A supplement with an example file exists.

### Standard resistors

- The guide uses schema 3.4.0-rc.2 for a 100 Ω resistor measured with a comparator at 10 mA [DKD-E 1-1](../../sources/d/dcc-standard-resistors-dkd-e-1-1_schuur_2026.md).
- New in that version: a measurands element names the quantity by a dot-separated [measurand taxonomy](../../glossary/m.md#measurand-taxonomy) path, such as Electromagnetic.Impedance.DC.Resistance.
  - This lets multifunction instruments be mapped by function, mode and range.
- Even a single value is wrapped in a list, as an anchor for measurands and influence conditions.

### Temperature and humidity

The guide covers resistance thermometers, thermocouples and humidity instruments [DKD-E 5-3](../../sources/d/dcc-temperature-humidity-dkd-e-5-3_bunger_2026.md):

- A unit alone does not identify a quantity when several scales share it, so a refType names the scale (ITS-90, PLTS-2000 or thermodynamic temperature).
  - The aim is that values stay machine-interpretable after a future scale; the humidity definition must be named in the same way.
- Each value may carry a machine-readable [time stamp](../../glossary/t.md#time-stamp); revision 1 adds a way to state the order of measurements without time stamps.
- [Interpolation](../../glossary/i.md#interpolation) functions and their coefficients have no machine-interpretable form yet.
- A project that ran one humidity certificate from PTB through a laboratory to industry built its template on this guide [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md).
  - Harmonisation through the committees took longer than planned, and the PTB certificate was issued about three months late.

### Pressure and vacuum

- The guide walks through administrative data and results, and recommends a random [UUID](../../glossary/u.md#uuid) as the certificate identifier [DKD-E 6-1](../../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md).
- It tags identifications with refTypes for certificate identifier, certificate number (per ISO/IEC 17025 7.8.2.1) and order number.
- Each result carries its own methods, software and equipment.
- Its detailed conformity block is described on [Machine-readable statements of conformity](machine-readable-conformity-statements.md).

## Dimensional certificates beyond gauge blocks

- A PTB paper on DCC content for coordinate-metrology calibrations (CMMs and dimensional artefacts) was blocked and not read [Janzen & Heißelmann 2024](../../sources/d/dcc-coordinate-metrology_janzen_2024.md).
- A paper on a calibrated hole plate, used to parameterise CMM errors and archived in DCC format, was blocked and not read [Lin & Hsieh 2023](../../sources/c/cmm-hole-plate-dcc_lin_2023.md).
  - Hole plates are also used as CT [reference objects](../../glossary/r.md#reference-object); see [Hole plates, calotte standards and step gauges](../reference-objects/hole-plates-and-step-gauges.md).
- The BIPM unit [knowledge graphs](../../glossary/k.md#knowledge-graph) classify calibration services of the length field, including CMMs, CMM artefacts, form and complex geometry [SI Reference Point (BIPM)](../../sources/s/si-reference-point_bipm_2026.md).
  - These are service categories, not refTypes for results.

## Gaps and open questions

- No refTypes or good-practice certificate for form, position, coordinate or CT measurands were found in any language.
- The general-conventions report (DKD-E 0-3) and a 2026 temperature and humidity paper were not read.
- The vocabulary is not versioned, so a certificate cannot state which state of it was used.
- Good practice is still being agreed across committees; each report says it reflects the discussion at publication.

## See also

- [The digital calibration certificate: concept and structure](dcc-concept-and-structure.md) — the structure these guides restrict.
- [Machine-readable statements of conformity](machine-readable-conformity-statements.md) — decision rules and limits in the vocabulary.
- [Ontologies and semantic approaches for certificates](ontologies-for-certificates.md) — heavier semantic models beside refTypes.
- [How reference objects are calibrated](../reference-objects/calibrating-reference-objects.md) — how dimensional artefacts are calibrated.
- [Acceptance and reverification test documents for CT](../ct-standards-and-verification/ct-acceptance-test-documents.md) — the CT tests whose artefacts would need such certificates.

## Sources

- [Bartl et al. 2024](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md) — Instructions on how to use the DCC schema to create a digital calibration certificate for gauge blocks
- [Bernien et al. 2026](../../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md) — Anleitung zur Nutzung des DCC Schemas für die Erstellung eines digitalen Kalibrierscheins für Druck- und Vakuummessgeräte
- [BIPM / CIPM Forum on Metrology and… 2024](../../sources/s/si-reference-point_bipm_2026.md) — SI Reference Point, version 1.0.0 (first stable release announced 2026-06-18): knowledge graphs (TTL) of the SI Brochure, documentation and web services
- [Bünger et al. 2026](../../sources/d/dcc-temperature-humidity-dkd-e-5-3_bunger_2026.md) — Anleitung zur Nutzung des DCC-Schemas für die Erstellung eines digitalen Kalibrierscheins für Temperatur- und Feuchtemessgrößen
- [Deutscher Kalibrierdienst 2023](../../sources/d/dkd-reftype-vocabulary-tematres_dkd_2026.md) — Metrology Database — DKD refType vocabulary (TemaTres 3.6)
- [Industrial Digital Twin Association 2026a](../../sources/i/idta-02065-digital-quality-documents_idta_2026.md) — IDTA 02065-1 Submodel Digital Quality Documents — Part 1: Core elements, Version 1.0 (March 2026)
- [Janzen & Heißelmann 2024](../../sources/d/dcc-coordinate-metrology_janzen_2024.md) — Development of digital calibration certificates for coordinate metrology applications
- [Korčák 2025](../../sources/d/digitalni-kalibracni-list-prm-vii-9-25_unmz_2025.md) — Závěrečná zpráva k úkolu Programu rozvoje metrologie 2025: VII/9/25 Tvorba číselníků měřidel s jejich specifikacemi MPE a MPL pro DCC a jejich zpracování na straně …
- [Krah et al. 2024](../../sources/m/machine-readable-certificates-iso17000_krah_2024.md) — Common requirements for machine-readable certificates in the ISO 17000 series
- [Lin & Hsieh 2023](../../sources/c/cmm-hole-plate-dcc_lin_2023.md) — Geometric Error Parameterization of a CMM via Calibrated Hole Plate Archived Utilizing DCC Formatting
- [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md) — Digital Calibration Certificate in an industrial application
- [Schönhals et al. 2026](../../sources/d/dcc-traceability-chain-industry-dcc2ind_schoenhals_2026.md) — DCC Use Case: Vollständig digitale Rückführungskette vom nationalen Metrologieinstitut über Kalibrierlabor in die Industrie (DCC2Ind)
- [Schüür et al. 2026](../../sources/d/dcc-standard-resistors-dkd-e-1-1_schuur_2026.md) — Anleitung zur Nutzung des DCC-Schemas für die Erstellung eines digitalen Kalibrierscheins für Normalwiderstände

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topics 1, 2 and 9 (DKD good practice, refType vocabulary); L2 "DCC harmonisation and good practice", language-sweep additions; gap list
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (harmonisation and good practice); § 3.3 (artefact DCCs)

<!-- referenced-by:start -->
## Referenced by

- [Digital quality infrastructure](README.md)
- [Generating, validating and revising certificates](certificate-generation-validation-and-revision.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: G](../../glossary/g.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: R](../../glossary/r.md)
- [Machine-readable statements of conformity](machine-readable-conformity-statements.md)
- [National programmes for digital certificates](national-digital-certificate-programmes.md)
- [Ontologies and semantic approaches for certificates](ontologies-for-certificates.md)
- [Reference-material documents, conformity certificates and test reports](reference-material-and-conformity-documents.md)
- [The digital calibration certificate: concept and structure](dcc-concept-and-structure.md)
<!-- referenced-by:end -->

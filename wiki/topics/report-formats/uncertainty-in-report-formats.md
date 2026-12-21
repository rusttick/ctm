[Home](../../README.md) › [Topics](../README.md) › [Report and output formats](README.md) › Uncertainty in reports and result formats

# Uncertainty in reports and result formats

A measured value is complete only with its [measurement uncertainty](../../glossary/m.md#measurement-uncertainty), yet report forms and data formats differ in whether they ask for it, how they write it and how many digits they keep.
This page compares what the research records for printed certificates, first-article forms, QIF, STEP and the D-SI unit format.

## In brief

- [Calibration certificates](../../glossary/c.md#calibration-certificate) from accredited laboratories must state [uncertainty](../../glossary/u.md#uncertainty) in the unit of the [measurand](../../glossary/m.md#measurand).
- A Brazilian [accreditation](../../glossary/a.md#accreditation) rule allows at most two significant digits for the [expanded uncertainty](../../glossary/s.md#standard-uncertainty) and rounds the result to match.
- First-article forms and the American measurement-reporting standard have no place for uncertainty.
- QIF allows a combined uncertainty and a mean error per value, both optional, with no stated [coverage factor](../../glossary/c.md#coverage-factor).
- STEP and D-SI model uncertainty explicitly after the [GUM](../../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement); D-SI adds [covariance](../../glossary/c.md#covariance) for vectors.
- No source maps one representation onto another, and one format lost trailing zeros in use.

## Rules for printed certificates and reports

- Calibration certificates always carry the uncertainty in the same unit as the measurand [NIST 17025 crosswalk](../../sources/i/iso17025-78-crosswalk_nist_2018.md) [ISO/IEC 17025:2017](../../sources/i/iso-iec-17025_iso_2017.md).
  - The Italian accreditation body's reading of the reporting clause also lists uncertainty in the measurand's unit among test-report items [Scognamiglio 2024](../../sources/t/test-report-requirements-findings_accredia_2024.md).
- The international accreditation policy requires certificate uncertainties to follow the GUM and never be smaller than the laboratory's accredited capability [ILAC-P14](../../sources/p/policy-uncertainty-calibration_ilac_2020.md).
  - That capability is stated as an expanded uncertainty at about 95 % coverage.
- The Brazilian rule for calibration laboratories states [NIT-DICLA-021](../../sources/n/nit-dicla-021-uncertainty-expression-calibration_cgcre.md):
  - the expanded uncertainty has at most two significant digits;
  - the result is rounded to the last significant digit of the expanded uncertainty, by the usual rules;
  - a technical committee asked whether a result may show more decimals than the instrument [resolution](../../glossary/r.md#resolution), e.g. 50,1 °C ± 0,05 °C against 50,10 °C ± 0,05 °C.
- A Chinese medical-device self-test report lists each test instrument with its expanded uncertainty and coverage factor, [maximum permissible error](../../glossary/m.md#maximum-permissible-error), accuracy class and [traceability](../../glossary/t.md#traceability) route [NMPA 2021](../../sources/m/medical-device-self-test-report-framework_nmpa_2021.md).
- A US defence report outline asks for calibration status and accuracy of each test instrument, not for the uncertainty of results [DI-NDTI-80809B](../../sources/t/test-inspection-report-did_dod_1997.md).

## Forms for people

- The aerospace first-article forms have no field for uncertainty [9102 forms (IAQG 2020)](../../sources/a/as9102-forms_iaqg_2020.md); the FAI rules on method capability are on [Measuring and recording results in first article inspection](../first-article-inspection/fai-measurement-and-results.md).
- The American standard for measurement data reporting does not address uncertainty or significant digits, per secondary summaries [ASME Y14.45-2021](../../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md).

## QIF

- Measured numbers (MeasuredDecimalType) extend the specified-number type, which already has decimal places and significant figures, with optional `combinedUncertainty` and `meanError` [Ríos et al. 2020](../../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md).
  - The [schema](../../glossary/s.md#schema) says to give both or neither; measured points carry them per group or per axis [QIF 3.0 schemas](../../sources/q/qif3-results-statistics-schema_dmsc_2018.md).
  - No coverage factor or confidence level is stated in the type documentation read.
- Units can be set once for a whole file.
- QIF adopts GUM definitions, but because uncertainty is optional the review notes that implementations can diverge [Ríos et al. 2020](../../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md).

## STEP

- STEP's measure schema and its [qualified-measure](../../glossary/q.md#qualified-measure) schema (ISO 10303-41 and -45) are GUM-based [Ríos et al. 2020](../../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md).
  - A value can carry value qualifiers and uncertainty qualifiers: a [standard uncertainty](../../glossary/s.md#standard-uncertainty) or a qualitative uncertainty.
- The protocol for engineering properties and testing uses all of them [ISO 10303-235:2019](../../sources/i/iso-10303-235-engineering-properties_iso_2019.md); the design protocol AP242 is limited to design and manufacturing planning.

## D-SI and the calibration certificate

- [D-SI](../../glossary/d.md#d-si) writes any number as value, SI unit in a [machine-readable](../../glossary/m.md#machine-readable) syntax, and optional time [Hutzschenreuter et al. 2020](../../sources/d/dsi-guide_hutzschenreuter_2020.md).
- Uncertainty is either an expanded uncertainty (half-width, coverage factor, coverage probability, distribution) or a [coverage interval](../../glossary/c.md#coverage-interval) (standard uncertainty, bounds, probability).
- Lists of values (vectors, matrices) carry hyper-ellipsoidal coverage regions and covariance matrices for dependent components.
- Constants, complex quantities and non-SI "hybrid" quantities beside an SI equivalent are also modelled.
- The [digital calibration certificate](../../glossary/d.md#digital-calibration-certificate) writes its results as D-SI quantities, with an optional relative uncertainty [DCC schema (PTB)](../../sources/d/dcc-xsd_ptb_2024.md).
- In an industrial trial, D-SI as then used did not keep numeric resolution: 1.00 was stored as 1 [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md).
  - The consortium judged this critical because it affects uncertainty handling.

## Other formats

- The machining quality [submodel](../../glossary/s.md#submodel) mentions uncertainty only for the measuring device's range; no per-result element was found in the text read [IDTA 02049](../../sources/i/idta-02049-quality-control-machining_idta_2025.md).
- The review also covers [MTConnect](../../glossary/m.md#mtconnect) and [OPC UA](../../glossary/o.md#opc-ua), and an uncertainty [ontology](../../glossary/o.md#ontology) for [data fusion](../../glossary/d.md#data-fusion) [Ríos et al. 2020](../../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md).
  - It concludes that STEP, QIF, MTConnect and OPC UA need harmonised uncertainty semantics.

## Side by side

| carrier | uncertainty | coverage stated |
|---------|-------------|-----------------|
| calibration certificate (rules) | required, in measurand's unit | GUM; capability at about 95 % |
| first-article forms | no field | — |
| QIF results | optional, with mean error | not in the type |
| STEP qualified measure | standard or qualitative | GUM-based |
| D-SI | expanded or interval, covariance | yes |
| machining submodel | device range only | — |

## Gaps and open questions

- How QIF's combined uncertainty maps to D-SI and to STEP qualified measures; the coverage of QIF's value is not stated.
- How many digits a machine-readable result should keep, given the D-SI resolution loss.
- How uncertainty would be stated in a first-article record; see [Measuring and recording results in first article inspection](../first-article-inspection/fai-measurement-and-results.md).
- The main paper on digital representation of uncertainty was not read; see [Formats for result records](../../stages/result-record-formats.md).

## See also

- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — the uncertainty frameworks and decision rules themselves.
- [stage Q (uncertainty)](../../stages/Q-uncertainty.md) — how a CT pipeline evaluates the uncertainty that these formats carry.
- [Formats for result records](../../stages/result-record-formats.md) — what each format holds of a CT result record.
- [Digital certificates and reports as outputs](digital-certificates-and-reports.md) — the certificate formats.
- [Reports of laboratories and inspection bodies](laboratory-and-inspection-body-reports.md) — the reporting rules for laboratories.

## Sources

- [ASME Y14.45-2021](../../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md) — ASME Y14.45-2021 — Measurement Data Reporting
- [Dimensional Metrology Standards Consortium 2018b](../../sources/q/qif3-results-statistics-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas QIFResults.xsd, QIFStatistics.xsd, Statistics.xsd, Traceability.xsd, Characteristics.xsd, Units.xsd, with sample …
- [Hutzschenreuter et al. 2020](../../sources/d/dsi-guide_hutzschenreuter_2020.md) — SmartCom Digital System of Units (D-SI) Guide for the use of the metadata-format used in metrology for the easy-to-use, safe, harmonised and unambiguous digital transfer …
- [IAQG 2020](../../sources/a/as9102-forms_iaqg_2020.md) — 9102 Form 1 (Part Number Accountability), Form 2 (Product Accountability — Materials, Special Processes, and Functional Testing), Form 3 (Characteristic Accountability, …
- [ILAC 2020c](../../sources/p/policy-uncertainty-calibration_ilac_2020.md) — ILAC-P14:09/2020 ILAC Policy for Measurement Uncertainty in Calibration
- [Industrial Digital Twin Association 2025c](../../sources/i/idta-02049-quality-control-machining_idta_2025.md) — IDTA 02049 Quality Control for Machining, Version 1.0 (2025-12-02)
- [ISO 10303-235:2019](../../sources/i/iso-10303-235-engineering-properties_iso_2019.md) — ISO 10303-235:2019 — Industrial automation systems and integration — Product data representation and exchange — Part 235: Application protocol: Engineering properties …
- [ISO/IEC 17025:2017b](../../sources/i/iso-iec-17025_iso_2017.md) — ISO/IEC 17025:2017 — General requirements for the competence of testing and calibration laboratories
- [NIST Office of Weights and Measures 2018](../../sources/i/iso17025-78-crosswalk_nist_2018.md) — ISO/IEC 17025 Crosswalk — Reporting the Results (2005 vs 2017)
- [NIT-DICLA-021](../../sources/n/nit-dicla-021-uncertainty-expression-calibration_cgcre.md) — Inmetro/Cgcre. NIT-DICLA-021 Expressão da incerteza de medição por laboratórios de calibração (English: Expression of measurement uncertainty by calibration lab
- [NMPA 2021](../../sources/m/medical-device-self-test-report-framework_nmpa_2021.md) — 医疗器械注册自检管理规定 (English: Provisions on self-testing for medical device registration), Announcement 2021 No. 126 of 2021-10-21; read copy: public-comment draft …
- [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md) — Digital Calibration Certificate in an industrial application
- [Physikalisch-Technische Bundesanstalt 2019](../../sources/d/dcc-xsd_ptb_2024.md) — DCC — Digital Calibration Certificate XML Schema Definition, version 3.3.0 (dcc.xsd), importing the D-SI schema (https://ptb.de/si/v2.2.1/SI_Format.xsd) and W3C XML …
- [Ríos et al. 2020](../../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md) — A Review, Focused on Data Transfer Standards, of the Uncertainty Representation in the Digital Twin Context
- [Scognamiglio 2024](../../sources/t/test-report-requirements-findings_accredia_2024.md) — Rapporto di prova: requisiti e criticità (English: Test report: requirements and critical points)
- [US Department of Defense 1997](../../sources/t/test-inspection-report-did_dod_1997.md) — DI-NDTI-80809B Data Item Description: Test/Inspection Report

## Built from

- [areas/P0-05/digest.md](../../../areas/P0-05/digest.md) — L2 "Report content rules for labs and inspection bodies", "Results-format lineage and uncertainty representation", "Digital certificates"; language sweep (NIT-DICLA-021); open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 3.1 "In exchange formats"; § 5.1 block T01 (P0-05 / P0-12 item)

<!-- referenced-by:start -->
## Referenced by

- [Decision rules and the risk of wrong decisions](../uncertainty-and-conformity/decision-rules-and-conformity-risk.md)
- [Digital certificates and reports as outputs](digital-certificates-and-reports.md)
- [Formats for result records](../../stages/result-record-formats.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: Q](../../glossary/q.md)
- [Known inconsistencies in the research record](../../about/record-inconsistencies.md)
- [Lineage of results formats](results-format-lineage.md)
- [National report conventions](national-report-conventions.md)
- [QIF results and statistics](qif-results-and-statistics.md)
- [Report and output formats](README.md)
- [Reports of laboratories and inspection bodies](laboratory-and-inspection-body-reports.md)
- [Results data model (stage S)](../../stages/S-results-data-model.md)
- [Results data model and records](../../threads/results-and-records.md)
- [Statements of conformity and guard bands in practice](../uncertainty-and-conformity/statements-of-conformity-in-practice.md)
- [The digital SI: values, units and uncertainty for machines](../digital-quality-infrastructure/digital-si-and-units.md)
- [Uncertainty from end to end](../../threads/uncertainty-end-to-end.md)
<!-- referenced-by:end -->

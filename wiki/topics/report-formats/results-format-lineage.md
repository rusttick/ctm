[Home](../../README.md) › [Topics](../README.md) › [Report and output formats](README.md) › Lineage of results formats

# Lineage of results formats

Before QIF there were several formats for dimensional inspection results, and some of them are still standards: the DML markup, STEP application protocols, and the output part of DMIS.
This page traces that line and lists the neighbouring results formats of other industries, so that a reader meeting an older file or a sister format can place it.

## In brief

- In 2006 a roadmap counted many results formats in use and listed what reporting lacked: attribute data, statistics, links to [traceability](../../glossary/t.md#traceability).
- An automotive industry group demonstrated CMMs exporting results in an XML markup (DML) to other companies' databases in 2004–2005.
- NIST's QIF work began with a single-part results [schema](../../glossary/s.md#schema) (QMResults) in 2011, designed to carry all first-article report content.
- [STEP](../../glossary/s.md#step) has an [application protocol](../../glossary/a.md#application-protocol) for dimensional inspection results and one for engineering properties with approval and [uncertainty](../../glossary/u.md#uncertainty).
- [DMIS](../../glossary/d.md#dmis) output files serve both as a log of the measuring program and as a results report.
- Electronics test, electronics assembly and machining quality data have their own results formats.

## The state in 2006

A workshop roadmap for dimensional-metrology interoperability covered four areas: product definition, inspection process definition, execution, and analysis and reporting [IMTI 2006](../../sources/m/metrology-interoperability-roadmap_nist_2006.md).

- For analysis and reporting it listed: no attribute data, large data sets, non-uniform implementation of standards, weak links between traceability and inspection data, no statistical standardisation, no link to business systems.
- Results formats in use then: AIMS, a vendor SPC ASCII format, AP219, DMIS, DML and I++.
- Workshop notes asked for complete quality data, down to which machine made a feature (a "birth certificate").
- They named four data types: characteristics, feature data, [raw data](../../glossary/r.md#raw-data) and data streams, and asked for data reduction that keeps critical information.
- The roadmap was unfinished: actions, readiness levels, timeframes and costs were not completed.

## DML and the automotive demonstrations

- An automotive industry group's interoperability team worked on four interfaces: STEP for CAD with GD&T, DMIS for programs, I++ DME from execution software to the CMM, and DML for result files [Rippey 2005](../../sources/m/metrology-interoperability-demo_rippey_2005.md).
  - At trade shows in 2004 and 2005 several CMMs exported results in DML to database and analysis servers from different companies.
  - NIST wrote conformance-test utilities for I++ DME and DML; a formal DML specification was still future work.
- [DML](../../glossary/d.md#dimensional-markup-language) (Dimensional Markup Language, AIAG D-23) is a data model and XML encoding for dimensional results of discrete parts and the data used to compute them [AIAG D-23](../../sources/d/dml-d23_aiag_2009.md).
  - Version 3.0 is recorded; joint work toward an ANSI ballot was announced for 2009, and the current status is unknown.
- A sister XML schema, [Quality Measurement Data](../../glossary/q.md#quality-measurement-data) (QMD), exported variable, attribute and binary measurements from devices other than CMMs [Zhao et al. 2012b](../../sources/q/qif-integrating-metrology_zhao_2012.md).

## The first QIF results schemas

- An early QIF paper surveyed the results formats of its day: DML (moderate use, mainly in North America), DMIS output, [AP219](../../glossary/a.md#ap219) and QMD [Zhao et al. 2012b](../../sources/q/qif-integrating-metrology_zhao_2012.md).
  - Traceability data were defined in DMIS, DML and the STEP-NC protocol, but the link between traceability and measurement data was weak.
  - Version 0.9 of the single-part results schema (QMResults) was released in 2011 and tested with sample files.
- The design guide for QIF 0.92 states the requirements for results [Zhao et al. 2012a](../../sources/q/qif-092-design-usage-guide_zhao_2012.md):
  - carry all information defined for AS9102a first-article reports;
  - trace results to devices, operators, software and [CAD models](../../glossary/c.md#cad-model);
  - allow re-analysis of measured points after the file is written, and results without nominals (reverse engineering).
- It introduced the definition, nominal, instance and actual aspects of features and characteristics.
  - A part instance carries an inspection status of pass, fail or rework; recursive assembly types map to the first-article Form 1 blocks for assemblies.
  - Version 0.92 was limited to dimensional characteristics per ASME Y14.5-1994; statistics were deferred.
- Its list of future needs: key characteristics, measuring-equipment management, attribute data such as scratches and dents, and references to [point clouds](../../glossary/p.md#point-cloud).
- The line continues in QIF 3.0 and the 4.0 draft; see [QIF results and statistics](qif-results-and-statistics.md).

## STEP protocols for results

- ISO 10303-219:2007 defines entities for holding, preserving and exchanging dimensional inspection results with their product data [ISO 10303-219:2007](../../sources/i/iso-10303-219_iso_2007.md).
  - Its public contents list units of functionality for measurement analysis, documentation, execution, features and parameters. The text was not read.
  - Two sources state that its ISO version ended up covering only measurement results [Zhao et al. 2012b](../../sources/q/qif-integrating-metrology_zhao_2012.md) [Pereira 2024](../../sources/q/qif-iso23952-elementary-geometries_pereira_2024.md).
  - The thesis adds that it depends on AP242, which lacks some GD&T, surface finish, thread and weld information.
- ISO 10303-235:2019 ([AP235](../../glossary/a.md#ap235)) represents engineering property data, the tested sample, where and when results apply, and the approval that makes measurements valid [ISO 10303-235:2019](../../sources/i/iso-10303-235-engineering-properties_iso_2019.md).
  - It uses all the STEP uncertainty concepts, per one review [Ríos et al. 2020](../../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md); see [Uncertainty in reports and result formats](uncertainty-in-report-formats.md).
- A closed-loop CAD, machining and inspection architecture holds measurement results in a neutral STEP model to drive compensation [Riaño & Álvares 2019](../../sources/s/step-compliant-inspection-metrology-data_riano_2019.md).
  - Only the abstract was seen; which STEP parts it uses was not confirmed.

## DMIS output

- DMIS 5.3 (ANSI/DMIS 105.3-2016; international counterpart ISO 22093:2011) has an input language and an output language [DMIS 5.3](../../sources/d/dmis-5-3_dmsc_2016.md).
  - The output serves as a log of commands and settings and as a results report with actual and nominal points, features and tolerances, per one QIF paper.
  - It does not define complete measuring-equipment resources. Version 5.3 adds QIF [persistent identifiers](../../glossary/p.md#persistent-identifier).
  - The standard is behind a registration wall and a price; it was not read.
- The program side of DMIS is on [Characteristic lists and DMIS](../cad-and-pmi-inputs/characteristic-lists-and-dmis.md).

## Neighbouring results formats

- Electronics test: IEEE 1636.1 exchanges the results of running a unit through an automatic test program as XML, with an OWL [ontology](../../glossary/o.md#ontology) added in 2018 [IEEE 1636.1](../../sources/i/ieee-1636-1-simica-test-results_ieee_2018.md).
  - It belongs to the ATML family of test standards and is adopted as IEC 61636-1. Only previews were read.
- Electronics assembly: the research records four IPC data-exchange and traceability standards by designation and title only [IPC data standards](../../sources/i/ipc-electronics-data-exchange-traceability-standards_ipc.md).
  - IPC-2591 Connected Factory Exchange, IPC-1782 traceability, IPC-2547 shop-floor messages for test and inspection, IPC-2581 assembly description data.
- Machining quality data: an [asset administration shell](../../glossary/a.md#asset-administration-shell) [submodel](../../glossary/s.md#submodel) defines quality features and metrology job results [IDTA 02049](../../sources/i/idta-02049-quality-control-machining_idta_2025.md).
  - Linear features carry nominal, limits and tolerance norm; attributive features carry OK and NOK lists; geometric features carry a GPS [tolerance zone](../../glossary/t.md#tolerance-zone).
  - Each result references the feature, the testing device and the part, with the value or attribute and an in- or out-of-specification result.
  - Properties are meant to come from ECLASS or IEC dictionaries and align with an [OPC UA](../../glossary/o.md#opc-ua) machinery companion specification.
- Medical imaging: the DICOM measurement report template links measurements to regions and [segmentations](../../glossary/s.md#segmentation); see [CT and NDT report clauses](ct-and-ndt-report-clauses.md).

## Gaps and open questions

- No source maps DML, AP219 or DMIS output onto QIF results field by field.
- The DML and DMIS specifications and both STEP protocols were not read (paywalled or registration-walled).
- How many tools still write DML or AP219 is not recorded.

## See also

- [QIF results and statistics](qif-results-and-statistics.md) — the current open results format.
- [STEP application protocols](../cad-and-pmi-inputs/step-application-protocols.md) — the STEP protocols on the input side.
- [Formats for result records](../../stages/result-record-formats.md) — which formats can carry a CT result record.
- [Uncertainty in reports and result formats](uncertainty-in-report-formats.md) — uncertainty in STEP and QIF.

## Sources

- [AIAG D-23](../../sources/d/dml-d23_aiag_2009.md) — AIAG D-23 — Dimensional Markup Language (DML) specification, version 3.0
- [ANSI/DMIS 105.3-2016](../../sources/d/dmis-5-3_dmsc_2016.md) — ANSI/DMIS 105.3-2016 — Dimensional Measuring Interface Standard (DMIS) 5.3, Dimensional Metrology Standards Consortium; international counterpart ISO 22093:2011 …
- [IEEE Std 1636.1-2018](../../sources/i/ieee-1636-1-simica-test-results_ieee_2018.md) — IEEE Std 1636.1-2018 — Software Interface for Maintenance Information Collection and Analysis (SIMICA): Exchanging Test Results and Session Information via XML and OWL
- [IMTI 2006](../../sources/m/metrology-interoperability-roadmap_nist_2006.md) — A Roadmap for Metrology Interoperability
- [Industrial Digital Twin Association 2025c](../../sources/i/idta-02049-quality-control-machining_idta_2025.md) — IDTA 02049 Quality Control for Machining, Version 1.0 (2025-12-02)
- [IPC data-exchange standards (series)](../../sources/i/ipc-electronics-data-exchange-traceability-standards_ipc.md) — IPC (Association Connecting Electronics Industries) data-exchange and traceability standards relevant to inspection-result output, recorded by designation and t
- [ISO 10303-219:2007](../../sources/i/iso-10303-219_iso_2007.md) — ISO 10303-219:2007 — Industrial automation systems and integration — Product data representation and exchange — Part 219: Application protocol: Dimensional inspection …
- [ISO 10303-235:2019](../../sources/i/iso-10303-235-engineering-properties_iso_2019.md) — ISO 10303-235:2019 — Industrial automation systems and integration — Product data representation and exchange — Part 235: Application protocol: Engineering properties …
- [Pereira 2024](../../sources/q/qif-iso23952-elementary-geometries_pereira_2024.md) — Estudo de modelos de informação normalizados da metrologia de geometrias elementares segundo a ISO 23952: Quality Information Framework (QIF)
- [Riaño & Álvares 2019](../../sources/s/step-compliant-inspection-metrology-data_riano_2019.md) — Integrated Inspection System STEP-Compliant for the Exchange of Dimensional Metrology Data
- [Rippey 2005](../../sources/m/metrology-interoperability-demo_rippey_2005.md) — AIAG Demonstrates Metrology Interoperability: To Save You Time and Money
- [Ríos et al. 2020](../../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md) — A Review, Focused on Data Transfer Standards, of the Uncertainty Representation in the Digital Twin Context
- [Zhao et al. 2012a](../../sources/q/qif-092-design-usage-guide_zhao_2012.md) — Design and Usage Guide for Version 0.92 of the Quality Information Framework Data Model and XML (Extensible Markup Language) Schemas
- [Zhao et al. 2012b](../../sources/q/qif-integrating-metrology_zhao_2012.md) — Quality Information Framework – Integrating Metrology Processes

## Built from

- [areas/P0-05/digest.md](../../../areas/P0-05/digest.md) — L2 "Machine-readable inspection results and statistics", "Results-format lineage and uncertainty representation"; L3 topics (results formats, electronics, DMIS)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-05 (machine-readable results); § 3.4 "Results side"

<!-- referenced-by:start -->
## Referenced by

- [Glossary: A](../../glossary/a.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: Q](../../glossary/q.md)
- [QIF results and statistics](qif-results-and-statistics.md)
- [Record and document requirements by sector](sector-record-requirements.md)
- [Report and output formats](README.md)
- [Results data model and records](../../threads/results-and-records.md)
<!-- referenced-by:end -->

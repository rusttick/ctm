[Home](../../README.md) › [Topics](../README.md) › [Report and output formats](README.md) › QIF results and statistics

# QIF results and statistics

QIF, the Quality Information Framework, is an open XML standard whose results and statistics parts record what was measured on each part and what was concluded across many parts.
It is the one current open [schema](../../glossary/s.md#schema) in the research for [machine-readable](../../glossary/m.md#machine-readable) dimensional results, so its fields, limits and uses are set out here in full.

## In brief

- A QIF results document records, per measured part, the measured features, points and [characteristics](../../glossary/c.md#characteristic), the alignment used and a status, all linked by identifier to the plan.
- An [inspection traceability](../../glossary/i.md#inspection-traceability) block names organisations, orders, report number, scope, software, operator and times.
- Measured numbers may carry a combined [uncertainty](../../glossary/u.md#uncertainty) and a mean error; both are optional.
- QIF statistics hold first-article, capability, stability, linearity, [bias](../../glossary/b.md#bias) and gauge studies built on result sets.
- Users have joined QIF results to STEP design data, stored them in databases and used them to carry simulated parts.
- The 4.0 draft does not mention changes to results, statistics or uncertainty.
- [SPC](../../glossary/s.md#statistical-process-control) [data exchange](../../glossary/d.md#data-exchange) has no other open format in the research.

The input side of QIF (product definition and measurement plans) is on [QIF on the input side](../cad-and-pmi-inputs/qif-product-definition-and-plans.md); its place among result-record carriers is on [Formats for result records](../../stages/result-record-formats.md).

## The results document

QIF 3.0 (ANSI/DMSC QIF 3.0-2018, adopted as ISO 23952:2020) is distributed as XML schemas with sample files under the Boost Software Licence [QIF 3.0 schemas](../../sources/q/qif3-results-statistics-schema_dmsc_2018.md).
The repository also holds C++, C# and Python bindings and samples, including a NIST test-case results file.

- A results set records, for each actual component, its serial number, status and [traceability](../../glossary/t.md#traceability).
- It holds measured features, measured point sets, measured characteristics and the actual coordinate-system transforms.
- An overall inspection status closes the record.
- Every item links by identifier to the characteristic definitions in the QIF plan, and across files by [persistent identifiers (QPIds)](../../glossary/p.md#persistent-identifier) or [UUIDs](../../glossary/u.md#uuid).

### Inspection traceability fields

The traceability block can carry [QIF 3.0 schemas](../../sources/q/qif3-results-statistics-schema_dmsc_2018.md):

- inspecting and customer organisation, supplier code, purchase order and order number, report number;
- inspection scope and mode, partial inspection, notable events, start and end times;
- inspection software items and program, operator, report preparer and date, report type;
- security classification, plant location and the referenced plan.

### Values and status

- Measured numbers (MeasuredDecimalType) carry optional `combinedUncertainty` and `meanError` attributes; the schema says to give both or neither.
- Measured points carry a combined uncertainty and mean error for the group or per axis.
- No [coverage factor](../../glossary/c.md#coverage-factor) or confidence level for `combinedUncertainty` is stated in the type documentation read; see [Uncertainty in reports and result formats](uncertainty-in-report-formats.md).
- A characteristic's status is one of PASS, FAIL, REWORK, SYSERROR, INDETERMINATE, NOT_ANALYZED, BASIC_OR_TED or UNDEFINED.

## The statistics document

QIF statistics refer to one or more results sets and hold study plans and study results [QIF 3.0 schemas](../../sources/q/qif3-results-statistics-schema_dmsc_2018.md):

- simple, [first-article](../../glossary/f.md#first-article-inspection), production and stability studies;
- capability studies with Cp, Cpk, Pp and Ppk thresholds, subgroups and assignable causes ([process capability index](../../glossary/p.md#process-capability-index));
- linearity, bias, gauge R&R ([measurement system analysis](../../glossary/m.md#measurement-system-analysis)) and process-difference studies;
- statistics summaries per characteristic and subgroup, and corrective-action plans.

## Version 4.0

- A draft revision adds optical digitisers (point-cloud devices) as measurement resources and allows any combination of SI units [QIF 4.0 draft (DMSC)](../../sources/q/qif-4-0-draft_dmsc_2024.md).
- It brings a hierarchy of standard assignments, UUID references in place of QPIds, more constraints in the schemas and most of a model-based characteristics specification.
- The two pages read do not mention results, statistics or uncertainty.
- A 2024 note planned an internal vote, a 45-day ANSI public review and submission; no ISO timeline was given, and the download page still listed 3.0.

## How QIF results are used

- A NIST survey separates "quality results", a record of inspections with traceability, from "quality analysis" across parts, chiefly SPC [Michaloski et al. 2016](../../sources/q/qif-technology-survey_michaloski_2016.md).
  - It notes that planning, programming and reporting of GD&T data were still largely vendor-specific, which limited portability.
  - It assumes mixed manual and automated feedback because standardisation of the loop was incomplete.
- A pipeline turned STEP design data and QIF results into one [knowledge graph](../../glossary/k.md#knowledge-graph) [Kwon et al. 2020](../../sources/k/knowledge-graph-as-inspected_kwon_2020.md).
  - Queries reached measured results from STEP tolerances and found real gaps in a NIST test case: more than two items missing in the QIF graph of a plate part.
  - QIF stores some nominals as tolerance values and others as target values, so queries must handle both.
- A database for 3D measurement data enriches [point clouds](../../glossary/p.md#point-cloud) and meshes with process [metadata](../../glossary/m.md#metadata) and exports assembled QIF files [Geiger et al. 2026](../../sources/q/qif-3d-measurement-metadata_geiger_2026.md).
  - The authors note that PLY, OBJ, E57 and STL carry [raw data](../../glossary/r.md#raw-data) but no metadata about the measuring system or process.
  - Exchange is one-way (export only); access control and full [FAIR](../../glossary/f.md#fair-data-principles) compliance are still to do.
- A study carries simulated as-inspected parts between variation-simulation tools in QIF [Roth et al. 2025b](../../sources/q/qif-interoperability-variation-simulation_roth_2025.md).
  - Deviations sit in characteristic measurements, feature measurements or measured point sets, linked by integer identifiers.
  - QIF is part-oriented, so assembly relations cannot be mapped, and files grow strongly with feature count and sample size.
- A journal version maps QIF data onto segmented meshes for geometry assurance and [digital twin](../../glossary/d.md#digital-twin) feeds; only its abstract was seen [Roth et al. 2025a](../../sources/q/qif-digital-thread-geometry-assurance_roth_2025.md).
- A Portuguese master's thesis validates one diameter from QIF definition to results using only [neutral formats](../../glossary/n.md#neutral-format) [Pereira 2024](../../sources/q/qif-iso23952-elementary-geometries_pereira_2024.md).
  - A commercial CAD add-on served as a reference; the author notes gaps remain before neutral formats match proprietary software.

## SPC and statistics exchange

- The 2006 interoperability roadmap listed a lack of statistical standardisation and no link of quality data to business systems [IMTI 2006](../../sources/m/metrology-interoperability-roadmap_nist_2006.md).
  - One of the results formats in use then was a vendor's SPC ASCII format.
- The NIST survey describes SPC analysis with control limits and run rules feeding cause, remedy and change requests upstream [Michaloski et al. 2016](../../sources/q/qif-technology-survey_michaloski_2016.md).
- QIF statistics is the open schema in the research that covers SPC and capability studies.
- The specification of one SPC exchange format, AQDEF, is issued by a software vendor and was left out of the research.
  - Two papers returned by a search for it were not read: one on whether measuring devices speak the same language, one on suitable measurement processes [Radeck 2017](../../sources/m/measurement-devices-same-language_radeck_2017.md) [Dietrich 2019](../../sources/s/suitable-measurement-processes-valid-information_dietrich_2019.md).
- The capability indices themselves are defined in the ISO 22514 series [ISO 22514 series](../../sources/i/iso-22514-capability-series-other-parts_iso.md) [ISO 22514-7:2026](../../sources/i/iso-22514-7-capability-measurement-processes_iso_2026.md).
- An [asset administration shell](../../glossary/a.md#asset-administration-shell) [submodel](../../glossary/s.md#submodel) for machining flags results aggregated over a lot or series, with minimum, maximum and standard deviation [IDTA 02049](../../sources/i/idta-02049-quality-control-machining_idta_2025.md).

## Gaps and open questions

- The QIF 3.0 specification document is behind a registration wall; the schemas were read, the parts on results and statistics were not.
- How `combinedUncertainty` maps to D-SI and STEP [qualified measures](../../glossary/q.md#qualified-measure).
- No open code in the research writes QIF results for CT.
- QIF 4.0 is not yet published.

## See also

- [QIF on the input side](../cad-and-pmi-inputs/qif-product-definition-and-plans.md) — the definition and plan side that results point back to.
- [Lineage of results formats](results-format-lineage.md) — the formats QIF results grew out of.
- [Uncertainty in reports and result formats](uncertainty-in-report-formats.md) — how QIF and other formats carry uncertainty.
- [Formats for result records](../../stages/result-record-formats.md) — QIF among the carriers of a CT result.
- [Measurement uncertainty and conformity](../uncertainty-and-conformity/README.md) — capability, decision rules and uncertainty.

## Sources

- [Dietrich 2019](../../sources/s/suitable-measurement-processes-valid-information_dietrich_2019.md) — Geeignete Messprozesse – Valide Informationen
- [Dimensional Metrology Standards Consortium 2018b](../../sources/q/qif3-results-statistics-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas QIFResults.xsd, QIFStatistics.xsd, Statistics.xsd, Traceability.xsd, Characteristics.xsd, Units.xsd, with sample …
- [Dimensional Metrology Standards Consortium 2023](../../sources/q/qif-4-0-draft_dmsc_2024.md) — QIF 4.0 (draft revision of ANSI/DMSC QIF 3.0-2018 / ISO 23952:2020), status: draft in working group; ANSI submission intended
- [Geiger et al. 2026](../../sources/q/qif-3d-measurement-metadata_geiger_2026.md) — Enabling metadata enrichment of 3D measurement data by database-centered storage and exchange through the QIF data format
- [IMTI 2006](../../sources/m/metrology-interoperability-roadmap_nist_2006.md) — A Roadmap for Metrology Interoperability
- [Industrial Digital Twin Association 2025c](../../sources/i/idta-02049-quality-control-machining_idta_2025.md) — IDTA 02049 Quality Control for Machining, Version 1.0 (2025-12-02)
- [ISO 22514](../../sources/i/iso-22514-capability-series-other-parts_iso.md) — ISO 22514 — series Statistical methods in process management — Capability and performance (parts other than Part 7, which has its own entry): Part 1:2014 General …
- [ISO 22514-7:2026](../../sources/i/iso-22514-7-capability-measurement-processes_iso_2026.md) — ISO 22514-7:2026 — Statistical methods in process management — Capability and performance — Part 7: Capability of measurement processes
- [Kwon et al. 2020](../../sources/k/knowledge-graph-as-inspected_kwon_2020.md) — Enriching standards-based digital thread by fusing as-designed and as-inspected data using knowledge graphs
- [Michaloski et al. 2016](../../sources/q/qif-technology-survey_michaloski_2016.md) — End-to-End Quality Information Framework (QIF) Technology Survey
- [Pereira 2024](../../sources/q/qif-iso23952-elementary-geometries_pereira_2024.md) — Estudo de modelos de informação normalizados da metrologia de geometrias elementares segundo a ISO 23952: Quality Information Framework (QIF)
- [Radeck 2017](../../sources/m/measurement-devices-same-language_radeck_2017.md) — Do our measurement devices speak the same language? 18th International Congress of Metrology (CIM 2017), paper 09004
- [Roth et al. 2025a](../../sources/q/qif-digital-thread-geometry-assurance_roth_2025.md) — Closing gaps in the digital thread with the Quality Information Framework (QIF) standard for a seamless geometry assurance process
- [Roth et al. 2025b](../../sources/q/qif-interoperability-variation-simulation_roth_2025.md) — On the potential of the Quality Information Framework (QIF) standard driving the interoperability in variation simulation

## Built from

- [areas/P0-05/digest.md](../../../areas/P0-05/digest.md) — L2 "Machine-readable inspection results and statistics", "SPC data exchange", "Results-format lineage"; L3 topics; gaps; open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-05; § 3.4 "Results side"; § 5.1 block T01 (P0-05 / P0-12 item); § 7 (ISO 22514 note)

<!-- referenced-by:start -->
## Referenced by

- [Asset administration shell and digital product passports](../digital-quality-infrastructure/asset-administration-shell-and-product-passports.md)
- [Digital and model-based first article inspection](../first-article-inspection/model-based-fai.md)
- [First article and approval report forms](fai-and-approval-report-forms.md)
- [Formats for result records](../../stages/result-record-formats.md)
- [Glossary: I](../../glossary/i.md)
- [Glossary: S](../../glossary/s.md)
- [Lineage of results formats](results-format-lineage.md)
- [National report conventions](national-report-conventions.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [Reference-material documents, conformity certificates and test reports](../digital-quality-infrastructure/reference-material-and-conformity-documents.md)
- [Report and output formats](README.md)
- [Results data model (stage S)](../../stages/S-results-data-model.md)
- [Results data model and records](../../threads/results-and-records.md)
- [Topics](../README.md)
<!-- referenced-by:end -->

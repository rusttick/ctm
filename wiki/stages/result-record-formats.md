[Home](../README.md) › [Stages](README.md) › [S — Results data model](S-results-data-model.md) › Formats for result records

# Formats for result records

Several published formats can hold parts of a CT result record: dimensional results, image-based measurements, calibration data, production quality data and the forms people sign.
This page lists what each holds of the record's parts (value, [uncertainty](../glossary/u.md#uncertainty), decision, identity, links to evidence) and where each stops short; the formats themselves are described on [Report and output formats](../topics/report-formats/README.md) and [Digital quality infrastructure](../topics/digital-quality-infrastructure/README.md).

## In brief

- [QIF](../glossary/q.md#qif) results link each measured value to its [characteristic](../glossary/c.md#characteristic) and allow an uncertainty, but do not require one.
- STEP has a GUM-based way to qualify a measured value; its inspection protocol exists but was not read.
- The DICOM measurement report, from medicine, ties measurements to regions in the images they came from.
- The [digital calibration certificate](../glossary/d.md#digital-calibration-certificate) and its unit format [D-SI](../glossary/d.md#d-si) carry expanded uncertainties, [covariance](../glossary/c.md#covariance) and [conformity](../glossary/c.md#conformity-assessment) statements.
- Forms for people ([first article](../glossary/f.md#first-article), measurement reporting) do not say how to state uncertainty.
- No source maps one format onto another, except one that joins STEP and QIF in a [knowledge graph](../glossary/k.md#knowledge-graph).

## Dimensional result formats

### QIF results and statistics

- QIF 3.0 records, for each measured part, its serial number and status, the measured features, points and characteristics, the alignment used and an overall inspection status [Dimensional Metrology Standards Consortium 2018b](../sources/q/qif3-results-statistics-schema_dmsc_2018.md).
  - Everything links by identifier to the characteristic definitions in the QIF plan, and by [persistent identifiers](../glossary/p.md#persistent-identifier) across files.
  - Measured numbers may carry a combined uncertainty and a mean error; the schema says to give both or neither. No [coverage factor](../glossary/c.md#coverage-factor) is stated in the type documentation read.
  - QIF statistics hold [first-article](../glossary/f.md#first-article-inspection), capability, stability, [bias](../glossary/b.md#bias) and gauge studies built on one or more result sets.
- A review notes that QIF adopts GUM definitions but leaves uncertainty optional, which lets implementations diverge [Ríos et al. 2020](../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md).
- The QIF 4.0 draft adds point-cloud digitisers as resources, free combinations of SI units and [UUIDs](../glossary/u.md#uuid) in place of the QIF-specific identifier [Dimensional Metrology Standards Consortium 2023](../sources/q/qif-4-0-draft_dmsc_2024.md).
  - The pages read mention no change to results, statistics or uncertainty.
- A demonstration ran the whole QIF chain with separate tools: design model, plan, a DMIS program, results and statistics [Huang et al. 2016](../sources/q/qif-end-to-end-demo-imts_huang_2016.md).
  - It notes that earlier quality-data standards saw little use and that 2D drawings still served as contract documents.

### STEP, DMIS and the digital thread

- STEP's measure schemas qualify a value with a [standard uncertainty](../glossary/s.md#standard-uncertainty) or a qualitative uncertainty, after the [GUM](../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement) [Ríos et al. 2020](../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md).
  - The protocol for engineering properties and testing uses them all; the design protocol AP242 is limited to design and manufacturing planning.
- [STEP](../glossary/s.md#step) part 219 defines entities for dimensional inspection results with their product data [ISO 10303-219](../sources/i/iso-10303-219_iso_2007.md). The research holds its scope only.
- DMIS is a language for measurement programs whose output also serves as a results report [DMIS 5.3](../sources/d/dmis-5-3_dmsc_2016.md). It sits behind a [registration](../glossary/r.md#registration) wall.
- A pipeline turned STEP design data and QIF results into one [knowledge graph](../glossary/k.md#knowledge-graph) and queried it [Kwon et al. 2020](../sources/k/knowledge-graph-as-inspected_kwon_2020.md).
  - It reached measured results from STEP tolerances and found real mismatches between design and inspection data on a NIST test case.
  - It is the only STEP-to-QIF mapping paper the research found.
- A pilot study of model-based against drawing-based definition separates presentation from [machine-readable](../glossary/m.md#machine-readable) [PMI](../glossary/p.md#pmi) [Hedberg et al. 2016b](../sources/t/testing-digital-thread_hedberg_2016.md).
  - The authors report a 74.8 % average cut in total cycle time for the model-based process in three test cases.
- [Mesh](../glossary/t.md#triangle-mesh) and point formats (PLY, OBJ, E57, STL) carry the data but no [metadata](../glossary/m.md#metadata) about the measuring system or process [Geiger et al. 2026](../sources/q/qif-3d-measurement-metadata_geiger_2026.md).
  - The paper stores such data in a database structured on QIF; export to QIF is one-way.

## Image-based result formats

- The [DICOM structured report](../glossary/d.md#dicom-structured-report) template for measurement reports holds coded finding types, numbers with coded units, qualitative evaluations and tracking identifiers [Bridge et al. 2022](../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md).
  - Regions are stored by value as 3D coordinates or by reference to [segmentation](../glossary/s.md#segmentation) images; an image reference ties the result to its source series.
  - The library that writes it enforces the template's constraints in code. Use outside medicine was not shown.
- The [DICOM](../glossary/d.md#dicom) standard itself defines the template and the image objects it refers to [DICOM PS3](../sources/d/dicom-ps3_nema_2026.md).
  - Its CT modules carry [tube voltage](../glossary/t.md#tube-voltage), current, exposure, filter, distances and the voxel geometry.
- No source maps DICOM measurement reports to metrology models.

## Certificates and quality data

- The digital [calibration certificate](../glossary/c.md#calibration-certificate) is an [XML](../glossary/x.md#xml) [schema](../glossary/s.md#schema) with [administrative data](../glossary/a.md#administrative-data), measurement results, an optional comment and an optional embedded document, plus an optional [XML signature](../glossary/d.md#digital-signature) [Physikalisch-Technische Bundesanstalt 2019](../sources/d/dcc-xsd_ptb_2024.md).
  - Results are D-SI quantities; statements carry a reference, a [traceability](../glossary/m.md#metrological-traceability) flag, validity and a [conformity](../glossary/c.md#conformity) value.
- D-SI models any number as value, SI unit and uncertainty, with covariance and coverage regions for vectors and matrices [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md).
- An [ontology](../glossary/o.md#ontology) mirrors D-SI so that values, units and uncertainties can be linked and reasoned over [Jordan et al. 2025](../sources/s/semantic-si-ontology_jordan_2025.md).
  - Turning the schema into the ontology loses the order of lists, which must be modelled explicitly.
- A guide for pressure certificates advises a random UUID as the certificate's identifier, because a laboratory's own number is not globally unique [Bernien et al. 2026](../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md).
  - It lets each result carry its own methods, software and equipment, accepting duplication, so the result stands alone when read again.
- A reference-material document follows the same pattern, with several XML signatures [Prellwitz et al. 2025](../sources/d/digital-reference-material-document_prellwitz_2025.md); integrity and issuer identity are stated as open.
- A [digital certificate of conformity](../glossary/d.md#digital-certificate-of-conformity) is under development for conformity assessment of products [Physikalisch-Technische Bundesanstalt 2026](../sources/d/digital-certificate-of-conformity_ptb_2026.md). Its specification was not opened.
- An [asset administration shell](../glossary/a.md#asset-administration-shell) [submodel](../glossary/s.md#submodel) for quality control in machining holds feature definitions with tolerances, and per measurement the actual value and an in- or out-of-specification result [IDTA 02049](../sources/i/idta-02049-quality-control-machining_idta_2025.md).
  - It can link to raw values or an external file; no uncertainty element per result was found in the text read.

## Forms for people

- The three first-article forms identify the part, list materials and processes, and tabulate each characteristic with its requirement and result [IAQG 2020](../sources/a/as9102-forms_iaqg_2020.md).
  - Every field is marked required, conditionally required or optional; electronic signatures are accepted.
- The American standard for measurement data reporting defines three reporting methods against ASME tolerances [ASME Y14.45](../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md).
  - Per secondary summaries it addresses neither uncertainty nor significant digits. The standard itself was not read.

## Scan and processing metadata

Acquisition formats are on [CT data formats and metadata](../topics/ct-data-formats/README.md); they matter here because a record points to them.

- A [JSON](../glossary/j.md#json) scan description records every parameter with value, unit, standard uncertainty and drift, and flags what the reconstruction knew [WIPANO CTSimU Project 2023](../sources/c/ctsimu-scenario-file-format_bam_2023.md).
- A community schema for lab CT holds source, detector, geometry and reconstruction fields, including measured and reference scaling factors [KIT Data Manager / NFFA-Europe contributors 2025](../sources/l/lab-ct-metadata-schema_kit_2024.md).

## Where the formats stop short

- Uncertainty: optional in QIF, absent from the reporting standard and from the machining submodel's results.
- Decisions: QIF and the certificate use different status lists; only the certificate guide keeps [acceptance limits](../glossary/a.md#acceptance-limit) beside tolerance limits.
- Mapping: no source or code maps QIF results to certificates or to DICOM reports.
- Numbers: D-SI, as used then, lost numeric [resolution](../glossary/r.md#resolution) such as trailing zeros [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md).
- CT: no profile of the DICOM measurement report for industrial CT, and no QIF results writer for CT results.
- Choice: which certificate type, if any, carries a first-article report is open.

## Gaps and open questions

- Overlaps and conflicts among the first-article forms, the reporting standard, QIF results, space-agency report formats and DICOM reports.
- Stable identifiers from CAD through AP242 and QIF to the results; how [authoritative data](../glossary/a.md#authoritative-data) are marked.
- Not read (walled): the main paper on digital representation of [measurement uncertainty](../glossary/m.md#measurement-uncertainty) (Hall and White 2021).

## See also

- [Results data model (stage S)](S-results-data-model.md) — the parent page: what a record holds.
- [Provenance and integrity of result records](result-record-provenance-and-integrity.md) — how a record shows its history and resists change.
- [Report and output formats](../topics/report-formats/README.md) — output and report formats in full.
- [QIF results and statistics](../topics/report-formats/qif-results-and-statistics.md) — the QIF results and statistics documents.
- [First article and approval report forms](../topics/report-formats/fai-and-approval-report-forms.md) — first article and approval report forms.
- [Uncertainty in reports and result formats](../topics/report-formats/uncertainty-in-report-formats.md) — how each format states uncertainty and digits.
- [The digital calibration certificate: concept and structure](../topics/digital-quality-infrastructure/dcc-concept-and-structure.md) — the digital calibration certificate and its structure.
- [The digital SI: values, units and uncertainty for machines](../topics/digital-quality-infrastructure/digital-si-and-units.md) — values, units and uncertainty in machine-readable form.
- [Identifiers for instruments, artefacts and documents](../topics/digital-quality-infrastructure/identifiers-for-instruments-and-documents.md) — identifiers of instruments, artefacts and documents.
- [Characteristic lists and DMIS](../topics/cad-and-pmi-inputs/characteristic-lists-and-dmis.md) — where characteristics are first defined, and how QIF names them.
- [Linking the definition to inspection data](../topics/cad-and-pmi-inputs/definition-to-inspection-links.md) — identifiers that link the definition to inspection data.
- [Acquisition metadata for CT metrology](../topics/ct-data-formats/ct-acquisition-metadata.md) — the scan metadata a record points to.

## Sources

- [ANSI/DMIS 105.3-2016](../sources/d/dmis-5-3_dmsc_2016.md) — ANSI/DMIS 105.3-2016 — Dimensional Measuring Interface Standard (DMIS) 5.3, Dimensional Metrology Standards Consortium; international counterpart ISO 22093:2011 …
- [ASME Y14.45-2021](../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md) — ASME Y14.45-2021 — Measurement Data Reporting
- [Bernien et al. 2026](../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md) — Anleitung zur Nutzung des DCC Schemas für die Erstellung eines digitalen Kalibrierscheins für Druck- und Vakuummessgeräte
- [Bridge et al. 2022](../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md) — Highdicom: A Python library for standardized encoding of image annotations and machine learning model outputs in pathology and radiology
- [Dimensional Metrology Standards Consortium 2018b](../sources/q/qif3-results-statistics-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas QIFResults.xsd, QIFStatistics.xsd, Statistics.xsd, Traceability.xsd, Characteristics.xsd, Units.xsd, with sample …
- [Dimensional Metrology Standards Consortium 2023](../sources/q/qif-4-0-draft_dmsc_2024.md) — QIF 4.0 (draft revision of ANSI/DMSC QIF 3.0-2018 / ISO 23952:2020), status: draft in working group; ANSI submission intended
- [Geiger et al. 2026](../sources/q/qif-3d-measurement-metadata_geiger_2026.md) — Enabling metadata enrichment of 3D measurement data by database-centered storage and exchange through the QIF data format
- [Hedberg et al. 2016b](../sources/t/testing-digital-thread_hedberg_2016.md) — Testing the Digital Thread in Support of Model-Based Manufacturing and Inspection
- [Huang et al. 2016](../sources/q/qif-end-to-end-demo-imts_huang_2016.md) — End-to-end Demonstration of the Quality Information Framework (QIF) Standard at the International Manufacturing Technology Show (IMTS) 2014
- [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md) — SmartCom Digital System of Units (D-SI) Guide for the use of the metadata-format used in metrology for the easy-to-use, safe, harmonised and unambiguous digital transfer …
- [IAQG 2020](../sources/a/as9102-forms_iaqg_2020.md) — 9102 Form 1 (Part Number Accountability), Form 2 (Product Accountability — Materials, Special Processes, and Functional Testing), Form 3 (Characteristic Accountability, …
- [Industrial Digital Twin Association 2025c](../sources/i/idta-02049-quality-control-machining_idta_2025.md) — IDTA 02049 Quality Control for Machining, Version 1.0 (2025-12-02)
- [ISO 10303-219:2007](../sources/i/iso-10303-219_iso_2007.md) — ISO 10303-219:2007 — Industrial automation systems and integration — Product data representation and exchange — Part 219: Application protocol: Dimensional inspection …
- [Jordan et al. 2025](../sources/s/semantic-si-ontology_jordan_2025.md) — The Semantic SI Ontology: Engineering, Alignment, and Validation of a Semantic SI Model
- [KIT Data Manager / NFFA-Europe contributors 2025](../sources/l/lab-ct-metadata-schema_kit_2024.md) — Lab CT metadata schema (JSON Schema draft 2020-12): "lab_CT.json"
- [Kwon et al. 2020](../sources/k/knowledge-graph-as-inspected_kwon_2020.md) — Enriching standards-based digital thread by fusing as-designed and as-inspected data using knowledge graphs
- [NEMA 2026](../sources/d/dicom-ps3_nema_2026.md) — DICOM PS3 2026d — Digital Imaging and Communications in Medicine, Parts 1–22 (notably PS3.3 Information Object Definitions, PS3.5 Data Structures and Encoding, PS3.6 …
- [Physikalisch-Technische Bundesanstalt 2019](../sources/d/dcc-xsd_ptb_2024.md) — DCC — Digital Calibration Certificate XML Schema Definition, version 3.3.0 (dcc.xsd), importing the D-SI schema (https://ptb.de/si/v2.2.1/SI_Format.xsd) and W3C XML …
- [Physikalisch-Technische Bundesanstalt 2026](../sources/d/digital-certificate-of-conformity_ptb_2026.md) — Digital Certificate of Conformity (D-CoC)
- [Prellwitz et al. 2025](../sources/d/digital-reference-material-document_prellwitz_2025.md) — The Digital Reference Material Document: From Paper Certificates to Interoperable Data Objects in Digital Quality Infrastructure
- [Ríos et al. 2020](../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md) — A Review, Focused on Data Transfer Standards, of the Uncertainty Representation in the Digital Twin Context
- [WIPANO CTSimU Project 2023](../sources/c/ctsimu-scenario-file-format_bam_2023.md) — CTSimU Scenario Descriptions — a data format specification in JSON, version 1.2 (2023-09-05)

## Built from

- [areas/T09/digest.md](../../areas/T09/digest.md) — topic 4; gaps
- [overviews/T12.md](../../overviews/T12.md) — § 2.5 row S and source list; § 4.2 "Machine-readable results", "Certificates and units", "Human-readable FAI forms", tools line; § 5.2 "Results (S)"
- [overviews/P0.md](../../overviews/P0.md) — § 3.4 "Results side" and "Nominal side"; § 5.1 block T09 (P0-05, P0-12, P0-03 items)

<!-- referenced-by:start -->
## Referenced by

- [Acquisition metadata for CT metrology](../topics/ct-data-formats/ct-acquisition-metadata.md)
- [Asset administration shell and digital product passports](../topics/digital-quality-infrastructure/asset-administration-shell-and-product-passports.md)
- [Characteristic lists and DMIS](../topics/cad-and-pmi-inputs/characteristic-lists-and-dmis.md)
- [CT and NDT report clauses](../topics/report-formats/ct-and-ndt-report-clauses.md)
- [CT data formats and metadata](../topics/ct-data-formats/README.md)
- [DICONDE and DICOM](../topics/ct-data-formats/diconde-and-dicom.md)
- [Digital and model-based first article inspection](../topics/first-article-inspection/model-based-fai.md)
- [Digital certificates and reports as outputs](../topics/report-formats/digital-certificates-and-reports.md)
- [Digital quality infrastructure](../topics/digital-quality-infrastructure/README.md)
- [First article and approval report forms](../topics/report-formats/fai-and-approval-report-forms.md)
- [First article inspection](../topics/first-article-inspection/README.md)
- [First article records and reports](../topics/first-article-inspection/fai-records-and-reports.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: D](../glossary/d.md)
- [Glossary: K](../glossary/k.md)
- [Glossary: S](../glossary/s.md)
- [Glossary: X](../glossary/x.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Lineage of results formats](../topics/report-formats/results-format-lineage.md)
- [Linking the definition to inspection data](../topics/cad-and-pmi-inputs/definition-to-inspection-links.md)
- [Machine-readable statements of conformity](../topics/digital-quality-infrastructure/machine-readable-conformity-statements.md)
- [Ontologies and semantic approaches for certificates](../topics/digital-quality-infrastructure/ontologies-for-certificates.md)
- [Processing stages](README.md)
- [Provenance and integrity of result records](result-record-provenance-and-integrity.md)
- [QIF on the input side](../topics/cad-and-pmi-inputs/qif-product-definition-and-plans.md)
- [QIF results and statistics](../topics/report-formats/qif-results-and-statistics.md)
- [Raw data and data levels in CT files](../topics/ct-data-formats/raw-data-and-data-levels.md)
- [Report and output formats](../topics/report-formats/README.md)
- [Results data model (stage S)](S-results-data-model.md)
- [Results data model and records](../threads/results-and-records.md)
- [Results from the system software (data level D5)](../data-levels/D5-system-results.md)
- [STEP application protocols](../topics/cad-and-pmi-inputs/step-application-protocols.md)
- [The digital calibration certificate: concept and structure](../topics/digital-quality-infrastructure/dcc-concept-and-structure.md)
- [Uncertainty in reports and result formats](../topics/report-formats/uncertainty-in-report-formats.md)
<!-- referenced-by:end -->

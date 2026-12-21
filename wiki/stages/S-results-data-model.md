[Home](../README.md) › [Stages](README.md) › S — Results data model

# Results data model (stage S)

A result record is what a CT measurement leaves behind: each measured value with its unit and [uncertainty](../glossary/u.md#uncertainty), the decision whether the part conforms, and enough about how the value was made to trust it and repeat it.
This stage asks what such a record must hold, which existing formats could carry it, and how it can be protected against later change.

Previous: [stage R (calibration and verification workflows)](R-calibration-and-verification.md) · Next: none (last stage) · Works on: every data level, [D0 (raw projections)](../data-levels/D0-raw-projections.md) to [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md), and results computed by the system ([D5 (results from the system software)](../data-levels/D5-system-results.md)); the record is the same at every level, but the entry level decides what it can point back to

## In brief

- For a [traceable](../glossary/m.md#metrological-traceability) result, each calibration link must state the measured property, the measuring system, a result with documented uncertainty, and the references used.
- [Machine-readable](../glossary/m.md#machine-readable) formats cover parts of a record: [QIF](../glossary/q.md#qif) for dimensional results, a [DICOM structured report](../glossary/d.md#dicom-structured-report) for image-based measurements, and the [digital calibration certificate](../glossary/d.md#digital-calibration-certificate) with [D-SI](../glossary/d.md#d-si) for calibration data.
- Uncertainty is optional in QIF results and has no [coverage factor](../glossary/c.md#coverage-factor) there; no source maps results from one format to another.
- [Conformity](../glossary/c.md#conformity) is recorded as pass or fail and finer states; one certificate guide keeps tolerance limits and [acceptance limits](../glossary/a.md#acceptance-limit) apart.
- [Provenance](../glossary/p.md#provenance) and [tamper evidence](../glossary/t.md#tamper-evidence) methods exist (signatures inside files, [hash chains](../glossary/h.md#hash-chain), [Merkle tree](../glossary/m.md#merkle-tree) logs, ledgers), but none is specific to CT, and none prevents tampering outright.
- No source signs or archives CT volumes or [projections](../glossary/p.md#projection); no open code writes QIF results for CT.

## What is possible at each data level

- [D0 (raw projections)](../data-levels/D0-raw-projections.md): the record can point to raw projections, scan parameters and one's own reconstruction, the fullest processing history.
- [D1 (corrected projections)](../data-levels/D1-corrected-projections.md): as D0. No source describes how the corrections the system applied are recorded with the export.
- [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md): the record points to the delivered volume and to one's own processing from there.
- [D3 (post-processed volume)](../data-levels/D3-post-processed-volume.md): as D2. No source describes how the system's post-processing is recorded, or treats it as an uncertainty contributor.
- [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md): the record can point only to the system's [mesh](../glossary/t.md#triangle-mesh) or [point cloud](../glossary/p.md#point-cloud), not to [grey values](../glossary/g.md#grey-value).
- [D5 (results from the system software)](../data-levels/D5-system-results.md): no stage runs on the system's own results; they serve only as a comparison during [validation](../glossary/v.md#validation).
  - Comparison practice comes from [interlaboratory comparisons](../glossary/i.md#interlaboratory-comparison) [Carmignato et al. 2011](../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md) [Obaton et al. 2023](../sources/x/xct-comparison-campaign-aluminium_obaton_2023.md).
  - Records of this kind appear in two sources: an image-based measurement report and a ledger of inspection results [Bridge et al. 2022](../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md) [Hafez et al. 2026](../sources/b/bladechain-engine-blade-inspection-traceability_hafez_2026.md).
  - No source describes how to compare a pipeline's results with the system's when the system's processing is unknown.

## What a result record holds

The stage map names four parts: value, uncertainty, [conformity](../glossary/c.md#conformity-assessment) decision, provenance. The sources add the identity of the item and links to evidence.

### Value, unit and uncertainty

- A NIST policy lists what each link of a calibration chain needs: the measured property, a description of the system or standard, a result with documented uncertainty, the references used at its last calibration, and assurance programmes [Possolo et al. 2021b](../sources/m/metrological-traceability-faq-nist-policy_possolo_2021.md).
  - The provider of a result is responsible for its [traceability](../glossary/t.md#traceability), and traceability alone does not make a result fit for purpose.
- In QIF results, a measured number may carry a combined uncertainty and a mean error; both are optional [Ríos et al. 2020](../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md) [Dimensional Metrology Standards Consortium 2018b](../sources/q/qif3-results-statistics-schema_dmsc_2018.md).
- [STEP](../glossary/s.md#step)'s measure schemas carry value and uncertainty qualifiers based on the [GUM](../glossary/g.md#guide-to-the-expression-of-uncertainty-in-measurement) [Ríos et al. 2020](../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md).
- D-SI states an [expanded uncertainty](../glossary/s.md#standard-uncertainty) with coverage factor, probability and distribution, or a [coverage interval](../glossary/c.md#coverage-interval); lists of values can carry a [covariance](../glossary/c.md#covariance) matrix [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md).

### Conformity decision

- QIF gives each characteristic a status: PASS, FAIL, REWORK, SYSERROR, INDETERMINATE, NOT_ANALYZED and others [Dimensional Metrology Standards Consortium 2018b](../sources/q/qif3-results-statistics-schema_dmsc_2018.md).
- The certificate [schema](../glossary/s.md#schema)'s statements carry a conformity value: pass, fail, conditionalPass, conditionalFail, noPass, noFail [Physikalisch-Technische Bundesanstalt 2019](../sources/d/dcc-xsd_ptb_2024.md).
- A German guide for pressure certificates records the [decision rule](../glossary/d.md#decision-rule) as text, a pass or fail per point, and both tolerance limits and the guard-banded acceptance limits [Bernien et al. 2026](../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md).
- The [first article inspection](../glossary/f.md#first-article-inspection) form lists each [characteristic](../glossary/c.md#characteristic) with its requirement and result [IAQG 2020](../sources/a/as9102-forms_iaqg_2020.md).
  - Automated results may be referenced as pass or fail if they trace clearly to characteristic numbers; for a [positional tolerance](../glossary/p.md#position-tolerance) the actual value must be shown.
- Combining many decisions on one part is on [Conformity decisions across many characteristics](conformity-decisions-many-characteristics.md).

### Identity of the item and the characteristic

- QIF results link each measured characteristic by identifiers to its definition in the plan, with [persistent identifiers](../glossary/p.md#persistent-identifier) across files [Dimensional Metrology Standards Consortium 2018b](../sources/q/qif3-results-statistics-schema_dmsc_2018.md).
  - The traceability block names organisations, order and report numbers, inspection scope, software, operator and times.
- A joint STEP and QIF practice carries persistent [UUIDs](../glossary/u.md#uuid) from the design model to the results [CAx Implementor Forum and Digital Metrology… 2026](../sources/r/rp-cross-domain-exchange-downstream_caxif_2026.md).
  - It recommends UUIDs that can be regenerated from part, serial number and entity, and notes that several QIF applications use random ones.
- A demonstration of the QIF chain lists the plan's [bill of characteristics](../glossary/b.md#bill-of-characteristics) with UUIDs, designators and links to features and [datums](../glossary/d.md#datum) [Huang et al. 2016](../sources/q/qif-end-to-end-demo-imts_huang_2016.md).

### Links to evidence and processing

- An inspection ledger record carries the detector model name and version, [defects](../glossary/d.md#defect) with confidence per defect, the overall result, the inspector, the organisation and a [time stamp](../glossary/t.md#time-stamp) [Hafez et al. 2026](../sources/b/bladechain-engine-blade-inspection-traceability_hafez_2026.md).
  - The images are stored elsewhere and bound to the record by their [hash](../glossary/h.md#hash).
- A [DICOM](../glossary/d.md#dicom) measurement report stores regions of interest by value or by reference to a [segmentation](../glossary/s.md#segmentation), and references the source images [Bridge et al. 2022](../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md).
- Scan descriptions can carry each parameter with unit, [standard uncertainty](../glossary/s.md#standard-uncertainty) and drift [WIPANO CTSimU Project 2023](../sources/c/ctsimu-scenario-file-format_bam_2023.md); one lab CT schema has measured and reference scaling factors [KIT Data Manager / NFFA-Europe contributors 2025](../sources/l/lab-ct-metadata-schema_kit_2024.md). See [Acquisition metadata for CT metrology](../topics/ct-data-formats/ct-acquisition-metadata.md).

## Formats and records

Details are on [Formats for result records](result-record-formats.md); the formats themselves are on [Report and output formats](../topics/report-formats/README.md) and [Digital quality infrastructure](../topics/digital-quality-infrastructure/README.md).

- Dimensional results: QIF results and statistics; STEP's inspection protocol; DMIS output; a STEP-plus-QIF [knowledge graph](../glossary/k.md#knowledge-graph).
- Image-based results: the DICOM measurement report, of medical origin.
- Calibration and conformity: the digital [calibration certificate](../glossary/c.md#calibration-certificate) with D-SI, its [ontology](../glossary/o.md#ontology), reference-material and conformity-certificate variants.
- Production data: an [asset administration shell](../glossary/a.md#asset-administration-shell) [submodel](../glossary/s.md#submodel) for quality control in machining.
- Forms for people: the first-article forms and an American standard for reporting measurement data.
- Where they stop short: optional or absent uncertainty, no mapping between formats, and no process [metadata](../glossary/m.md#metadata) in mesh and point formats.

## Provenance and integrity

Details are on [Provenance and integrity of result records](result-record-provenance-and-integrity.md); archival is on [Archiving quality and measurement records](../topics/reproducibility-and-archival/quality-and-measurement-record-archiving.md).

- A scoping study finds that traceability chains already [express](../glossary/e.md#express) provenance, but provenance techniques have little uptake in industrial metrology [Cheney et al. 2021](../sources/p/provenance-curation-quality-metrology_cheney_2021.md).
- W3C PROV and workflow-run profiles describe who did what to which data [Moreau et al. 2013](../sources/p/prov-data-model_w3c_2013.md) [Leo et al. 2024](../sources/w/workflow-run-provenance-ro-crate_leo_2024.md).
- Integrity methods: [signatures](../glossary/d.md#digital-signature) inside STEP and QIF files; hash chains; tree and Merkle logs; [transparency services](../glossary/t.md#transparency-service); [ledgers](../glossary/b.md#blockchain).
- Each integrity source states tamper evidence, not tamper resistance; several need an outside anchor or trust root.

## Open-source tools

- Results and certificates: [QIF bindings and samples](../software/qif-bindings-and-samples.md) (BSL-1.0), [qif-validation-tools](../software/qif-validation-tools.md) (BSL-1.0), [DCC XSD](../software/dcc-xsd.md) (LGPL-3.0), [GEMIMEG tool](../software/gemimeg-tool.md) (EUPL-1.2; its web application is not public), [DCC ontology and SI Digital Framework data](../software/dcc-ontology-and-si-digital-framework-data.md) (CC-BY-4.0; CC-BY-3.0-IGO).
- [Eclipse BaSyx Python SDK](../software/eclipse-basyx-python-sdk.md) (MIT) for asset administration shells; [highdicom](../software/highdicom.md) (MIT) for DICOM reports.
- Provenance and packaging: [prov](../software/prov.md) (MIT), [ro-crate-py](../software/ro-crate-py.md) (Apache-2.0), [in-toto](../software/in-toto.md) (Apache-2.0; not designed for measurement records).
- Acquisition metadata: [NXtomomill](../software/nxtomomill.md) (MIT) and the CTSimU scenario files.
- Author code named in papers, licence not checked: a signing toolkit and a hash-chain library.
- Not found as open code: a QIF results writer for CT; a DICOM measurement report for industrial CT; converters between QIF, certificates and asset shells; signing and time-stamping tools beyond in-toto (not searched in depth).

## Uncertainty

- What the stage carries: the uncertainty that [stage Q (uncertainty)](Q-uncertainty.md) produced, in whatever field the chosen format offers.
- Where the chain breaks:
  - QIF leaves uncertainty optional and states no coverage factor [Dimensional Metrology Standards Consortium 2018b](../sources/q/qif3-results-statistics-schema_dmsc_2018.md).
  - The American reporting standard does not address uncertainty or significant digits [ASME Y14.45](../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md).
  - The machining submodel has no uncertainty element per result in the text read [IDTA 02049](../sources/i/idta-02049-quality-control-machining_idta_2025.md).
  - D-SI, as used then, did not keep numeric [resolution](../glossary/r.md#resolution) such as trailing zeros [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md).
  - How uncertainty is stated in first-article records is an open question.

## Gaps and open questions

- No source or code maps QIF results to certificates with D-SI, or to DICOM reports; the web search found only vendor pages, which were not used.
- No source on signing or archiving CT volumes or projection sets, or on error bounds of [lossy compression](../glossary/l.md#lossy-compression) for measurement data.
- Which certificate type, if any, carries a first-article report.
- Overlaps and conflicts among the first-article forms, the reporting standard, QIF results, space-agency report formats and DICOM reports.
- Not read (walled): the main paper on digital representation of [measurement uncertainty](../glossary/m.md#measurement-uncertainty) (Hall and White 2021), and a 2025 paper on provenance and traceability.

## See also

- [Results data model and records](../threads/results-and-records.md) — the cross-cutting story of results and records.
- [QIF results and statistics](../topics/report-formats/qif-results-and-statistics.md) and [Uncertainty in reports and result formats](../topics/report-formats/uncertainty-in-report-formats.md) — QIF results, and uncertainty in formats.
- [Digital certificates and reports as outputs](../topics/report-formats/digital-certificates-and-reports.md) and [Machine-readable statements of conformity](../topics/digital-quality-infrastructure/machine-readable-conformity-statements.md) — certificates as outputs, with decisions.
- [Linking the definition to inspection data](../topics/cad-and-pmi-inputs/definition-to-inspection-links.md) — identifiers from design to result.
- [Reproducibility and archival](../topics/reproducibility-and-archival/README.md) — archival in depth.
- [Uncertainty (stage Q)](Q-uncertainty.md) — where the uncertainty comes from.
- [Conformity decisions across many characteristics](conformity-decisions-many-characteristics.md) — decisions over many characteristics.
- [First article inspection](../topics/first-article-inspection/README.md) — the process that consumes the record.

## Sources

- [ASME Y14.45-2021](../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md) — ASME Y14.45-2021 — Measurement Data Reporting
- [Bernien et al. 2026](../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md) — Anleitung zur Nutzung des DCC Schemas für die Erstellung eines digitalen Kalibrierscheins für Druck- und Vakuummessgeräte
- [Bridge et al. 2022](../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md) — Highdicom: A Python library for standardized encoding of image annotations and machine learning model outputs in pathology and radiology
- [Carmignato et al. 2011](../sources/f/first-intercomparison-ct-dimensional_carmignato_2011.md) — First international intercomparison of computed tomography systems for dimensional metrology
- [CAx Implementor Forum and Digital Metrology… 2026](../sources/r/rp-cross-domain-exchange-downstream_caxif_2026.md) — Recommended Practices for Cross-Domain Exchange for Downstream Uses
- [Cheney et al. 2021](../sources/p/provenance-curation-quality-metrology_cheney_2021.md) — Data provenance, curation and quality in metrology
- [DCC ontology and SI Digital Framework data](../software/dcc-ontology-and-si-digital-framework-data.md)
- [DCC XSD](../software/dcc-xsd.md)
- [Dimensional Metrology Standards Consortium 2018b](../sources/q/qif3-results-statistics-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas QIFResults.xsd, QIFStatistics.xsd, Statistics.xsd, Traceability.xsd, Characteristics.xsd, Units.xsd, with sample …
- [Eclipse BaSyx Python SDK](../software/eclipse-basyx-python-sdk.md)
- [GEMIMEG tool](../software/gemimeg-tool.md)
- [Hafez et al. 2026](../sources/b/bladechain-engine-blade-inspection-traceability_hafez_2026.md) — A Blockchain-based Traceability System for AI-Driven Engine Blade Inspection ("BladeChain")
- [highdicom](../software/highdicom.md)
- [Huang et al. 2016](../sources/q/qif-end-to-end-demo-imts_huang_2016.md) — End-to-end Demonstration of the Quality Information Framework (QIF) Standard at the International Manufacturing Technology Show (IMTS) 2014
- [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md) — SmartCom Digital System of Units (D-SI) Guide for the use of the metadata-format used in metrology for the easy-to-use, safe, harmonised and unambiguous digital transfer …
- [IAQG 2020](../sources/a/as9102-forms_iaqg_2020.md) — 9102 Form 1 (Part Number Accountability), Form 2 (Product Accountability — Materials, Special Processes, and Functional Testing), Form 3 (Characteristic Accountability, …
- [in-toto](../software/in-toto.md)
- [Industrial Digital Twin Association 2025c](../sources/i/idta-02049-quality-control-machining_idta_2025.md) — IDTA 02049 Quality Control for Machining, Version 1.0 (2025-12-02)
- [KIT Data Manager / NFFA-Europe contributors 2025](../sources/l/lab-ct-metadata-schema_kit_2024.md) — Lab CT metadata schema (JSON Schema draft 2020-12): "lab_CT.json"
- [Leo et al. 2024](../sources/w/workflow-run-provenance-ro-crate_leo_2024.md) — Recording provenance of workflow runs with RO-Crate
- [Moreau et al. 2013](../sources/p/prov-data-model_w3c_2013.md) — PROV-DM: The PROV Data Model
- [NXtomomill](../software/nxtomomill.md)
- [Obaton et al. 2023](../sources/x/xct-comparison-campaign-aluminium_obaton_2023.md) — Dimensional XCT comparison campaign on an aluminium object
- [Physikalisch-Technische Bundesanstalt 2019](../sources/d/dcc-xsd_ptb_2024.md) — DCC — Digital Calibration Certificate XML Schema Definition, version 3.3.0 (dcc.xsd), importing the D-SI schema (https://ptb.de/si/v2.2.1/SI_Format.xsd) and W3C XML …
- [Possolo et al. 2021b](../sources/m/metrological-traceability-faq-nist-policy_possolo_2021.md) — Metrological Traceability: Frequently Asked Questions and NIST Policy
- [prov](../software/prov.md)
- [QIF bindings and samples](../software/qif-bindings-and-samples.md)
- [qif-validation-tools](../software/qif-validation-tools.md)
- [ro-crate-py](../software/ro-crate-py.md)
- [Ríos et al. 2020](../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md) — A Review, Focused on Data Transfer Standards, of the Uncertainty Representation in the Digital Twin Context
- [WIPANO CTSimU Project 2023](../sources/c/ctsimu-scenario-file-format_bam_2023.md) — CTSimU Scenario Descriptions — a data format specification in JSON, version 1.2 (2023-09-05)

## Built from

- [AREAS.md](../../AREAS.md) — "Data levels" table; stage map row S; scope note for the proposed area on record integrity
- [areas/T09/digest.md](../../areas/T09/digest.md) — overview; topics 4–6; data levels per method; gaps; saturation; blocked leads
- [overviews/T12.md](../../overviews/T12.md) — § 2.5 row S, row notes and the "S:" source list; § 2.6; § 3.3 step 14; § 3.4 step 10; § 3.5 step 9; § 4.2; § 5.2 "Results (S)"; § 5.4; § 6
- [overviews/P0.md](../../overviews/P0.md) — § 3.4 "Results side" and "Nominal side"; § 3.8; § 4 block T09 (S bearing); § 5.1 block T09; disposition of P0-21
- [areas/T11/digest.md](../../areas/T11/digest.md) — tool table; topic "Records S"; not-found list

<!-- referenced-by:start -->
## Referenced by

- [Asset administration shell and digital product passports](../topics/digital-quality-infrastructure/asset-administration-shell-and-product-passports.md)
- [CAD and PMI inputs](../topics/cad-and-pmi-inputs/README.md)
- [Calibration and verification workflows (stage R)](R-calibration-and-verification.md)
- [Characteristic lists and DMIS](../topics/cad-and-pmi-inputs/characteristic-lists-and-dmis.md)
- [Conformity decisions across many characteristics](conformity-decisions-many-characteristics.md)
- [Corrected projections (data level D1)](../data-levels/D1-corrected-projections.md)
- [CT data formats and metadata](../topics/ct-data-formats/README.md)
- [Defects by material and process](../topics/defects-by-material-and-process/README.md)
- [Digital quality infrastructure](../topics/digital-quality-infrastructure/README.md)
- [Dimensional evaluation (stage N)](N-dimensional-evaluation.md)
- [Disagreements between sources, and key years](../about/source-disagreements-and-key-years.md)
- [First article inspection](../topics/first-article-inspection/README.md)
- [Formats for result records](result-record-formats.md)
- [Gaps by processing stage](../threads/gaps-by-stage.md)
- [Glossary: P](../glossary/p.md)
- [Linking the definition to inspection data](../topics/cad-and-pmi-inputs/definition-to-inspection-links.md)
- [Machine-readable statements of conformity](../topics/digital-quality-infrastructure/machine-readable-conformity-statements.md)
- [Measurement uncertainty and conformity](../topics/uncertainty-and-conformity/README.md)
- [Overview](../start/overview.md)
- [Pipeline from D2, steps 8 to 14](../data-levels/pipeline-from-d2-steps-8-to-14.md)
- [Post-processed volume (data level D3)](../data-levels/D3-post-processed-volume.md)
- [Processing stages](README.md)
- [Provenance and integrity of result records](result-record-provenance-and-integrity.md)
- [Provenance, identifiers and signatures](../threads/provenance-and-identifiers.md)
- [Raw projections (data level D0)](../data-levels/D0-raw-projections.md)
- [Reconstructed volume (data level D2)](../data-levels/D2-reconstructed-volume.md)
- [Reference-material documents, conformity certificates and test reports](../topics/digital-quality-infrastructure/reference-material-and-conformity-documents.md)
- [Report and output formats](../topics/report-formats/README.md)
- [Reproducibility and archival](../topics/reproducibility-and-archival/README.md)
- [Results data model and records](../threads/results-and-records.md)
- [Results from the system software (data level D5)](../data-levels/D5-system-results.md)
- [Surface mesh or point cloud (data level D4)](../data-levels/D4-surface-mesh.md)
- [The processing pipeline](../start/pipeline.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../threads/tolerancing-and-cad-inputs.md)
- [Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md)
- [Uncertainty (stage Q)](Q-uncertainty.md)
- [Uncertainty from end to end](../threads/uncertainty-end-to-end.md)
- [Workflow provenance and research objects](../topics/reproducibility-and-archival/workflow-provenance-and-research-objects.md)
<!-- referenced-by:end -->

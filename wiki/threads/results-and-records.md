[Home](../README.md) › [Threads](README.md) › Results data model and records

# Results data model and records

An inspection ends in a record: each measured value with its [uncertainty](../glossary/m.md#measurement-uncertainty) and verdict, tied to the requirement it answers, kept, signed and readable for years.
This page follows that record through the pipeline and the background topics, from what a result must carry to the formats, certificates, signatures and archives the research found.

## In brief

- A [traceable](../glossary/m.md#metrological-traceability) result names the measured property, the measuring system, a value with a documented [uncertainty](../glossary/u.md#uncertainty) and the references used.
- [Machine-readable](../glossary/m.md#machine-readable) formats each cover part of a record: [QIF](../glossary/q.md#qif) for dimensional results, the [DICOM structured report](../glossary/d.md#dicom-structured-report) for image-based measurements, the [digital calibration certificate](../glossary/d.md#digital-calibration-certificate) with [D-SI](../glossary/d.md#d-si) for calibration data.
- First-article and approval forms are made for people and have no place for uncertainty.
- No source maps a result from one format to another, and no open code writes QIF results for CT.
- Signatures, [time stamps](../glossary/t.md#time-stamp) and append-only logs give [tamper evidence](../glossary/t.md#tamper-evidence), not tamper resistance; none of the sources is about CT data.
- Retention periods run from the life of the part plus a year to decades.

## What a result must carry

[stage S (results data model)](../stages/S-results-data-model.md) sets out the content of a result record: value, uncertainty, [conformity](../glossary/c.md#conformity) decision and [provenance](../glossary/p.md#provenance).
For [traceability](../glossary/t.md#traceability) each link of the chain must state the measured property, the measuring system, a result with a documented uncertainty and the references used [Possolo et al. 2021b](../sources/m/metrological-traceability-faq-nist-policy_possolo_2021.md).
The [decision rule](../glossary/d.md#decision-rule) behind a pass or fail must be named; see [Reports of laboratories and inspection bodies](../topics/report-formats/laboratory-and-inspection-body-reports.md) and, for the decision itself, [Uncertainty from end to end](uncertainty-end-to-end.md).

[First article inspection](../topics/first-article-inspection/README.md) adds what the inspection gate asks: every characteristic numbered and reported in drawing units, with the measuring method.
[First article records and reports](../topics/first-article-inspection/fai-records-and-reports.md) gives the aerospace three-form report [AS9102 forms](../sources/a/as9102-forms_iaqg_2020.md) and the automotive package; [Measuring and recording results in first article inspection](../topics/first-article-inspection/fai-measurement-and-results.md) gives how values are entered.
An American standard sets three methods for reporting actual values against ASME tolerances and, per secondary summaries, does not address uncertainty [ASME Y14.45](../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md).

## Machine-readable result formats

[Report and output formats](../topics/report-formats/README.md) covers the results side; its key pages are [QIF results and statistics](../topics/report-formats/qif-results-and-statistics.md), [Lineage of results formats](../topics/report-formats/results-format-lineage.md) and [Uncertainty in reports and result formats](../topics/report-formats/uncertainty-in-report-formats.md).

- QIF results link each measured value to its [characteristic](../glossary/c.md#characteristic); the uncertainty is optional and has no [coverage factor](../glossary/c.md#coverage-factor) [Dimensional Metrology Standards Consortium 2018b](../sources/q/qif3-results-statistics-schema_dmsc_2018.md). A 4.0 draft exists [Dimensional Metrology Standards Consortium 2023](../sources/q/qif-4-0-draft_dmsc_2024.md).
- STEP has a protocol for inspection results [ISO 10303-219 (AP219)](../sources/i/iso-10303-219_iso_2007.md); [DMIS](../glossary/d.md#dmis) has an output part [DMIS 5.3](../sources/d/dmis-5-3_dmsc_2016.md), behind a registration wall.
- The DICOM measurement report ties measurements to image regions, with coded units [DICOM PS3](../sources/d/dicom-ps3_nema_2026.md) [Bridge et al. 2022](../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md).
- STEP and QIF data have been joined in a [knowledge graph](../glossary/k.md#knowledge-graph) of the inspected part [Kwon et al. 2020](../sources/k/knowledge-graph-as-inspected_kwon_2020.md).
- Mesh and point formats carry no process [metadata](../glossary/m.md#metadata) [Geiger et al. 2026](../sources/q/qif-3d-measurement-metadata_geiger_2026.md).

[stage S (results data model)](../stages/S-results-data-model.md) and its sub-page [Formats for result records](../stages/result-record-formats.md) place these side by side; [Uncertainty from end to end](uncertainty-end-to-end.md) follows the uncertainty field.

## Certificates and conformity statements

[Digital quality infrastructure](../topics/digital-quality-infrastructure/README.md) holds the certificate side.
The certificate [schema](../glossary/s.md#schema) [DCC schema](../sources/d/dcc-xsd_ptb_2024.md) writes values in D-SI, with [expanded uncertainty](../glossary/s.md#standard-uncertainty) and [covariance](../glossary/c.md#covariance) [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md); the SI is also published as an [ontology](../glossary/o.md#ontology) [Jordan et al. 2025](../sources/s/semantic-si-ontology_jordan_2025.md).
One certificate guide writes the decision rule, the tolerance and [acceptance limits](../glossary/a.md#acceptance-limit) and a pass or fail per point [Bernien et al. 2026](../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md); see [Machine-readable statements of conformity](../topics/digital-quality-infrastructure/machine-readable-conformity-statements.md).

The same pattern exists for reference materials [Prellwitz et al. 2025](../sources/d/digital-reference-material-document_prellwitz_2025.md) and for [certificates of conformity](../glossary/c.md#certificate-of-conformance) [Physikalisch-Technische Bundesanstalt 2026](../sources/d/digital-certificate-of-conformity_ptb_2026.md).
An [asset administration shell](../glossary/a.md#asset-administration-shell) [submodel](../glossary/s.md#submodel) holds quality-control data for machining [Industrial Digital Twin Association 2025c](../sources/i/idta-02049-quality-control-machining_idta_2025.md).
[Digital certificates and reports as outputs](../topics/report-formats/digital-certificates-and-reports.md) states that no source makes a [first article](../glossary/f.md#first-article-inspection) report or a CT result into one of these formats.

## Acquisition data that a record points to

[CT data formats and metadata](../topics/ct-data-formats/README.md) holds the scan side of the record; see [Acquisition metadata for CT metrology](../topics/ct-data-formats/ct-acquisition-metadata.md).
A lab-CT metadata schema [KIT Data Manager / NFFA-Europe contributors 2025](../sources/l/lab-ct-metadata-schema_kit_2024.md) and the CTSimU scenario format [WIPANO CTSimU Project 2023](../sources/c/ctsimu-scenario-file-format_bam_2023.md) describe the scan; [NXtomo](../glossary/n.md#nxtomo) files carry the [projections](../glossary/p.md#projection) [NeXus International Advisory Committee 2026b](../sources/n/nxtomo-application-definition_niac_2026.md).
See [Acquisition metadata for CT metrology](../topics/ct-data-formats/ct-acquisition-metadata.md) and [Archiving CT data](../topics/ct-data-formats/ct-data-archival.md).

## Provenance and integrity

- Who did what to which data: W3C PROV [Moreau et al. 2013](../sources/p/prov-data-model_w3c_2013.md), workflow-run packages [Leo et al. 2024](../sources/w/workflow-run-provenance-ro-crate_leo_2024.md) and [preservation metadata](../glossary/p.md#preservation-metadata) [PREMIS](../sources/p/premis-data-dictionary-v3_premis_2015.md).
- A scoping study found provenance techniques little used in industrial metrology [Cheney et al. 2021](../sources/p/provenance-curation-quality-metrology_cheney_2021.md).
- Signatures can sit inside STEP or QIF files as [X.509 certificates](../glossary/x.md#x509-certificate) [Hedberg et al. 2016a](../sources/e/embedding-x509-certificates-3d-models_hedberg_2016.md); XML documents use [XAdES](../glossary/x.md#xades) [ETSI EN 319 132-1](../sources/x/xades-baseline-signatures-en-319-132-1_etsi_2024.md) and RFC 3161 time stamps [RFC 3161](../sources/t/time-stamp-protocol-rfc3161_adams_2001.md).
- Append-only structures: [hash chains](../glossary/h.md#hash-chain) and tree logs [Crosby & Wallach 2009](../sources/t/tamper-evident-logging-data-structures_crosby_2009.md), [Merkle tree](../glossary/m.md#merkle-tree) logs [Laurie et al. 2021](../sources/m/merkle-log-certificate-transparency-v2_laurie_2021.md), [transparency services](../glossary/t.md#transparency-service) [Birkholz et al. 2026](../sources/s/scitt-architecture-transparent-supply-chains_birkholz_2026.md) and an evidence layer for audits [Nakrani 2026](../sources/a/auditweave-tamper-evident-evidence-layer_nakrani_2026.md).
- Every integrity source states tamper evidence, not tamper resistance, and none is about CT.
- [Provenance and integrity of result records](../stages/result-record-provenance-and-integrity.md) has the detail; identifiers and signing across the whole chain are on [Provenance, identifiers and signatures](provenance-and-identifiers.md).

## Records, signatures and retention

[Electronic records, signatures and data integrity](../topics/report-formats/electronic-records-and-data-integrity.md) holds the rules for regulated records: validated systems, [audit trails](../glossary/a.md#audit-trail) and signatures that cannot be copied off [21 CFR Part 11](../sources/c/cfr21-part11-electronic-records_fda_2026.md).
An [accreditation](../glossary/a.md#accreditation) guide asks [inspection bodies](../glossary/i.md#inspection-body) to keep the data that let a result be reproduced [G-ENAC-24](../sources/d/data-integrity-guide-g-enac-24_enac_2022.md).
[Archiving quality and measurement records](../topics/reproducibility-and-archival/quality-and-measurement-record-archiving.md) and [Keeping the evidential value of archived records](../topics/reproducibility-and-archival/evidential-value-over-time.md) cover how long records stay usable and credible.

[Retention periods](../glossary/r.md#retention-period) as stated: production approval records for the part's active life plus one year, plus 50 years for one end customer; [master samples](../glossary/m.md#master-sample) for the programme life plus three years [Astemo Americas 2026](../sources/s/supplier-development-manual-section-02_astemo_2026.md).
[First article records and reports](../topics/first-article-inspection/fai-records-and-reports.md) lists the other periods the sources give.

## Tools

- Results and plans: [QIF bindings and samples](../software/qif-bindings-and-samples.md) and [qif-validation-tools](../software/qif-validation-tools.md) (BSL-1.0).
- Certificates: [DCC XSD](../software/dcc-xsd.md) (LGPL-3.0), [GEMIMEG tool](../software/gemimeg-tool.md) (EUPL-1.2), [DCC ontology and SI Digital Framework data](../software/dcc-ontology-and-si-digital-framework-data.md) (CC-BY).
- Administration shell and provenance: [Eclipse BaSyx Python SDK](../software/eclipse-basyx-python-sdk.md) (MIT), [prov](../software/prov.md) (MIT), [ro-crate-py](../software/ro-crate-py.md) and [in-toto](../software/in-toto.md) (Apache-2.0).
- Image reports and acquisition metadata: [highdicom](../software/highdicom.md) and [NXtomomill](../software/nxtomomill.md) (MIT).
- Not found: a QIF results writer for CT, a DICOM structured report profile for industrial CT, converters between QIF, certificate and shell identifiers.

## Gaps and open questions

- No mapping between QIF results, certificate and D-SI values, and DICOM reports.
- D-SI lost numeric [resolution](../glossary/r.md#resolution) in use; the paper on this was blocked.
- No source on signing or archiving CT volumes or projections, or on error bounds for [lossy compression](../glossary/l.md#lossy-compression) of measurement data.
- Which certificate type, if any, carries a [first article](../glossary/f.md#first-article) report; how uncertainty is stated in first article records.
- How the [human-readable forms](../glossary/h.md#human-readable-form), QIF results, space-sector document definitions and DICOM reports overlap or conflict.
- Signing and time-stamping tools were not searched in depth.

## See also

- [Results data model (stage S)](../stages/S-results-data-model.md) — the stage page.
- [Provenance, identifiers and signatures](provenance-and-identifiers.md) — identifiers from CAD to result, and signing.
- [Uncertainty from end to end](uncertainty-end-to-end.md) — where the uncertainty in the record comes from.
- [First article and approval report forms](../topics/report-formats/fai-and-approval-report-forms.md) — the forms people fill in.

## Sources

- [21 CFR Part 11](../sources/c/cfr21-part11-electronic-records_fda_2026.md) — US FDA. 21 — CFR Part 11 Electronic Records; Electronic Signatures
- [Adams et al. 2001](../sources/t/time-stamp-protocol-rfc3161_adams_2001.md) — Internet X.509 Public Key Infrastructure Time-Stamp Protocol (TSP)
- [ANSI/DMIS 105.3-2016](../sources/d/dmis-5-3_dmsc_2016.md) — ANSI/DMIS 105.3-2016 — Dimensional Measuring Interface Standard (DMIS) 5.3, Dimensional Metrology Standards Consortium; international counterpart ISO 22093:2011 …
- [ASME Y14.45-2021](../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md) — ASME Y14.45-2021 — Measurement Data Reporting
- [Astemo Americas 2026](../sources/s/supplier-development-manual-section-02_astemo_2026.md) — Quality Assurance Supplier Manual, Section 2 — Supplier Development (Issue 27, 2026-01-11)
- [Bernien et al. 2026](../sources/d/dcc-pressure-vacuum-dkd-e-6-1_bernien_2026.md) — Anleitung zur Nutzung des DCC Schemas für die Erstellung eines digitalen Kalibrierscheins für Druck- und Vakuummessgeräte
- [Birkholz et al. 2026](../sources/s/scitt-architecture-transparent-supply-chains_birkholz_2026.md) — An Architecture for Trustworthy and Transparent Digital Supply Chains (SCITT)
- [Bridge et al. 2022](../sources/h/highdicom-python-library-dicom-annotations_bridge_2021.md) — Highdicom: A Python library for standardized encoding of image annotations and machine learning model outputs in pathology and radiology
- [Cheney et al. 2021](../sources/p/provenance-curation-quality-metrology_cheney_2021.md) — Data provenance, curation and quality in metrology
- [Crosby & Wallach 2009](../sources/t/tamper-evident-logging-data-structures_crosby_2009.md) — Efficient Data Structures for Tamper-Evident Logging
- [DCC ontology and SI Digital Framework data](../software/dcc-ontology-and-si-digital-framework-data.md)
- [DCC XSD](../software/dcc-xsd.md)
- [Dimensional Metrology Standards Consortium 2018b](../sources/q/qif3-results-statistics-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas QIFResults.xsd, QIFStatistics.xsd, Statistics.xsd, Traceability.xsd, Characteristics.xsd, Units.xsd, with sample …
- [Dimensional Metrology Standards Consortium 2023](../sources/q/qif-4-0-draft_dmsc_2024.md) — QIF 4.0 (draft revision of ANSI/DMSC QIF 3.0-2018 / ISO 23952:2020), status: draft in working group; ANSI submission intended
- [Eclipse BaSyx Python SDK](../software/eclipse-basyx-python-sdk.md)
- [ENAC 2022](../sources/d/data-integrity-guide-g-enac-24_enac_2022.md) — G-ENAC-24 Guía para el aseguramiento de la integridad de datos, Rev. 4, marzo 2022, Serie 0 (English: Guide to assuring data integrity)
- [ETSI EN 319c](../sources/x/xades-baseline-signatures-en-319-132-1_etsi_2024.md) — ETSI EN 319 — 132-1 V1.3.1
- [Geiger et al. 2026](../sources/q/qif-3d-measurement-metadata_geiger_2026.md) — Enabling metadata enrichment of 3D measurement data by database-centered storage and exchange through the QIF data format
- [GEMIMEG tool](../software/gemimeg-tool.md)
- [Hedberg et al. 2016a](../sources/e/embedding-x509-certificates-3d-models_hedberg_2016.md) — Embedding X.509 Digital Certificates in Three-Dimensional Models for Authentication, Authorization, and Traceability of Product Data
- [highdicom](../software/highdicom.md)
- [Hutzschenreuter et al. 2020](../sources/d/dsi-guide_hutzschenreuter_2020.md) — SmartCom Digital System of Units (D-SI) Guide for the use of the metadata-format used in metrology for the easy-to-use, safe, harmonised and unambiguous digital transfer …
- [IAQG 2020](../sources/a/as9102-forms_iaqg_2020.md) — 9102 Form 1 (Part Number Accountability), Form 2 (Product Accountability — Materials, Special Processes, and Functional Testing), Form 3 (Characteristic Accountability, …
- [in-toto](../software/in-toto.md)
- [Industrial Digital Twin Association 2025c](../sources/i/idta-02049-quality-control-machining_idta_2025.md) — IDTA 02049 Quality Control for Machining, Version 1.0 (2025-12-02)
- [ISO 10303-219:2007](../sources/i/iso-10303-219_iso_2007.md) — ISO 10303-219:2007 — Industrial automation systems and integration — Product data representation and exchange — Part 219: Application protocol: Dimensional inspection …
- [Jordan et al. 2025](../sources/s/semantic-si-ontology_jordan_2025.md) — The Semantic SI Ontology: Engineering, Alignment, and Validation of a Semantic SI Model
- [KIT Data Manager / NFFA-Europe contributors 2025](../sources/l/lab-ct-metadata-schema_kit_2024.md) — Lab CT metadata schema (JSON Schema draft 2020-12): "lab_CT.json"
- [Kwon et al. 2020](../sources/k/knowledge-graph-as-inspected_kwon_2020.md) — Enriching standards-based digital thread by fusing as-designed and as-inspected data using knowledge graphs
- [Laurie et al. 2021](../sources/m/merkle-log-certificate-transparency-v2_laurie_2021.md) — Certificate Transparency Version 2.0
- [Leo et al. 2024](../sources/w/workflow-run-provenance-ro-crate_leo_2024.md) — Recording provenance of workflow runs with RO-Crate
- [Moreau et al. 2013](../sources/p/prov-data-model_w3c_2013.md) — PROV-DM: The PROV Data Model
- [Nakrani 2026](../sources/a/auditweave-tamper-evident-evidence-layer_nakrani_2026.md) — AuditWeave: A Tamper-Evident, Auditor-Navigable Evidence Layer for AI-Assisted and Data-Transformation Workflows
- [NEMA 2026](../sources/d/dicom-ps3_nema_2026.md) — DICOM PS3 2026d — Digital Imaging and Communications in Medicine, Parts 1–22 (notably PS3.3 Information Object Definitions, PS3.5 Data Structures and Encoding, PS3.6 …
- [NeXus International Advisory Committee 2026b](../sources/n/nxtomo-application-definition_niac_2026.md) — NXtomo (X-ray or neutron tomography raw data) and NXtomoproc (tomography reconstruction result) application definitions
- [NXtomomill](../software/nxtomomill.md)
- [Physikalisch-Technische Bundesanstalt 2019](../sources/d/dcc-xsd_ptb_2024.md) — DCC — Digital Calibration Certificate XML Schema Definition, version 3.3.0 (dcc.xsd), importing the D-SI schema (https://ptb.de/si/v2.2.1/SI_Format.xsd) and W3C XML …
- [Physikalisch-Technische Bundesanstalt 2026](../sources/d/digital-certificate-of-conformity_ptb_2026.md) — Digital Certificate of Conformity (D-CoC)
- [Possolo et al. 2021b](../sources/m/metrological-traceability-faq-nist-policy_possolo_2021.md) — Metrological Traceability: Frequently Asked Questions and NIST Policy
- [Prellwitz et al. 2025](../sources/d/digital-reference-material-document_prellwitz_2025.md) — The Digital Reference Material Document: From Paper Certificates to Interoperable Data Objects in Digital Quality Infrastructure
- [PREMIS Editorial Committee 2015](../sources/p/premis-data-dictionary-v3_premis_2015.md) — PREMIS Data Dictionary for Preservation Metadata, version 3.0 (June 2015, revised November 2015)
- [prov](../software/prov.md)
- [QIF bindings and samples](../software/qif-bindings-and-samples.md)
- [qif-validation-tools](../software/qif-validation-tools.md)
- [ro-crate-py](../software/ro-crate-py.md)
- [WIPANO CTSimU Project 2023](../sources/c/ctsimu-scenario-file-format_bam_2023.md) — CTSimU Scenario Descriptions — a data format specification in JSON, version 1.2 (2023-09-05)

## Built from

- [overviews/T12.md](../../overviews/T12.md) — § 4.2; § 5.2 "Results (S)"; § 5.4 records items
- [overviews/P0.md](../../overviews/P0.md) — § 3.4 (data formats and metadata); § 3.8 (provenance, records, signatures); § 5.1 block T09

<!-- referenced-by:start -->
## Referenced by

- [Cross-cutting threads](README.md)
- [Gaps and open questions](gaps-and-open-questions.md)
- [Gaps by processing stage](gaps-by-stage.md)
- [Gaps by subject](gaps-by-subject.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [Licence landscape of the open-source tools](licence-landscape.md)
- [Provenance, identifiers and signatures](provenance-and-identifiers.md)
- [Results data model (stage S)](../stages/S-results-data-model.md)
- [Tolerancing dialects and CAD inputs across the pipeline](tolerancing-and-cad-inputs.md)
- [Topics](../topics/README.md)
- [Uncertainty from end to end](uncertainty-end-to-end.md)
<!-- referenced-by:end -->

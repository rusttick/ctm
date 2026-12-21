[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Linking the definition to inspection data

# Linking the definition to inspection data

An inspection result is only useful if it can be traced to the characteristic and the model feature it was measured against, across all the files in between.
The record holds one implementer practice for identifiers that survive from the design model to the results, and an experiment that found none surviving.

## In brief

- A NIST experiment found that no identifier persisted from CAD through AP242, QIF and machine data, so features had to be linked by hand.
- A 2026 joint STEP and QIF practice carries [UUIDs](../../glossary/u.md#uuid) on the product, each semantic PMI characteristic, each feature and [model attributes](../../glossary/m.md#model-attribute), from AP242 Edition 4 to QIF.
- It recommends UUIDs that can be regenerated from part name or number, serial number, entity type and a persistent entity identifier.
- QIF files link results to plans either by copying nominal data or by referencing the plan file.
- QIF also carries signatures and who/when/what [traceability](../../glossary/t.md#traceability), and DMIS 5.3 carries QIF identifiers.
- A query-based view treats interoperability as answering the same geometric questions, rather than translating files.
- National standards add the association of inspection data with the model, and a voxel format that holds inspection results.

## What was found missing

- A NIST–industry experiment built a small [model-based enterprise](../../glossary/m.md#model-based-enterprise) with open standards to link as-designed, as-planned, as-executed and as-inspected data for machined parts [Hedberg et al. 2022](../../sources/r/requirements-design-manufacturing-inspection_hedberg_2022.md):
  - CAD feature identifiers were lost in translation to AP242;
  - [MTConnect](../../glossary/m.md#mtconnect) machine-data identifiers are tied to data items, not to part features;
  - QIF UUIDs matched across result sets only if the same plan was used;
  - linking was therefore done by hand, which still gave process insight, for example on spindle speed and feed against feature quality;
  - the same data element can have a different context or grouping in each format, so mappings need expertise and time.
- The public data set behind it pairs the annotated [CAD model](../../glossary/c.md#cad-model) with machine data and QIF results for [first article](../../glossary/f.md#first-article) and incoming inspection, 20 instances per part [Hedberg et al. 2019](../../sources/d/design-manufacturing-inspection-data-assembly_hedberg_2019.md).
  - Its CAD definition is in one vendor's native format only, per the directory listing.

## A joint practice for persistent identifiers

- The [CAx Implementor Forum](../../glossary/c.md#cax-implementor-forum) and the Digital Metrology Standards Consortium published a practice for traceability from a design model in STEP AP242 Edition 4 to metrology data in QIF 3.0 (release 1.0, January 2026) [CAx Implementor Forum and Digital Metrology… 2026](../../sources/r/rp-cross-domain-exchange-downstream_caxif_2026.md):
  - persistent UUIDs go on the product, each semantic PMI characteristic, each geometric feature and model attributes;
  - it recommends deterministic version-5 UUIDs (a namespace plus a hash of a name) built from part name or number, serial number if any, entity type or path, and a persistent entity identifier, so the same UUID can be regenerated;
  - it notes that several QIF applications use random version-4 UUIDs instead;
  - it gives two ways to store UUIDs in STEP and a mapping table from STEP entities to QIF elements;
  - QIF Results link to the Plan either by copying feature and characteristic nominal data into the results, or by external references to the plan file, the latter described as more efficient;
  - terminology: STEP "GUID" and QIF 3.0 "QPid" are both to be called UUID from AP242 Edition 4 and QIF 4.0.
- Its stated scope is metrology only; attribute mapping, manufacturing features, process plans, feedback to design and QIF 4.0 are outside it.
- It names the Part 21 Edition 3 anchor section as future scope for UUIDs; Part 21 is on [STEP application protocols](step-application-protocols.md).
- How the identifier is used in the result record is on [Results data model (stage S)](../../stages/S-results-data-model.md).

## Identifiers and traceability in QIF and DMIS

- QIF uses identifiers local to a file plus QIF [persistent identifiers](../../glossary/p.md#persistent-identifier) (QPIds) across files [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md).
- A QIF [characteristic designator](../../glossary/c.md#characteristic-designator) can carry a UUID next to its balloon-type designator [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md).
- The draft QIF 4.0 uses UUID references that can carry their source [Dimensional Metrology Standards Consortium 2023](../../sources/q/qif-4-0-draft_dmsc_2024.md).
- QIF trust and traceability: an X.509 signature block plus elements for who, when and what [Morse et al. 2016](../../sources/l/linking-design-tolerancing-metrology_morse_2016.md).
- DMIS 5.3 adds QIF persistent identifiers to DMIS 5.2 [ANSI/DMIS 105.3-2016](../../sources/d/dmis-5-3_dmsc_2016.md).
- An early QIF paper notes that traceability data were defined in DMIS, the [Dimensional Markup Language](../../glossary/d.md#dimensional-markup-language) and STEP AP238, but the link between traceability and measurement data was weak [Zhao et al. 2012b](../../sources/q/qif-integrating-metrology_zhao_2012.md).
- A NIST tool reports QIF identifiers alongside the semantic PMI of a QIF file [Lipman 2019](../../sources/q/qif-pmi-report-software_lipman_2019.md).

## Other carriers of the link

- JT has a PMI measurement-point entity that stores measurement locations and normals [White et al. 2020](../../sources/o/open-standards-flexible-manufacturing-mbe_white_2020.md).
- A closed-loop architecture puts inspection results into a neutral STEP data model so they can drive compensation of manufacturing errors; only the abstract was read [Riaño & Álvares 2019](../../sources/s/step-compliant-inspection-metrology-data_riano_2019.md).
- STEP AP219 holds dimensional inspection results with their product data; see [Formats for result records](../../stages/result-record-formats.md) [ISO 10303-219:2007](../../sources/i/iso-10303-219_iso_2007.md).
- The Chinese MBD series has a part on associating inspection data with the geometric model and releasing test-result data [GB/T 46849.1~.9-2025](../../sources/g/gbt-46849-mbd-requirements_sac_2025.md).
- The Japanese FAV voxel format lets analysis and inspection results be attached to the design model [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md).
- A Japanese CAD guideline asks that links from virtual annotation targets to their source geometry be readable by measurement software [JAMA/JAPIA 2026](../../sources/c/cad-requirements-guideline-v4_jama_2026.md).

## Interoperability by queries

- A NIST paper argues that geometric interoperability should be defined by queries against a common reference model rather than by translating files [Hoffmann et al. 2014](../../sources/g/geometric-interoperability-queries_hoffmann_2014.md):
  - two models are interchangeable for a task if they answer the needed queries (point membership, distance, bounds and others) within a stated accuracy;
  - conformance of a measured part is a two-stage procedure, segmenting and fitting features and datums and then comparing with [tolerance zones](../../glossary/t.md#tolerance-zone), which can be phrased as queries;
  - it is a conceptual framework; the query semantics across systems are left open.
- A 2008 review of standards for specifying, verifying and exchanging geometry was recorded but not read [Srinivasan 2008](../../sources/s/standardizing-specification-verification-exchange_srinivasan_2008.md).

## Programs generated from the definition

- A Finnish thesis compared CMM programs made by hand with programs generated from semantic PMI; see [Model-based definition: concept and evidence](mbd-concept-and-adoption.md) [Uski 2024](../../sources/m/mbd-manufacturing-ecosystems_uski_2024.md).
- An Austrian case study combined MBD with feature technology to generate NC and CMM programs [Agovic et al. 2022](../../sources/d/drawingless-manufacturing-implementation_agovic_2022.md).

## Gaps and open questions

- How identifiers are kept stable from CAD through AP242 and QIF to results; the experiment found none persisting, and the practice that proposes them dates from 2026.
- How "authoritative" and "reference" data are marked, so that a result is tied to the right file; see [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md).
- No source links CT results to a model feature through these identifiers.

## See also

- [Results data model (stage S)](../../stages/S-results-data-model.md) — identity of the item and the characteristic in a result.
- [Formats for result records](../../stages/result-record-formats.md) — QIF, STEP and DMIS as result carriers.
- [Identifiers for instruments, artefacts and documents](../digital-quality-infrastructure/identifiers-for-instruments-and-documents.md) — identifiers of instruments, artefacts and documents beyond CAD.
- [Provenance and integrity of result records](../../stages/result-record-provenance-and-integrity.md) — provenance and signing of results.

## Sources

- [Agovic et al. 2022](../../sources/d/drawingless-manufacturing-implementation_agovic_2022.md) — Digital Transformation – Implementation of Drawingless Manufacturing: A Case Study
- [ANSI/DMIS 105.3-2016](../../sources/d/dmis-5-3_dmsc_2016.md) — ANSI/DMIS 105.3-2016 — Dimensional Measuring Interface Standard (DMIS) 5.3, Dimensional Metrology Standards Consortium; international counterpart ISO 22093:2011 …
- [CAx Implementor Forum and Digital Metrology… 2026](../../sources/r/rp-cross-domain-exchange-downstream_caxif_2026.md) — Recommended Practices for Cross-Domain Exchange for Downstream Uses
- [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas for the input side: QIFDocument.xsd, QIFProduct.xsd (MBD), Features.xsd, Characteristics.xsd, IntermediatesPMI.xsd, …
- [Dimensional Metrology Standards Consortium 2023](../../sources/q/qif-4-0-draft_dmsc_2024.md) — QIF 4.0 (draft revision of ANSI/DMSC QIF 3.0-2018 / ISO 23952:2020), status: draft in working group; ANSI submission intended
- [GB/T 46849.1~.9-2025](../../sources/g/gbt-46849-mbd-requirements_sac_2025.md) — GB/T 46849.1~.9-2025 — 技术产品文件 基于模型的定义要求 (Technical product documentation — Requirements for model based definition), Parts 1–9. SAMR / SAC, issued 2025-12-31, …
- [Hedberg et al. 2019](../../sources/d/design-manufacturing-inspection-data-assembly_hedberg_2019.md) — Design, Manufacturing, and Inspection Data for a Three-Component Assembly
- [Hedberg et al. 2022](../../sources/r/requirements-design-manufacturing-inspection_hedberg_2022.md) — Defining requirements for integrating information between design, manufacturing, and inspection
- [Hoffmann et al. 2014](../../sources/g/geometric-interoperability-queries_hoffmann_2014.md) — Geometric interoperability via queries
- [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md) — End-to-end Demonstration of the Quality Information Framework (QIF) Standard at the International Manufacturing Technology Show (IMTS) 2014
- [ISO 10303-219:2007](../../sources/i/iso-10303-219_iso_2007.md) — ISO 10303-219:2007 — Industrial automation systems and integration — Product data representation and exchange — Part 219: Application protocol: Dimensional inspection …
- [JAMA/JAPIA 2026](../../sources/c/cad-requirements-guideline-v4_jama_2026.md) — JAMA/JAPIA CAD機能要求ガイドライン for 3D Annotated Model, JAMAEIC061 V4.0 (January 2026; V1.0 2009, V2.0 2021, V3.0 2024)
- [JIS B 9442:2019](../../sources/j/jis-b-9442-fav-format_jsa_2019.md) — JIS B 9442:2019 — 3Dモデル用FAVフォーマットの仕様 (Specification of FAV format for 3D models)
- [Lipman 2019](../../sources/q/qif-pmi-report-software_lipman_2019.md) — Software to Report Product and Manufacturing Information in QIF Files
- [Morse et al. 2016](../../sources/l/linking-design-tolerancing-metrology_morse_2016.md) — Interoperability: linking design and tolerancing with metrology
- [Riaño & Álvares 2019](../../sources/s/step-compliant-inspection-metrology-data_riano_2019.md) — Integrated Inspection System STEP-Compliant for the Exchange of Dimensional Metrology Data
- [Srinivasan 2008](../../sources/s/standardizing-specification-verification-exchange_srinivasan_2008.md) — Standardizing the specification, verification, and exchange of product geometry: Research, status and trends
- [Uski 2024](../../sources/m/mbd-manufacturing-ecosystems_uski_2024.md) — Model-Based Definition in Manufacturing Ecosystems: A Case of Finnish Mechanical Engineering Industry
- [White et al. 2020](../../sources/o/open-standards-flexible-manufacturing-mbe_white_2020.md) — Open Standards for Flexible Discrete Manufacturing in the Model-Based Enterprise
- [Zhao et al. 2012b](../../sources/q/qif-integrating-metrology_zhao_2012.md) — Quality Information Framework – Integrating Metrology Processes

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L2 "Linking definition to inspection data; interoperability concepts"; L3 open questions (identifiers), cross-area holdings
- [overviews/P0.md](../../../overviews/P0.md) — § 3.4 "Nominal side"; § 3.8; § 4 block T09 and the stage table (row S); § 5.1 track T09 item for P0-03; § 6.2 ("Traceability")

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Formats for result records](../../stages/result-record-formats.md)
- [Gaps by subject](../../threads/gaps-by-subject.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: T](../../glossary/t.md)
- [Glossary: U](../../glossary/u.md)
- [Identifiers for instruments, artefacts and documents](../digital-quality-infrastructure/identifiers-for-instruments-and-documents.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [QIF on the input side](qif-product-definition-and-plans.md)
- [Results data model (stage S)](../../stages/S-results-data-model.md)
- [STEP application protocols](step-application-protocols.md)
- [Tessellated nominals and tolerances on meshes](tessellated-nominals.md)
<!-- referenced-by:end -->

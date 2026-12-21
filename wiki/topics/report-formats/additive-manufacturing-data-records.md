[Home](../../README.md) › [Topics](../README.md) › [Report and output formats](README.md) › Additive manufacturing data and build records

# Additive manufacturing data and build records

An additively made part is judged together with the record of how it was built: the machine, the powder, the parameters, the witness specimens and the inspections.
This page describes the report definitions and data models the research found for those records, in which CT results are one entry among many.

## In brief

- Space rules for metal powder-bed fusion define a hardware production report per part and verification reports with a PASS or FAIL conclusion.
- They require X-ray CT on prototypes and, by safety class, on flight parts, with a note on voxel size.
- A community data dictionary of about 830 items and a data model with a test-inspection-characterisation module record AM data with their pedigree.
- A layered data architecture links measurement records to the feedstock and process history of the specimen.
- The ISO/ASTM standards on AM data packages and part [qualification](../../glossary/q.md#qualification) are recorded by designation and title only.
- One project uses the calibration-certificate [schema](../../glossary/s.md#schema) as a [digital test report](../../glossary/d.md#digital-test-report) for AM parts.

## Space powder-bed fusion documents

The European space standard for metallic [powder-bed fusion](../../glossary/l.md#laser-powder-bed-fusion) defines the documents of an AM programme in normative [document requirements definitions](../../glossary/d.md#document-requirements-definition) [ECSS-Q-ST-70-80C](../../sources/e/ecss-q-st-70-80c-metallic-pbf-space_ecss_2021.md):

- a preliminary manufacturing concept review, the AM procedure, and the AM verification plan and report;
- the hardware fabrication procedure and the hardware production report;
- the prototype verification plan and report, and a powder management plan.

What the reports hold:

- The hardware production report, a [build record](../../glossary/b.md#build-record) per item: reference to the fabrication procedure, [witness specimen](../../glossary/w.md#witness-specimen) results, NDT results, the [shop traveller](../../glossary/s.md#shop-traveller), and references to [nonconformance reports](../../glossary/n.md#nonconformance-report) and [requests for waiver](../../glossary/r.md#request-for-deviation).
- The AM verification report and the prototype verification report: procedure reference, number and shape of samples, test description, results, analysis, acceptance criteria and a PASS or FAIL conclusion.

On CT:

- X-ray CT is required on prototypes (100 %) and, depending on safety class, on flight parts, to detect internal [defects](../../glossary/d.md#defect) per ASTM E1570 and E1441.
- A note says CT can also give [porosity](../../glossary/p.md#porosity) level and defect size, shape and location.
- The note asks for a [voxel size](../../glossary/v.md#voxel-size) at which the smallest acceptable defect spans at least two voxels.
- CT may be replaced by 2D X-ray if agreed, and by customised or destructive tests where CT is not technically feasible.

NASA's AM standard builds on an AM [control plan](../../glossary/c.md#control-plan), qualified material processes and part production plans, with witness specimens and quantitative NDE for the highest part class [NASA-STD-6030](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md); its defect content is on [Additive manufacturing defects](../defects-by-material-and-process/additive-manufacturing-defects.md).

## Data dictionaries and data models

- A community AM common data dictionary has about 830 data items in 15 concept buckets (system, build, material, process control, process data, part design and others) [Kuan et al. 2024](../../sources/a/am-common-data-dictionary-model_kuan_2024.md).
  - Each item has a definition, data type, preferred unit, value set and related standards.
  - Its process-agnostic part became ASTM F3490-21 on [data pedigree](../../glossary/d.md#data-pedigree).
- A common data model built on it has six modules: base, material, system, process, build, and test-inspection-characterisation.
  - The test-inspection-characterisation class records the testing facility (hardware model, software version, calibration schedule), conditions, operator and environment.
  - It links to the material and processing history. It is implemented in SADL and OWL and in XML, and tested on two NIST data collections.
  - The class is kept high-level because each material system, method and application has its own domain knowledge; the model was still under development.
  - The code repository's licence was not checked.
- A layered data architecture captures material pedigree across project, feedstock, building and post-processing, microstructure and property measurements, and simulation [Li et al. 2024](../../sources/a/am-standard-data-architecture_li_2024.md).
  - It is implemented in XML and tested on project data for laser powder-bed fusion; measurement records link to the history that produced the specimen.
  - The proof of concept covers the material and process models; further sub-models are to come.

## Standards recorded by designation only

The research records these joint ISO/ASTM and ASTM standards by designation and title only [ISO/ASTM AM data standards](../../sources/i/iso-astm-am-part-qualification-data-standards_iso.md):

- ISO/ASTM 52901, requirements for purchased AM parts;
- ISO/ASTM 52904, practice for metal powder bed fusion to meet critical applications;
- ISO/ASTM 52920, qualification principles for AM processes and production sites;
- ISO/ASTM 52951, data packages for AM parts;
- ASTM F3490, overview of data pedigree.

## A digital test report for AM parts

- A German project built a [machine-readable](../../glossary/m.md#machine-readable) [test report](../../glossary/t.md#test-report) for AM parts on the qualification requirements of ISO/ASTM 52908 and 52902 [Laquai & Krasniqi 2026](../../sources/d/digital-test-report-additive-parts-dcc_laquai_2026.md).
  - A test platform holding the part and specimens for mechanical and geometric tests is built repeatedly with different parameters.
  - The calibration-certificate schema serves as the container; only the abstract was read. See [Digital certificates and reports as outputs](digital-certificates-and-reports.md).

## Gaps and open questions

- The ISO/ASTM data-package and qualification standards are human-read only and were not read.
- How a CT result is recorded inside an AM build record is not specified by any source read.
- The data dictionary and data model have no example of CT inspection data.

## See also

- [Product definition for additive manufacturing](../cad-and-pmi-inputs/additive-manufacturing-product-definition.md) — how AM parts are defined on the input side.
- [Process validation and qualification](../first-article-inspection/process-validation-and-qualification.md) — qualification of processes in place of a first article.
- [CT and NDT report clauses](ct-and-ndt-report-clauses.md) — NDT report contents.
- [stage A (scan planning)](../../stages/A-scan-planning.md) — scan planning, where voxel size is chosen.

## Sources

- [ECSS-Q-ST-70-80C](../../sources/e/ecss-q-st-70-80c-metallic-pbf-space_ecss_2021.md) — ECSS-Q-ST-70-80C — Space product assurance — Processing and quality assurance requirements for metallic powder bed fusion technologies for space applications. Noordwijk: …
- [ISO/ASTM additive manufacturing documentation standards (series)](../../sources/i/iso-astm-am-part-qualification-data-standards_iso.md) — ISO/ASTM joint additive-manufacturing standards that govern part, build and qualification documentation, recorded by designation and title only (ASTM co-publica
- [Kuan et al. 2024](../../sources/a/am-common-data-dictionary-model_kuan_2024.md) — A Common Data Dictionary and Common Data Model for Additive Manufacturing
- [Laquai & Krasniqi 2026](../../sources/d/digital-test-report-additive-parts-dcc_laquai_2026.md) — Entwicklung eines digitalen Prüfberichts für additiv gefertigte Bauteile
- [Li et al. 2024](../../sources/a/am-standard-data-architecture_li_2024.md) — Toward a Standard Data Architecture for Additive Manufacturing
- [NASA 2021b](../../sources/n/nasa-std-6030-am-requirements-spaceflight_nasa_2021.md) — NASA-STD-6030 Additive Manufacturing Requirements for Spaceflight Systems

## Built from

- [areas/P0-05/digest.md](../../../areas/P0-05/digest.md) — L2 "Additive manufacturing data and build records"; L3 topics (additive manufacturing records); language sweep (digital test report for AM)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-05 (AM data and build records); § 3.6
- [AREAS.md](../../../AREAS.md) — P0-05 scope additions (B1 additive build reports)

<!-- referenced-by:start -->
## Referenced by

- [Additive manufacturing defects](../defects-by-material-and-process/additive-manufacturing-defects.md)
- [CT and NDT report clauses](ct-and-ndt-report-clauses.md)
- [CT standards for additive manufacturing](../ct-standards-and-verification/additive-manufacturing-ct-standards.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: S](../../glossary/s.md)
- [Glossary: W](../../glossary/w.md)
- [National report conventions](national-report-conventions.md)
- [Record and document requirements by sector](sector-record-requirements.md)
- [Report and output formats](README.md)
<!-- referenced-by:end -->

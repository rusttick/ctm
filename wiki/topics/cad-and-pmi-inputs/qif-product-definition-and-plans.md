[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › QIF on the input side

# QIF on the input side

The Quality Information Framework (QIF) is an XML standard for quality data; besides results, it can carry the product definition, the characteristics to check and the measurement plan.
It is the one open format in the record that holds a part's geometry, its tolerances and the plan to measure them in one structure, which is why it appears on the input side of inspection.

## In brief

- [QIF](../../glossary/q.md#qif) 3.0 is an American standard of the Dimensional Metrology Standards Consortium (DMSC), adopted as ISO 23952:2020; its XML [schemas](../../glossary/s.md#schema) are free under the Boost licence (BSL-1.0).
- Its parts form a chain: product definition (QIF MBD), plans, rules, resources, results and statistics.
- Features and characteristics each have four aspects: definition, nominal, item on the part, and actual measured value.
- A plain characteristic list can be written in QIF without any geometry; full MBD links characteristics to B-rep faces.
- QIF Resources describe measuring equipment and fixtures; QIF Rules say how to inspect features and pick equipment.
- A draft QIF 4.0 adds optical digitisers, standard assignments at several levels, and UUIDs in place of QIF's own identifier term.

## The standard and its schemas

- ISO 23952:2020 gives an overview of the QIF information model and its top-level structures, with data dictionaries and XML schema files [ISO 23952:2020](../../sources/i/iso-23952_iso_2020.md).
  - Per its catalogue pages it has about 498 pages, was prepared by ISO/TC 184/SC 4, and its core structures reflect ASME GD&T, ISO GPS and the plan and result content of [DMIS](../../glossary/d.md#dmis).
  - The text was not read; ANSI/DMSC QIF 3.0-2018 has the same content and is free after a registration form.
- The QIF 3.0 input-side schemas were read from the community repository: product (MBD), features, characteristics, PMI primitives, plan, rules, measurement resources, geometry and topology [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md).
  - The schema header states that QIF 3.0 is an open, industry-wide standard and must not be used to claim proprietary rights.
- The repository and its tools are on [QIF bindings and samples](../../software/qif-bindings-and-samples.md), [qif-validation-tools](../../software/qif-validation-tools.md) and [qif-brep2mesh](../../software/qif-brep2mesh.md).

## What a QIF document holds

- A QIF document may hold, in order [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md):
  - header, version history, [validation](../../glossary/v.md#validation) counts, a product-data-quality section, references to other QIF files;
  - definitions of standards, software and algorithms; pre-inspection [traceability](../../glossary/t.md#traceability); units;
  - datum and datum-target definitions, transforms, coordinate systems, [datum reference frames](../../glossary/d.md#datum-reference-frame);
  - measurement resources, thread specifications;
  - the product (B-rep geometry and topology, parts, assemblies), features, feature zones, characteristics;
  - plan, results, statistics, manufacturing-process traceability, rules, user XML and a signature.
- Features and characteristics each have four aspects, tied by key and key-reference constraints:
  - definition: a reusable type and tolerance;
  - nominal: placed on the model geometry;
  - item: an instance on a part, with name and designator;
  - actual: the measured value.
- Characteristic types cover all ISO and ASME geometric tolerances, size and distance dimensions (for example distance-between, diameter, depth, thickness, thread, conical taper), surface texture, about 18 weld types, and user-defined characteristics such as mass, force or temperature.
- About 35 feature types are defined, among them plane, cylinder, cone, sphere, torus, circle, line, point, opposite parallel planes, extruded cross-section, threaded feature, point-defined surface and marking.
- A plain characteristic list can be expressed with characteristic definitions and items alone; full MBD links characteristics to B-rep faces through feature nominals.
- A NIST paper illustrates the split with a reference dimension: a characteristic definition (type, tolerance, reference flag) and a characteristic nominal (nominal value, linked features), connected by identifiers [Lipman 2019](../../sources/q/qif-pmi-report-software_lipman_2019.md).
- [Characteristic designators](../../glossary/c.md#characteristic-designator) and criticality levels are on [Characteristic lists and DMIS](characteristic-lists-and-dmis.md).

## Plans, rules and resources

- An overview describes QIF as a chain of XML schemas over common libraries [Morse et al. 2016](../../sources/l/linking-design-tolerancing-metrology_morse_2016.md):
  - product definition, from QIF MBD, or from AP242 or native CAD as alternatives;
  - measurement planning: QIF Plans hold the "whats" from the quality requirements and the "hows" from QIF Resources and QIF Rules;
  - execution in DMIS 5.2, then QIF Results and QIF Statistics.
- QIF Resources form a hierarchy of fixtures, tools, detachable sensors and measuring devices; CMM types extend a universal device with measuring volume, speeds and accuracy (described at version 2.1).
- QIF Rules hold rules for inspecting features and for selecting measuring equipment [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md).
- Trust and traceability come from an X.509 [digital signature](../../glossary/d.md#digital-signature) block plus elements for who, when and what [Morse et al. 2016](../../sources/l/linking-design-tolerancing-metrology_morse_2016.md).
- The same paper describes [design for inspection](../../glossary/d.md#design-for-inspection): checking before release that a definition can be measured with the organisation's rules and resources, and producing a QIF Plan if so.
- An early paper describes QIF's origin in use cases covering ASME Y14.5-2009 and DMIS 5.2; in 2012 the plans schema was still incomplete [Zhao et al. 2012b](../../sources/q/qif-integrating-metrology_zhao_2012.md).

## QIF in demonstrations

- A 2014 demonstration ran a QIF 2.0 chain with several independent tools [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md):
  - [CAD model](../../glossary/c.md#cad-model), then QIF MBD, a semantic check of the tolerance definitions, a QIF Plan, DMIS execution, QIF Results and QIF Statistics;
  - QIF 2.0 had no execution part, so DMIS was used.
- A NIST experiment translated the CAD model to QIF MBD; inspection software read the PMI, recognised features and characteristics, set datum structures and point strategies, and exported DMIS 5.2 [Hedberg et al. 2022](../../sources/r/requirements-design-manufacturing-inspection_hedberg_2022.md).
  - Results came back as DMIS output and were converted to QIF Results.
- A public data set pairs an annotated CAD model with QIF 2.1 results for [first article](../../glossary/f.md#first-article) and incoming inspection [Hedberg et al. 2019](../../sources/d/design-manufacturing-inspection-data-assembly_hedberg_2019.md).
- A report on an automated machine–inspect–rework cell chose AP242 for definition and PMI and QIF plans, resources, rules, results and statistics for metrology [White et al. 2020](../../sources/o/open-standards-flexible-manufacturing-mbe_white_2020.md).

## QIF 4.0 draft

- Per two consortium pages, the draft QIF 4.0 [Dimensional Metrology Standards Consortium 2023](../../sources/q/qif-4-0-draft_dmsc_2024.md):
  - adds optical digitisers (point-cloud devices) as measurement resources and allows any combination of SI units;
  - adds a hierarchy of standard assignments in which finer-level assignments override coarser ones;
  - uses UUID references that can carry their source, replacing the term QPId;
  - adds constraints in the schemas, duplicated in XSLT conformance checks, and merges most of the consortium's model-based characteristics specification;
  - plans an upgrade of the Plans model; the download page still listed QIF 3.0 as the latest version.

## Gaps and open questions

- The QIF 3.0 specification text and ISO 23952 were not read; only the schemas were.
- Whether the QIF 4.0 standard assignments settle how the governing tolerancing standard and edition are declared.
- How QIF Results map onto the first-article forms is with the result formats; see [Formats for result records](../../stages/result-record-formats.md), where the QIF Results and Statistics schemas are described [Dimensional Metrology Standards Consortium 2018b](../../sources/q/qif3-results-statistics-schema_dmsc_2018.md).

## See also

- [Formats for result records](../../stages/result-record-formats.md) — QIF Results and Statistics as result carriers.
- [Characteristic lists and DMIS](characteristic-lists-and-dmis.md) — characteristic lists, designators and DMIS programs.
- [Linking the definition to inspection data](definition-to-inspection-links.md) — identifiers from STEP through QIF to results.
- [Digital and model-based first article inspection](../first-article-inspection/model-based-fai.md) — the US defence pilot mapping first article data to QIF.

## Sources

- [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas for the input side: QIFDocument.xsd, QIFProduct.xsd (MBD), Features.xsd, Characteristics.xsd, IntermediatesPMI.xsd, …
- [Dimensional Metrology Standards Consortium 2018b](../../sources/q/qif3-results-statistics-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas QIFResults.xsd, QIFStatistics.xsd, Statistics.xsd, Traceability.xsd, Characteristics.xsd, Units.xsd, with sample …
- [Dimensional Metrology Standards Consortium 2023](../../sources/q/qif-4-0-draft_dmsc_2024.md) — QIF 4.0 (draft revision of ANSI/DMSC QIF 3.0-2018 / ISO 23952:2020), status: draft in working group; ANSI submission intended
- [Hedberg et al. 2019](../../sources/d/design-manufacturing-inspection-data-assembly_hedberg_2019.md) — Design, Manufacturing, and Inspection Data for a Three-Component Assembly
- [Hedberg et al. 2022](../../sources/r/requirements-design-manufacturing-inspection_hedberg_2022.md) — Defining requirements for integrating information between design, manufacturing, and inspection
- [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md) — End-to-end Demonstration of the Quality Information Framework (QIF) Standard at the International Manufacturing Technology Show (IMTS) 2014
- [ISO 23952:2020](../../sources/i/iso-23952_iso_2020.md) — ISO 23952:2020 — Automation systems and integration — Quality information framework (QIF) — An integrated model for manufacturing quality information
- [Lipman 2019](../../sources/q/qif-pmi-report-software_lipman_2019.md) — Software to Report Product and Manufacturing Information in QIF Files
- [Morse et al. 2016](../../sources/l/linking-design-tolerancing-metrology_morse_2016.md) — Interoperability: linking design and tolerancing with metrology
- [QIF bindings and samples](../../software/qif-bindings-and-samples.md)
- [qif-brep2mesh](../../software/qif-brep2mesh.md)
- [qif-validation-tools](../../software/qif-validation-tools.md)
- [White et al. 2020](../../sources/o/open-standards-flexible-manufacturing-mbe_white_2020.md) — Open Standards for Flexible Discrete Manufacturing in the Model-Based Enterprise
- [Zhao et al. 2012b](../../sources/q/qif-integrating-metrology_zhao_2012.md) — Quality Information Framework – Integrating Metrology Processes

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L2 "QIF (input side)"; "Characteristic lists and definition quality"; L3 cross-area holdings (P0-05)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (QIF input side); § 4 blocks T09 and T11

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Characteristic lists and DMIS](characteristic-lists-and-dmis.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: Q](../../glossary/q.md)
- [QIF results and statistics](../report-formats/qif-results-and-statistics.md)
- [Semantic and presentation PMI](semantic-and-presentation-pmi.md)
- [STEP application protocols](step-application-protocols.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
<!-- referenced-by:end -->

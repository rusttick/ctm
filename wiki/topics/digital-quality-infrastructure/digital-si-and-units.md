[Home](../../README.md) › [Topics](../README.md) › [Digital quality infrastructure](README.md) › The digital SI

# The digital SI: values, units and uncertainty for machines

Software can compare two measured values only if it knows exactly which quantity, unit and [uncertainty](../../glossary/u.md#uncertainty) each one has, and a unit written as free text does not say that reliably.
The metrology community is therefore building a digital form of the International System of Units (SI), from the D-SI format used in certificates to a knowledge graph of the SI kept by the BIPM.

## In brief

- [D-SI](../../glossary/d.md#d-si) writes every number as value, SI unit and uncertainty; certificates use it for all results.
- It grades units by how [machine-readable](../../glossary/m.md#machine-readable) they are, from platinum to bronze; non-SI units are allowed only for transition.
- In use, the D-SI lost numeric [resolution](../../glossary/r.md#resolution) (1.00 stored as 1); a 2026 paper on this was blocked.
- The General Conference on Weights and Measures asked in 2022 for an SI Digital Framework, and in 2026 for its extension.
- The [SI Reference Point](../../glossary/s.md#si-reference-point) publishes the SI Brochure as linked knowledge graphs, with a web address for every unit, prefix, constant and decision.
- A proposed [metrology information layer](../../glossary/m.md#metrology-information-layer) adds a quantity-kind identifier to value and unit; an [ontology](../../glossary/o.md#ontology) mirrors D-SI for reasoning.
- One unit can serve several scales, as kelvin does for ITS-90 and thermodynamic temperature, so certificates must name the scale.

## The D-SI format

- The D-SI guide defines an XML model for any number in metrology [D-SI guide](../../sources/d/dsi-guide_hutzschenreuter_2020.md):
  - a real quantity has a label, a value, an SI unit in a machine-readable syntax and an optional date and time;
  - uncertainty is an [expanded uncertainty](../../glossary/s.md#standard-uncertainty) with [coverage factor](../../glossary/c.md#coverage-factor), coverage probability and distribution, or a [coverage interval](../../glossary/c.md#coverage-interval);
  - lists carry [covariance](../../glossary/c.md#covariance) matrices and coverage regions; "hybrid" quantities put a non-SI unit beside its SI equivalent.
- How D-SI compares with other formats is on [Uncertainty in reports and result formats](../report-formats/uncertainty-in-report-formats.md).
- The gauge-block guide uses the univariate uncertainty element with value, coverage factor and coverage probability [DKD-E 4-3](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md).
- In an industrial trial, D-SI as then used did not keep numeric resolution: 1.00 was stored as 1 [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md).
  - A 2026 journal paper on the loss of trailing zeros was blocked and not read.

## Grades of machine-readability for units

A paper on non-SI units restates the D-SI guide's quality classes [Valdés 2024](../../sources/n/non-si-units-digital-system_valdes_2024.md):

- platinum: SI base units, the unit one, degree, minute and second of angle, day and minute;
- gold "2030" and silver "2024": SI derived units and accepted non-SI units such as hectare, litre, tonne, electronvolt, dalton, neper, bel and decibel;
- bronze "2020", and a class "improvable".
- Non-SI units are allowed only for transition periods, through the hybrid adapter.
- Unit symbols need a time line to be machine-interpretable, because the metre has had several definitions.
- Decibel quantities need reference values and weightings that people rarely record and machines cannot infer.

NIST reports that users of its reference materials ask for non-SI units, such as mils for coating thickness, and for percent [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md).

## Resolutions and governance

- In 2022 the General Conference asked the CIPM to develop an SI Digital Framework [CGPM 2022 Resolution 2](../../sources/c/cgpm-2022-resolution2-digital-transformation_bipm_2022.md):
  - a globally accepted digital SI usable in data-exchange standards and compatible with non-digital practice;
  - digital certificates within the existing recognition arrangement for calibration capabilities, the [CIPM MRA](../../glossary/c.md#cipm-mra);
  - [FAIR](../../glossary/f.md#fair-data-principles) principles for metrological data, and recognition of [metrological traceability](../../glossary/m.md#metrological-traceability) of data by other communities.
  - It invited standards, [accreditation](../../glossary/a.md#accreditation), conformity-assessment and market-surveillance bodies to join.
- In 2026 the Conference noted progress on the SI Reference Point, FAIR data and digital certificates [CGPM 2026 Resolution 3](../../sources/c/cgpm-2026-resolution3-digital-transformation_bipm_2026.md):
  - it encouraged extending the SI Reference Point into an authoritative framework for machine-actionable unit conversion;
  - and invited institutes to implement machine-actionable information and advanced digital certificates.
- A Joint Statement of Intent supports the SI Digital Framework, signed by CIE, CIPM, CODATA, IEC, ILAC, IMEKO, ISC, ISO, NCSLI and OIML [JSI poster (2025)](../../sources/j/joint-statement-intent-digital-transformation_bipm_2025.md).
  - Only a poster summary was read, not the statement itself.
- The paper on non-SI units names a CIPM task group on the SI Digital Framework and the CIPM Forum on Metrology and Digitalization (2023) [Valdés 2024](../../sources/n/non-si-units-digital-system_valdes_2024.md).

## The SI Reference Point

Version 1.0.0 was announced as the first stable release in June 2026 [SI Reference Point (BIPM)](../../sources/s/si-reference-point_bipm_2026.md):

- It encodes the SI Brochure as linked OWL and SKOS [knowledge graphs](../../glossary/k.md#knowledge-graph) in five pillars: units, prefixes, decisions of the CGPM and CIPM, the seven defining constants, and quantities.
- Units are base units, the 22 units with special names, accepted non-SI units and compound units.
- Each definition carries its resolution, constant, equation, validity dates and the previous and next definition, so historical definitions are kept.
- Every entity has a resolvable web address used as a [persistent identifier](../../glossary/p.md#persistent-identifier), for example one for the metre.
- Access is by web pages, a REST interface returning JSON, XML or [RDF](../../glossary/r.md#resource-description-framework) Turtle, a [SPARQL](../../glossary/s.md#sparql) endpoint and a tool that parses units such as µm or m s-1.
- Further graphs classify calibration services of the [key comparison](../../glossary/k.md#key-comparison) database by field; for length they include CMMs, CMM artefacts, form and complex geometry.
- Stated purposes include digital [traceability](../../glossary/t.md#traceability) and harmonising digital calibration and reference-material certificates.
- Parts are still labelled beta; the quantity list is to be extended.
- Its data are recorded as part of [DCC ontology and SI Digital Framework data](../../software/dcc-ontology-and-si-digital-framework-data.md) (CC-BY-3.0-IGO for the BIPM repository).

## Quantity kinds and scales

- A proposal adds an "aspect", a generalised [quantity kind](../../glossary/q.md#quantity-kind), to every value, so that software can tell quantities apart that share a unit [Kuster 2023](../../sources/m/metrology-information-layer_kuster_2023.md):
  - each aspect has an identifier, usable as a lightweight persistent identifier, with name, symbol, definition and scale type;
  - optional registries hold unit systems (including past and future SI versions), conversions, scale types and their allowed operations;
  - the author argues that measurand-level terms, such as a taxonomy entry for an outside diameter, are still needed to match results to specifications;
  - the model is stated to be still fluid, with a prototype in progress.
- The temperature guide makes certificates name the scale with a [refType](../../glossary/r.md#reftype), because ITS-90, PLTS-2000 and thermodynamic temperature share the kelvin [DKD-E 5-3](../../sources/d/dcc-temperature-humidity-dkd-e-5-3_bunger_2026.md).
- A Japanese article on digital representations of quantities, units and scales was read only from its [metadata](../../glossary/m.md#metadata) and reference list [Hosaka 2023](../../sources/d/digital-si-representation-quantities-units_hosaka_2023.md).
  - Its references place it among unit vocabularies and ontologies such as UCUM and QUDT, and include a note on ITS-90.
- An ontology that mirrors D-SI for reasoning, the Semantic SI ontology, is described on [Ontologies and semantic approaches for certificates](ontologies-for-certificates.md) [Jordan et al. 2025](../../sources/s/semantic-si-ontology_jordan_2025.md).

## Gaps and open questions

- The paper on numeric-resolution loss was not read; whether later D-SI versions keep trailing zeros is not stated in the record.
- How QIF's combined uncertainty maps to D-SI and to STEP [qualified measures](../../glossary/q.md#qualified-measure) is open; see [Uncertainty in reports and result formats](../report-formats/uncertainty-in-report-formats.md).
  - A review of exchange standards concludes that uncertainty semantics across STEP, QIF, [MTConnect](../../glossary/m.md#mtconnect) and [OPC UA](../../glossary/o.md#opc-ua) need harmonising [Ríos et al. 2020](../../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md).
- The quantity list of the SI Reference Point does not yet cover all quantities, and links to other vocabularies are planned.

## See also

- [Uncertainty in reports and result formats](../report-formats/uncertainty-in-report-formats.md) — D-SI beside QIF and STEP.
- [The GUM and measurement models](../uncertainty-and-conformity/gum-and-measurement-models.md) — the uncertainty concepts D-SI encodes.
- [Metrology vocabulary and basic concepts](../uncertainty-and-conformity/metrology-vocabulary.md) — the VIM terms behind quantity, unit and scale.
- [Ontologies and semantic approaches for certificates](ontologies-for-certificates.md) — semantic models built on the digital SI.

## Sources

- [Bartl et al. 2024](../../sources/d/dcc-gauge-blocks-dkd-e-4-3_bartl_2024.md) — Instructions on how to use the DCC schema to create a digital calibration certificate for gauge blocks
- [BIPM / CIPM Forum on Metrology and… 2024](../../sources/s/si-reference-point_bipm_2026.md) — SI Reference Point, version 1.0.0 (first stable release announced 2026-06-18): knowledge graphs (TTL) of the SI Brochure, documentation and web services
- [Bünger et al. 2026](../../sources/d/dcc-temperature-humidity-dkd-e-5-3_bunger_2026.md) — Anleitung zur Nutzung des DCC-Schemas für die Erstellung eines digitalen Kalibrierscheins für Temperatur- und Feuchtemessgrößen
- [CGPM 2022](../../sources/c/cgpm-2022-resolution2-digital-transformation_bipm_2022.md) — Resolution 2 of the 27th meeting of the General Conference on Weights and Measures: On the global digital transformation and the International System of Units
- [CGPM 2026](../../sources/c/cgpm-2026-resolution3-digital-transformation_bipm_2026.md) — Resolution 3 of the 28th meeting of the General Conference on Weights and Measures: On the further digital transformation of the global metrology system
- [DCC ontology and SI Digital Framework data](../../software/dcc-ontology-and-si-digital-framework-data.md)
- [Dinis Camara et al. 2023](../../sources/d/digital-nist-reference-materials_diniscamara_2023.md) — DIGITAL NIST: An examination of the obstacles and opportunities in the digital transformation of NIST's reference materials
- [Hosaka 2023](../../sources/d/digital-si-representation-quantities-units_hosaka_2023.md) — 国際単位系に基づく量・単位のデジタル表現に向けて [Towards digital representations of the core metrological terms based on the SI]
- [Hutzschenreuter et al. 2020](../../sources/d/dsi-guide_hutzschenreuter_2020.md) — SmartCom Digital System of Units (D-SI) Guide for the use of the metadata-format used in metrology for the easy-to-use, safe, harmonised and unambiguous digital transfer …
- [Jordan et al. 2025](../../sources/s/semantic-si-ontology_jordan_2025.md) — The Semantic SI Ontology: Engineering, Alignment, and Validation of a Semantic SI Model
- [Knaak 2025](../../sources/j/joint-statement-intent-digital-transformation_bipm_2025.md) — Joint Statement of Intent on the Digital Transformation in the International Scientific and Quality Infrastructure
- [Kuster 2023](../../sources/m/metrology-information-layer_kuster_2023.md) — Toward a metrology-information layer for digital systems
- [Nummiluikki et al. 2023](../../sources/d/dcc-industrial-application_nummiluikki_2023.md) — Digital Calibration Certificate in an industrial application
- [Ríos et al. 2020](../../sources/u/uncertainty-representation-data-transfer-standards_rios_2020.md) — A Review, Focused on Data Transfer Standards, of the Uncertainty Representation in the Digital Twin Context
- [Valdés 2024](../../sources/n/non-si-units-digital-system_valdes_2024.md) — On non-SI units accepted for use with the SI in a digital system of units

## Built from

- [areas/P0-12/digest.md](../../../areas/P0-12/digest.md) — L3 topic 3 (digital SI and units); L2 "Digital SI and units"; gap list
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-12 (digital SI and units); § 3.1 (in exchange formats); § 6.2 (resolution)

<!-- referenced-by:start -->
## Referenced by

- [Digital maturity of the quality infrastructure and machine-readable standards](digital-maturity-and-machine-readable-standards.md)
- [Digital quality infrastructure](README.md)
- [Formats for result records](../../stages/result-record-formats.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: M](../../glossary/m.md)
- [Glossary: Q](../../glossary/q.md)
- [Glossary: R](../../glossary/r.md)
- [Glossary: S](../../glossary/s.md)
- [Known inconsistencies in the research record](../../about/record-inconsistencies.md)
- [Ontologies and semantic approaches for certificates](ontologies-for-certificates.md)
- [The digital calibration certificate: concept and structure](dcc-concept-and-structure.md)
<!-- referenced-by:end -->

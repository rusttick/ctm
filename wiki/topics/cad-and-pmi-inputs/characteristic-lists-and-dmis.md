[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Characteristic lists and DMIS

# Characteristic lists and DMIS

Whatever form the definition takes, inspection works from a list of characteristics: each requirement to be checked, with its identifier, nominal and tolerance.
Such lists can be written by hand, extracted from drawings, generated from a model, or held in QIF; a measuring program in DMIS is another form in which the requirements reach a machine.

## In brief

- A [characteristic](../../glossary/c.md#characteristic) list names each requirement to be checked; first-article practice numbers each one on the drawing or model.
- QIF calls the plan's list the [bill of characteristics](../../glossary/b.md#bill-of-characteristics): designators, identifiers, links to features, datums, tolerances.
- A QIF characteristic can carry a designator, a UUID and a criticality level (minor, major, critical, key) and area (safety, mission, fit, function, appearance).
- A characteristic list can be written in QIF without any geometry.
- [DMIS](../../glossary/d.md#dmis) is a neutral language for measuring programs, with an input part (features, tolerances, sensors, operations) and an output part.
- QIF [traceability](../../glossary/t.md#traceability) records the inspection scope and mode and the adopted tolerancing standard.
- Key characteristics, whose variation must be managed, are defined in the aerospace standard EN 9103.

## Where characteristic lists come from

- [First article](../../glossary/f.md#first-article) practice gives every characteristic a balloon number on the drawing, purchase order or [digital product definition](../../glossary/d.md#digital-product-definition); see [ballooned drawing](../../glossary/b.md#ballooned-drawing) and [First article records and reports](../first-article-inspection/fai-records-and-reports.md).
  - The characteristic form locates each one by drawing zone or by location in the model [IAQG 2020](../../sources/a/as9102-forms_iaqg_2020.md); characteristics in models are on [Digital and model-based first article inspection](../first-article-inspection/model-based-fai.md).
- From drawings, extraction tools output tables of dimensions, tolerances, frames and title-block fields; see [Extracting requirements from drawings](drawing-requirement-extraction.md) [Villena Toro et al. 2023](../../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md).
- From models, a Japanese CAD guideline asks systems to list all size and geometric tolerances of a [3D annotated model](../../glossary/0-9.md#3d-annotated-model) [JAMA/JAPIA 2026](../../sources/c/cad-requirements-guideline-v4_jama_2026.md).
- A Belarusian practice report names automatic generation of inspection characteristics for quality-control plans as a use of the electronic model [Koltsova & Kadolich 2023](../../sources/0-9/3d-model-primary-source-quality_koltsova_2023.md).
- In a NIST experiment, inspection software read the PMI and recognised features and characteristics from the model [Hedberg et al. 2022](../../sources/r/requirements-design-manufacturing-inspection_hedberg_2022.md).
- The Chinese MBD series has a part on model-based inspection data and its association with the geometric model [GB/T 46849.1~.9-2025](../../sources/g/gbt-46849-mbd-requirements_sac_2025.md).

## QIF characteristic lists

- In QIF, characteristics have a definition (reusable type and tolerance), a nominal (placed on the model), an item (the instance on a part) and an actual (measured) aspect [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md).
- A plain characteristic list can be written with characteristic definitions and items only, without geometry; full MBD links characteristics to B-rep faces through feature nominals.
- A [characteristic designator](../../glossary/c.md#characteristic-designator) holds:
  - a designator, the balloon-type identifier;
  - an optional UUID;
  - an optional criticality: a level (MINOR, MAJOR, CRITICAL, KEY or a user string) and an area (SAFETY, MISSION, FIT, FUNCTION, APPEARANCE).
- A 2014 demonstration calls the plan's list of characteristics needing verification the Bill of Characteristics [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md):
  - it carries human-readable designators, universally [unique identifiers](../../glossary/u.md#unique-identifier), traceability to part features, datums, [datum reference frames](../../glossary/d.md#datum-reference-frame), tolerances and other product information;
  - a check that the tolerance definitions are correct comes before the plan is made.
- The same report lists traceability items that travel with the plan:
  - originating CAD system, designer and version; organisation, order number and assembly path;
  - inspection scope (detail or assembly, as in [first article inspection](../../glossary/f.md#first-article-inspection)) and inspection mode (100 %, full/fail, partial/fail, or [APQP](../../glossary/a.md#advanced-product-quality-planning), KPC or [PPAP](../../glossary/p.md#production-part-approval-process) practice, with KPC not spelled out in the report);
  - the adopted tolerancing standard, for example ASME Y14.5, and a security classification.
- The draft QIF 4.0 merges most of the consortium's model-based characteristics specification [Dimensional Metrology Standards Consortium 2023](../../sources/q/qif-4-0-draft_dmsc_2024.md).
- The rest of QIF on the input side is on [QIF on the input side](qif-product-definition-and-plans.md).

## Key and critical characteristics

- EN 9103:2023 sets requirements for managing the variation of key characteristics, from assemblies down to raw materials [EN 9103:2023](../../sources/e/en-9103-key-characteristics-variation_asdstan_2023.md).
  - It is known from a free preview; key characteristics are among the items evaluated in first-article planning.
- [Critical characteristics](../../glossary/c.md#critical-characteristic) are defined differently by sector; their handling in first-article records is on [Measuring and recording results in first article inspection](../first-article-inspection/fai-measurement-and-results.md).

## DMIS

- DMIS 5.3 (ANSI/DMIS 105.3-2016; international counterpart ISO 22093:2011) is a neutral, human-readable language for dimensional measuring programs [ANSI/DMIS 105.3-2016](../../sources/d/dmis-5-3_dmsc_2016.md):
  - its input language covers features, tolerances, sensors and operations; its output language reports results;
  - version 5.3 adds QIF [persistent identifiers](../../glossary/p.md#persistent-identifier) to the 5.2 content;
  - a free download needs a registration form, so the text was not read.
- An early QIF paper states that DMIS output serves both as a log of commands and settings and as a results report with actual and nominal points, features and tolerances, but does not define complete measuring-equipment resources [Zhao et al. 2012b](../../sources/q/qif-integrating-metrology_zhao_2012.md).
- In the QIF chain, DMIS is the execution step between the QIF Plan and QIF Results [Morse et al. 2016](../../sources/l/linking-design-tolerancing-metrology_morse_2016.md).
- In a NIST experiment, inspection software exported a DMIS 5.2 program for CMM execution, and the DMIS output was converted to QIF Results [Hedberg et al. 2022](../../sources/r/requirements-design-manufacturing-inspection_hedberg_2022.md).
- DMIS as a result carrier is on [Formats for result records](../../stages/result-record-formats.md).

## Gaps and open questions

- How the governing tolerancing standard and edition are declared with each list; QIF traceability has an adopted-standard field, and other carriers rely on notes.
- Whether DMIS input programs or characteristic lists are used as CT inspection input; no source was found.

## See also

- [QIF on the input side](qif-product-definition-and-plans.md) — plans, rules and resources in QIF.
- [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md) — deciding conformity across a whole list.
- [Results data model (stage S)](../../stages/S-results-data-model.md) — the result record each characteristic feeds.
- [First article inspection](../first-article-inspection/README.md) — the inspection the list serves.

## Sources

- [ANSI/DMIS 105.3-2016](../../sources/d/dmis-5-3_dmsc_2016.md) — ANSI/DMIS 105.3-2016 — Dimensional Measuring Interface Standard (DMIS) 5.3, Dimensional Metrology Standards Consortium; international counterpart ISO 22093:2011 …
- [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas for the input side: QIFDocument.xsd, QIFProduct.xsd (MBD), Features.xsd, Characteristics.xsd, IntermediatesPMI.xsd, …
- [Dimensional Metrology Standards Consortium 2023](../../sources/q/qif-4-0-draft_dmsc_2024.md) — QIF 4.0 (draft revision of ANSI/DMSC QIF 3.0-2018 / ISO 23952:2020), status: draft in working group; ANSI submission intended
- [EN 9103:2023](../../sources/e/en-9103-key-characteristics-variation_asdstan_2023.md) — EN 9103:2023 — Aerospace series — Quality management systems — Variation management of key characteristics
- [GB/T 46849.1~.9-2025](../../sources/g/gbt-46849-mbd-requirements_sac_2025.md) — GB/T 46849.1~.9-2025 — 技术产品文件 基于模型的定义要求 (Technical product documentation — Requirements for model based definition), Parts 1–9. SAMR / SAC, issued 2025-12-31, …
- [Hedberg et al. 2022](../../sources/r/requirements-design-manufacturing-inspection_hedberg_2022.md) — Defining requirements for integrating information between design, manufacturing, and inspection
- [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md) — End-to-end Demonstration of the Quality Information Framework (QIF) Standard at the International Manufacturing Technology Show (IMTS) 2014
- [IAQG 2020](../../sources/a/as9102-forms_iaqg_2020.md) — 9102 Form 1 (Part Number Accountability), Form 2 (Product Accountability — Materials, Special Processes, and Functional Testing), Form 3 (Characteristic Accountability, …
- [JAMA/JAPIA 2026](../../sources/c/cad-requirements-guideline-v4_jama_2026.md) — JAMA/JAPIA CAD機能要求ガイドライン for 3D Annotated Model, JAMAEIC061 V4.0 (January 2026; V1.0 2009, V2.0 2021, V3.0 2024)
- [Koltsova & Kadolich 2023](../../sources/0-9/3d-model-primary-source-quality_koltsova_2023.md) — 3D-модель первоисточник качества изделий и синергии современных цифровых технологий
- [Morse et al. 2016](../../sources/l/linking-design-tolerancing-metrology_morse_2016.md) — Interoperability: linking design and tolerancing with metrology
- [Villena Toro et al. 2023](../../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md) — Optical character recognition on engineering drawings to achieve automation in production quality control
- [Zhao et al. 2012b](../../sources/q/qif-integrating-metrology_zhao_2012.md) — Quality Information Framework – Integrating Metrology Processes

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L2 "Characteristic lists and definition quality"; L3 scope (DMIS, characteristic lists), cross-area holdings (P0-05 DMIS, P0-01 forms)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (scope); § 3.7 keys; § 4 block T09

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Conformity decisions across many characteristics](../../stages/conformity-decisions-many-characteristics.md)
- [Digital and model-based first article inspection](../first-article-inspection/model-based-fai.md)
- [Engineering drawings as an input](engineering-drawings-as-input.md)
- [Extracting requirements from drawings](drawing-requirement-extraction.md)
- [Formats for result records](../../stages/result-record-formats.md)
- [Glossary: B](../../glossary/b.md)
- [Glossary: C](../../glossary/c.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: F](../../glossary/f.md)
- [Lineage of results formats](../report-formats/results-format-lineage.md)
- [Provenance, identifiers and signatures](../../threads/provenance-and-identifiers.md)
- [QIF on the input side](qif-product-definition-and-plans.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
<!-- referenced-by:end -->

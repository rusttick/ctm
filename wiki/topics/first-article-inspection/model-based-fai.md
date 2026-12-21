[Home](../../README.md) › [Topics](../README.md) › [First article inspection](README.md) › Digital and model-based first article inspection

# Digital and model-based first article inspection

When a 3D model rather than a drawing carries the requirements, a [first article inspection](../../glossary/f.md#first-article-inspection) must find its characteristics in the model and report against them.
US defence is piloting first-article data delivered as structured model data instead of forms; one study compares the effort of drawing-based and model-based inspection.

## In brief

- The aerospace FAI standard requires characteristics in the [digital product definition](../../glossary/d.md#digital-product-definition) to be extracted when the 2D drawing does not show them all.
- Characteristics are located by drawing zone on a sheet or by coordinates in a 3D model.
- A US defence working group chose [first article](../../glossary/f.md#first-article) inspection as the pilot for model-based quality data, with a model profile, a [QIF](../../glossary/q.md#qif) mapping and form-compliant outputs.
- A study at two suppliers found first-article effort about the same in drawing-based and [model-based](../../glossary/m.md#model-based-definition) flows.
- A 2010 workshop noted that the first article report is not part of a [technical data package](../../glossary/t.md#technical-data-package), and that missing process data hinders it downstream.
- Supplier instructions say what CMM reports for model-defined parts must show.

## Characteristics in the digital product definition

- The aerospace standard defines the digital product definition (DPD) as digital files that disclose requirements: a 3D model with reduced 2D sheets, or a model with characteristics as text [EN 9102:2024](../../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md).
  - One of its clauses covers DPD requirements; only its title was seen in the preview.
- The Rev C draft requires a process to extract, verify and include DPD characteristics in the report when the 2D drawing does not show all requirements [SJAC 9102C draft](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md).
  - It refers to the American and ISO standards for digital product definition data practices.
- Planning includes extracting DPD characteristics not fully defined on drawings, including tolerances for nominal dimensions [Rusu et al. 2019](../../sources/f/fai-in-production-activity_rusu_2019.md).
- The characteristic form has a reference-location field: a drawing zone or a location in the DPD model [9102 forms (IAQG 2020)](../../sources/a/as9102-forms_iaqg_2020.md).
- The encyclopaedia article names grid zones on 2D sheets or coordinates on 3D models, and mentions an "enhanced" digital FAI [Wikipedia 2025](../../sources/f/first-article-inspection_wikipedia_2026.md).
- A defence prime accepts [ballooning](../../glossary/b.md#ballooned-drawing) or sheet and zone references [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md).
  - Models supplied by the customer are used at the stated revision; a "reference model" is not used for manufacture or acceptance.
- Another prime requires CMM reports for model-defined parts to show the points inspected, the tolerances and the actual values [Textron Systems 2018](../../sources/s/supplier-fai-instruction-qa-sp52_textron_2018.md).
- How semantic and presentation [PMI](../../glossary/p.md#pmi) carry tolerances in models is on [Semantic and presentation PMI](../cad-and-pmi-inputs/semantic-and-presentation-pmi.md).

## The US defence model-based quality pilot

- A joint working group on model-based quality (defence agencies, NASA, prime contractors, industry associations and the standards body) chose FAI as its pilot [Ismailov & Lewis 2024](../../sources/m/model-based-first-article-inspection_ndia_2024.md).
- Its aim is to validate as-built against as-designed in the digital model, using QIF methods and the data requirements of the three aerospace FAI forms.
- Its planned deliverables are:
  - a new [data item description](../../glossary/d.md#data-item-description), so that contractors submit FAI data in a standard model format under a contract data list (a pilot contract was planned for fiscal year 2025);
  - a SysML (Systems Modeling Language) profile and [ontology](../../glossary/o.md#ontology) of FAI data elements;
  - spreadsheet input and export templates that produce outputs compliant with AS9102C;
  - a QIF XML mapping, a guidebook and a white paper.
- It aims to fit the [digital thread](../../glossary/d.md#digital-thread) from as-designed through as-built to as-fielded, and to align with model-based acquisition overlays.
- The data item and guidebook were "in review" at the time; their later status was not confirmed.

## Drawing-based and model-based effort

- A US national-laboratory study compared a drawing-based with a model-based product-realisation flow at two suppliers, from design to [source inspection](../../glossary/s.md#source-inspection) [Sandia 2018](../../sources/m/model-authorized-product-realization_snl_2018.md).
  - The supplier made the FAI with its own equipment, measuring all indicated features from the measurement sheet on a sample of parts.
  - FAI effort differed little between the flows, except in the reference material: a drawing, or a 3D model viewer with CMM data.
  - The study is limited to two suppliers; a commercial manufacturing-execution system was used.
- Another pilot study's cycle-time figures for model-based inspection are on [Formats for result records](../../stages/result-record-formats.md).

## Technical data packages

- A 2010 government–industry workshop on technical data packages in a [model-based enterprise](../../glossary/m.md#model-based-enterprise) listed issues by life-cycle phase [Frechette et al. 2011](../../sources/m/mbe-tdp-requirements_frechette_2011.md):
  - lack of visibility into equipment and process characterisation keeps downstream users, such as FAI, from getting a complete data set;
  - the first article [inspection report](../../glossary/i.md#inspection-report) is not required as part of a technical data package;
  - one remark notes [validation](../../glossary/v.md#validation) reviews of technical data made without first-article manufacture.

## Gaps and open questions

- The status of the defence data item after 2024; no public data item number for model-based FAI was found.
- How the FAI forms map onto QIF results is recorded with report formats, not here; see [QIF results and statistics](../report-formats/qif-results-and-statistics.md).
- Whether automated or volumetric reports, such as CT [nominal–actual comparisons](../../glossary/n.md#nominalactual-comparison), are accepted as FAI evidence.

## See also

- [Formats for result records](../../stages/result-record-formats.md) — QIF results and the human-readable forms side by side.
- [Characteristic lists and DMIS](../cad-and-pmi-inputs/characteristic-lists-and-dmis.md) — where characteristics are defined in the model.
- [Measuring and recording results in first article inspection](fai-measurement-and-results.md) — rules for automated and CMM results.
- [Digital quality infrastructure](../digital-quality-infrastructure/README.md) — identifiers and certificates for digital records.

## Sources

- [EN 9102:2024](../../sources/e/en-9102-2024-first-article-inspection_asdstan_2024.md) — EN 9102:2024 — Aerospace series — First article inspection requirements
- [Frechette et al. 2011](../../sources/m/mbe-tdp-requirements_frechette_2011.md) — Model Based Enterprise Technical Data Package Requirements
- [IAQG 2020](../../sources/a/as9102-forms_iaqg_2020.md) — 9102 Form 1 (Part Number Accountability), Form 2 (Product Accountability — Materials, Special Processes, and Functional Testing), Form 3 (Characteristic Accountability, …
- [Ismailov & Lewis 2024](../../sources/m/model-based-first-article-inspection_ndia_2024.md) — Strategic Standardization: Model-Based First Article Inspection
- [Lockheed Martin Missiles and Fire Control 2026](../../sources/m/mfc-quality-fai-guidebook_lockheed_2024.md) — MFC Supplier First Article Inspection Guidebook
- [Rusu et al. 2019](../../sources/f/fai-in-production-activity_rusu_2019.md) — FAI First Article Inspection in production activity
- [Sandia National Laboratories & Kansas City… 2018](../../sources/m/model-authorized-product-realization_snl_2018.md) — Model Authorized Product Realization (MAP-R) Analysis
- [Society of Japanese Aerospace Companies (SJAC) 2023](../../sources/s/sjac-9102c-public-comment-draft_sjac_2023.md) — SJAC 9102C Kōkū uchū — shokai seihin kensa yōkyū jikō [Aerospace — First article inspection requirements], public-comment draft V3.1
- [Textron Systems 2018](../../sources/s/supplier-fai-instruction-qa-sp52_textron_2018.md) — Supplier First Article Inspection Instruction, QA-SP52 Rev
- [Wikipedia contributors 2025](../../sources/f/first-article-inspection_wikipedia_2026.md) — First article inspection

## Built from

- [areas/P0-01/digest.md](../../../areas/P0-01/digest.md) — L2 topic 8 and its additions (model-based FAI); cross-area notes (DPD/MBD, QIF); L3 gaps (DoD data item)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-01 ("Digital / model-based FAI"); § 3.7

<!-- referenced-by:start -->
## Referenced by

- [Authority conformity inspection and government first article testing](authority-and-government-first-article.md)
- [CAD and PMI inputs](../cad-and-pmi-inputs/README.md)
- [Characteristic lists and DMIS](../cad-and-pmi-inputs/characteristic-lists-and-dmis.md)
- [First article inspection](README.md)
- [First article records and reports](fai-records-and-reports.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: T](../../glossary/t.md)
- [Model-based definition: concept and evidence](../cad-and-pmi-inputs/mbd-concept-and-adoption.md)
- [QIF on the input side](../cad-and-pmi-inputs/qif-product-definition-and-plans.md)
- [Standards for authoring and delivering model-based definitions](../cad-and-pmi-inputs/mbd-practice-standards.md)
<!-- referenced-by:end -->

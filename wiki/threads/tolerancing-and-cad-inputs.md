[Home](../README.md) › [Threads](README.md) › Tolerancing dialects and CAD inputs across the pipeline

# Tolerancing dialects and CAD inputs across the pipeline

A CT measurement is judged against requirements written on a drawing or in a 3D model, in one of several tolerancing dialects, and each dialect can give the same symbol a different meaning.
This page follows those requirements from the drawing or model, through the files that carry them, to alignment, evaluation and the report, and says where each part is described and where the chain breaks.

## In brief

- Two international systems dominate, ISO [geometrical product specifications](../glossary/g.md#geometrical-product-specifications) (GPS) and ASME [geometric dimensioning and tolerancing](../glossary/g.md#geometric-dimensioning-and-tolerancing) (GD&T); national, legacy and process-specific dialects sit beside them, and nearly all texts are paywalled.
- Identical callouts in ISO and ASME can define different [measurands](../glossary/m.md#measurand), and ISO GPS leaves several defaults open.
- Semantic [PMI](../glossary/p.md#pmi) in STEP AP242 and the [QIF](../glossary/q.md#qif) model and plan are the [machine-readable](../glossary/m.md#machine-readable) inputs; one test found 47 % of PMI usable after import into one inspection program.
- Drawings, meshes and characteristic lists are inputs too; drawing readers exist as research methods, but none links what it reads to a CAD feature.
- Open code reads STEP and QIF; no open code evaluates a GD&T zone or builds a [datum](../glossary/d.md#datum) system on measured points.
- The research documents the input routes; comparing them, as the project asks, is left to the design phase.

## The dialects

[Tolerancing: GD&T and GPS](../topics/tolerancing-gdt-gps/README.md) holds the dialects; the record has their texts mostly from previews and catalogue pages.

- ISO GPS: tolerances [ISO 1101:2017](../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md), datums [ISO 5459:2024](../sources/i/iso-5459-datums-datum-systems_iso_2024.md), sizes [ISO 14405-1:2025](../sources/i/iso-14405-1-linear-sizes_iso_2025.md), material requirements [ISO 2692:2021](../sources/i/iso-2692-mmr-lmr-rpr_iso_2021.md), profiles [ISO 1660:2017](../sources/i/iso-1660-profile-tolerancing_iso_2017.md).
- ISO GPS concepts and rules: the operation model [ISO 17450-1:2011](../sources/i/iso-17450-1-model-specification-verification_iso_2011.md), general specifications [ISO 22081:2021](../sources/i/iso-22081-general-geometrical-size-specifications_iso_2021.md), population specifications [ISO 18391:2016](../sources/i/iso-18391-population-specification_iso_2016.md).
- ASME: [ASME Y14.5-2018](../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2018.md) with its mathematical companion [ASME Y14.5.1-2019](../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md); older drawings follow [ASME Y14.5-2009](../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2009.md) or [ASME Y14.5M-1994](../sources/a/asme-y14-5m-dimensioning-tolerancing_asme_1994.md).
- Process-specific: castings [ISO 8062-3:2023](../sources/i/iso-8062-3-castings-general-tolerances_iso_2023.md); castings, forgings and moulded parts in the US [ASME Y14.8-2022](../sources/a/asme-y14-8-castings-forgings-molded-parts_asme_2022.md).
- National: China [GB/T 1182-2018](../sources/g/gbt-1182-geometrical-tolerancing_sac_2018.md), Russia [GOST R 53442-2015](../sources/g/gost-r-53442-geometrical-tolerances_rst_2015.md) [GOST R 2.308-2023](../sources/g/gost-r-2-308-form-location-tolerances_rst_2023.md), Japan [JIS B 0021:1998](../sources/j/jis-b-0021-geometrical-tolerancing_jisc_1998.md) (unverified), Korea [KS A ISO 1101](../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md).
- National, continued: Germany [DIN 2769:2023](../sources/d/din-2769-general-tolerances_din_2023.md), the UK [BS 8888:2020](../sources/b/bs-8888-tpd-specification_bsi_2020.md); legacy Soviet [GOST 24642-81](../sources/g/gost-24642-form-location-tolerances-terms_gosstandart_1981.md) and Polish [PN-78/M-02137](../sources/p/pn-78-m-02137-form-location-tolerances_pkn_1978.md) standards.
- Surface texture: profile [ISO 21920-1:2021](../sources/i/iso-21920-1-surface-texture-indication_iso_2021.md) and areal [ISO 25178-1:2016](../sources/i/iso-25178-1-areal-surface-texture-indication_iso_2016.md) indications.

How ISO and ASME define the measurand differently is on [Differences between ISO GPS and ASME Y14.5](../topics/tolerancing-gdt-gps/iso-asme-differences.md) [Humienny & Zdrojewski 2023](../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md); what a tolerance asks to be measured is on [The measurand and verification of tolerances](../topics/tolerancing-gdt-gps/tolerance-measurand-and-verification.md) [Frizza & Balsamo 2024](../sources/m/measurand-iso-gps-verification_frizza_2024.md).
The national dialects are on [National dialects: Japan, China and Korea](../topics/tolerancing-gdt-gps/national-dialects-asia.md) and [National dialects: Europe and the Americas](../topics/tolerancing-gdt-gps/national-dialects-europe-and-americas.md); the thread [National standards families that parallel ISO](national-standards-families.md) follows them across all subjects.

## The inputs that carry them

[CAD and PMI inputs](../topics/cad-and-pmi-inputs/README.md) holds the input formats and practices.

- STEP AP242 semantic PMI [ISO 10303-242](../sources/i/iso-10303-242_iso_2025.md): written to an implementer practice [CAx Implementor Forum 2024](../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md) and tested in CAD systems [Lipman & Filliben 2020](../sources/t/testing-gdt-implementations-cad_lipman_2020.md). See [STEP application protocols](../topics/cad-and-pmi-inputs/step-application-protocols.md) and [Semantic and presentation PMI](../topics/cad-and-pmi-inputs/semantic-and-presentation-pmi.md).
- QIF model and plans [Dimensional Metrology Standards Consortium 2018a](../sources/q/qif3-mbd-plan-schema_dmsc_2018.md), a chain from product definition to results [Morse et al. 2016](../sources/l/linking-design-tolerancing-metrology_morse_2016.md). See [QIF on the input side](../topics/cad-and-pmi-inputs/qif-product-definition-and-plans.md).
- [Tessellated nominals](../glossary/t.md#tessellated-geometry): [STL](../sources/s/stl-format-description_loc_2025.md), [3MF](../sources/0-9/3mf-core-specification_3mfc_2025.md), AP242 tessellation [CAx Implementor Forum 2019](../sources/r/rp-tessellated-3d-geometry_caxif_2024.md), and additive product definitions [ASME Y14.46](../sources/a/asme-y14-46_asme_2022.md). See [Tessellated nominals and tolerances on meshes](../topics/cad-and-pmi-inputs/tessellated-nominals.md).
- Viewing and legacy formats: [JT](../glossary/j.md#jt) [ISO 14306-1](../sources/i/iso-14306-1_iso_2024.md), PRC [ISO 14739-1](../sources/i/iso-14739-1_iso_2014.md) and [IGES](../glossary/i.md#iges) [IGES 5.3](../sources/i/iges-5-3_uspro_1996.md). See [JT, IGES and 3D PDF](../topics/cad-and-pmi-inputs/lightweight-and-legacy-cad-formats.md).
- [2D drawings](../glossary/e.md#engineering-drawing), vector or raster: quality-control readers [Villena Toro et al. 2023](../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md), a transformer parser [Khan et al. 2025](../sources/p/parsing-engineering-drawings-donut_khan_2025.md), a legacy-drawing pipeline [Maupou et al. 2024](../sources/r/raster-drawing-digitisation-legacy-parts_maupou_2024.md). See [Engineering drawings as an input](../topics/cad-and-pmi-inputs/engineering-drawings-as-input.md) and [Extracting requirements from drawings](../topics/cad-and-pmi-inputs/drawing-requirement-extraction.md).
- [DMIS](../glossary/d.md#dmis) programs [DMIS 5.3](../sources/d/dmis-5-3_dmsc_2016.md), behind a registration wall, and characteristic lists; see [Characteristic lists and DMIS](../topics/cad-and-pmi-inputs/characteristic-lists-and-dmis.md).
- Authoring practice for annotated models: [ISO 16792](../sources/i/iso-16792_iso_2021.md), [ASME Y14.41](../sources/a/asme-y14-41_asme_2019.md), China [GB/T 46849](../sources/g/gbt-46849-mbd-requirements_sac_2025.md), Japan [JIS B 0060](../sources/j/jis-b0060-dtpd-series_jsa_2015.md). See [Standards for authoring and delivering model-based definitions](../topics/cad-and-pmi-inputs/mbd-practice-standards.md) and [National practice for model-based definition](../topics/cad-and-pmi-inputs/national-mbd-practice.md).

PMI is lost in exchange: one study measured 47 % of PMI transferred and evaluable [Ronďoš 2023](../sources/d/drawingless-documentation-engineering_rondos_2023.md); errors in semantic representation have been sorted with an [ontology](../glossary/o.md#ontology) [Chen et al. 2024](../sources/p/pmi-semantic-representation-errors-ontology_chen_2024.md).
See [Testing PMI in CAD software and exchange files](../topics/cad-and-pmi-inputs/pmi-conformance-testing.md).
[Voxel](../glossary/v.md#voxel) and mesh nominals have been proposed for additive parts [Moroni et al. 2017](../sources/g/gps-verification-additive-manufacturing_moroni_2017.md) [Praniewicz et al. 2020](../sources/s/supplemental-surfaces-registration-optical-cmm-xct_praniewicz_2020.md).

## Through the pipeline

- Alignment, [stage L (registration)](../stages/L-registration.md): datums are fitted differently in ISO and ASME; the record has planar datum fits only, and no open source compares datum and [best-fit alignment](../glossary/b.md#best-fit-alignment) on CT data. See [Datum and best-fit alignment](../stages/datum-and-best-fit-alignment.md) and [Datums and datum systems](../topics/tolerancing-gdt-gps/datums-and-datum-systems.md).
- Evaluation, [stage N (dimensional evaluation)](../stages/N-dimensional-evaluation.md): deviations to CAD, fits and [tolerance zones](../glossary/t.md#tolerance-zone); see [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md) and [Fitting geometric elements](../stages/fitting-geometric-elements.md).
- At [D2 (reconstructed volume)](../data-levels/D2-reconstructed-volume.md) [conformity](../glossary/c.md#conformity) can be judged from [grey values](../glossary/g.md#grey-value) without a surface; at [D4 (surface mesh or point cloud)](../data-levels/D4-surface-mesh.md) the methods work on any points.
- Reporting, [stage S (results data model)](../stages/S-results-data-model.md) and [First article inspection](../topics/first-article-inspection/README.md): each characteristic is numbered and reported in drawing units [AS9102 forms](../sources/a/as9102-forms_iaqg_2020.md); ASME has its own reporting standard [ASME Y14.45](../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md). See [Results data model and records](results-and-records.md).

### Characteristic families against algorithms and open code

- Size by [least squares](../glossary/l.md#least-squares-fit): reference algorithms exist; general libraries fit plain least squares.
- Two-point and [statistical size](../glossary/t.md#two-point-size) (ISO 14405): no algorithm source; the leads are walled.
- Form by [minimum zone](../glossary/m.md#minimum-zone): several algorithm families; no open code.
- Datums and [datum systems](../glossary/d.md#datum-reference-frame): constrained planar fits only; no open solver.
- Orientation, location and [position](../glossary/p.md#position-tolerance): written as constrained optimisation; no open code.
- Profile and free form: point-to-surface distances, with open code for [signed distances](../glossary/s.md#signed-distance) to meshes; free-form minimum zone is walled.
- [Runout](../glossary/r.md#runout): nothing found.
- [Wall thickness](../glossary/w.md#wall-thickness): ray, sphere, medial-axis and local-thickness methods, with open code; see [Wall thickness and warpage](../stages/wall-thickness-and-warpage.md).
- ISO 16610 filters: one standard preview, no open profile filter; see [ISO 16610 profile and surface filters](../stages/iso-16610-filters.md).
- [General tolerances](../glossary/g.md#general-tolerance): one implicit 3D approach for DIN 2769 [Steger et al. 2025](../sources/0-9/3d-implicit-general-tolerances-din2769_steger_2025.md); no algorithm.
- Software verification: reference data and test sets exist for least-squares fits only; see [Reference data and testing of fitting software](../stages/fitting-software-reference-data.md).

## Tools

- STEP and PMI: [Open CASCADE Technology](../software/open-cascade-technology.md) with [pythonocc-core](../software/pythonocc-core.md), [CadQuery](../software/cadquery.md) and [Mayo](../software/mayo.md) on top of it; [STEPcode](../software/stepcode.md), [StepParser](../software/stepparser.md), [NIST STEP File Analyzer and Viewer](../software/nist-step-file-analyzer-and-viewer.md).
- QIF: [QIF bindings and samples](../software/qif-bindings-and-samples.md), [qif-validation-tools](../software/qif-validation-tools.md), [qif-brep2mesh](../software/qif-brep2mesh.md).
- Meshes and authoring: [lib3mf](../software/lib3mf.md); [FreeCAD and the FreeCAD-GDT workbench](../software/freecad-and-the-freecad-gdt-workbench.md) for PMI authoring.
- Mayo and Open CASCADE also read IGES; no reader for JT or PRC and no drawing reader was surveyed.
- Forum results named difficulty reading tolerance values from AP242 in one Open CASCADE release; they were not read.
- Licences are on [Licence landscape of the open-source tools](licence-landscape.md).

## Gaps and open questions

- ISO 1101 partitioning and default filter; optional zone [modifiers](../glossary/m.md#modifier); default [roundness](../glossary/r.md#roundness) filter and probe tip.
- The operative measurand for zone specifications; general tolerances and "unless otherwise specified" notes in models.
- Rounding rules; tolerances on tessellated-only nominals; how a file declares its governing standard and edition.
- Stable identifiers from CAD through AP242 and QIF to results; see [Provenance, identifiers and signatures](provenance-and-identifiers.md).
- No input route has been compared with another; the project's request for an optimised input is a design question.

## See also

- [Dimensional evaluation (stage N)](../stages/N-dimensional-evaluation.md) — where tolerances are evaluated.
- [Registration (stage L)](../stages/L-registration.md) — alignment to datums or best fit.
- [Results data model and records](results-and-records.md) — how the verdicts are recorded.
- [National standards families that parallel ISO](national-standards-families.md) — national dialects in all subjects.

## Sources

- [3MF Consortium 2025](../sources/0-9/3mf-core-specification_3mfc_2025.md) — 3D Manufacturing Format — Core Specification & Reference Guide
- [ANSI/DMIS 105.3-2016](../sources/d/dmis-5-3_dmsc_2016.md) — ANSI/DMIS 105.3-2016 — Dimensional Measuring Interface Standard (DMIS) 5.3, Dimensional Metrology Standards Consortium; international counterpart ISO 22093:2011 …
- [ASME Y14.41-2019](../sources/a/asme-y14-41_asme_2019.md) — ASME Y14.41-2019 — Digital Product Definition Data Practices
- [ASME Y14.45-2021](../sources/a/asme-y14-45-measurement-data-reporting_asme_2021.md) — ASME Y14.45-2021 — Measurement Data Reporting
- [ASME Y14.46-2022](../sources/a/asme-y14-46_asme_2022.md) — ASME Y14.46-2022 — Product Definition for Additive Manufacturing
- [ASME Y14.5-2009](../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2009.md) — ASME Y14.5-2009 — Dimensioning and Tolerancing — Engineering Drawing and Related Documentation Practices
- [ASME Y14.5-2018](../sources/a/asme-y14-5-dimensioning-tolerancing_asme_2018.md) — ASME Y14.5-2018 — Dimensioning and Tolerancing
- [ASME Y14.5.1-2019](../sources/a/asme-y14-5-1-mathematical-definition_asme_2019.md) — ASME Y14.5.1-2019 — Mathematical Definition of Dimensioning and Tolerancing Principles
- [ASME Y14.5M-1994](../sources/a/asme-y14-5m-dimensioning-tolerancing_asme_1994.md) — ASME Y14.5M-1994 — Dimensioning and Tolerancing
- [ASME Y14.8-2022](../sources/a/asme-y14-8-castings-forgings-molded-parts_asme_2022.md) — ASME Y14.8-2022 — Castings, Forgings, and Molded Parts — Engineering Product Definition and Related Documentation Practices
- [BS 8888:2020](../sources/b/bs-8888-tpd-specification_bsi_2020.md) — BS 8888:2020 — Technical product documentation and specification
- [CadQuery](../software/cadquery.md)
- [CAx Implementor Forum 2019](../sources/r/rp-tessellated-3d-geometry_caxif_2024.md) — Recommended Practices for 3D Tessellated Geometry
- [CAx Implementor Forum 2024](../sources/r/rp-pmi-representation-presentation-ap242_caxif_2024.md) — Recommended Practices for the Representation and Presentation of Product Manufacturing Information (PMI) (AP242)
- [Chen et al. 2024](../sources/p/pmi-semantic-representation-errors-ontology_chen_2024.md) — Ontology-based methodology for the intelligent detection of product manufacturing information semantic representation errors in the model-based definition
- [Dimensional Metrology Standards Consortium 2018a](../sources/q/qif3-mbd-plan-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas for the input side: QIFDocument.xsd, QIFProduct.xsd (MBD), Features.xsd, Characteristics.xsd, IntermediatesPMI.xsd, …
- [DIN 2769:2023](../sources/d/din-2769-general-tolerances_din_2023.md) — DIN 2769:2023 — Geometrische Produktspezifikation (GPS) — Allgemeintoleranzen
- [FreeCAD and the FreeCAD-GDT workbench](../software/freecad-and-the-freecad-gdt-workbench.md)
- [Frizza & Balsamo 2024](../sources/m/measurand-iso-gps-verification_frizza_2024.md) — The measurand in ISO GPS verification
- [GB/T 1182-2018](../sources/g/gbt-1182-geometrical-tolerancing_sac_2018.md) — GB/T 1182-2018 — 产品几何技术规范（GPS） 几何公差 形状、方向、位置和跳动公差标注 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and …
- [GB/T 46849.1~.9-2025](../sources/g/gbt-46849-mbd-requirements_sac_2025.md) — GB/T 46849.1~.9-2025 — 技术产品文件 基于模型的定义要求 (Technical product documentation — Requirements for model based definition), Parts 1–9. SAMR / SAC, issued 2025-12-31, …
- [GOST 24642-81](../sources/g/gost-24642-form-location-tolerances-terms_gosstandart_1981.md) — ГОСТ 24642-81 — Основные нормы взаимозаменяемости. Допуски формы и расположения поверхностей. Основные термины и определения / Basic norms of interchangeability. …
- [GOST R 2.308-2023](../sources/g/gost-r-2-308-form-location-tolerances_rst_2023.md) — ГОСТ Р 2.308-2023 — Единая система конструкторской документации. Допуски формы и расположения поверхностей. Правила выполнения / GOST R 2.308-2023 Unified system for …
- [GOST R 53442-2015](../sources/g/gost-r-53442-geometrical-tolerances_rst_2015.md) — ГОСТ Р 53442-2015 — Основные нормы взаимозаменяемости. Характеристики изделий геометрические. Установление геометрических допусков. Допуски формы, ориентации, …
- [Humienny & Zdrojewski 2023](../sources/i/iso-gps-asme-definitions-measurands_humienny_2023.md) — ISO GPS and ASME GD&T standards – differences and similarities in definitions of measurands
- [IAQG 2020](../sources/a/as9102-forms_iaqg_2020.md) — 9102 Form 1 (Part Number Accountability), Form 2 (Product Accountability — Materials, Special Processes, and Functional Testing), Form 3 (Characteristic Accountability, …
- [ISO 10303-242:2025](../sources/i/iso-10303-242_iso_2025.md) — ISO 10303-242:2025 — Industrial automation systems and integration — Product data representation and exchange — Part 242: Application protocol: Managed model-based 3D …
- [ISO 1101:2017](../sources/i/iso-1101-geometrical-tolerancing_iso_2017.md) — ISO 1101:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, location and run-out
- [ISO 14306-1:2024](../sources/i/iso-14306-1_iso_2024.md) — ISO 14306-1:2024 — Industrial automation systems and integration — JT file format specification for 3D visualization — Part 1: Overview and fundamental principles
- [ISO 14405-1:2025](../sources/i/iso-14405-1-linear-sizes_iso_2025.md) — ISO 14405-1:2025 — Geometrical product specifications (GPS) — Dimensional tolerancing — Part 1: Linear sizes
- [ISO 14739-1:2014](../sources/i/iso-14739-1_iso_2014.md) — ISO 14739-1:2014 — Document management — 3D use of Product Representation Compact (PRC) format — Part 1: PRC 10001
- [ISO 1660:2017](../sources/i/iso-1660-profile-tolerancing_iso_2017.md) — ISO 1660:2017 — Geometrical product specifications (GPS) — Geometrical tolerancing — Profile tolerancing
- [ISO 16792:2021](../sources/i/iso-16792_iso_2021.md) — ISO 16792:2021 — Technical product documentation — Digital product definition data practices
- [ISO 17450-1:2011](../sources/i/iso-17450-1-model-specification-verification_iso_2011.md) — ISO 17450-1:2011 — Geometrical product specifications (GPS) — General concepts — Part 1: Model for geometrical specification and verification
- [ISO 18391:2016](../sources/i/iso-18391-population-specification_iso_2016.md) — ISO 18391:2016 — Geometrical product specifications (GPS) — Population specification
- [ISO 21920-1:2021](../sources/i/iso-21920-1-surface-texture-indication_iso_2021.md) — ISO 21920-1:2021 — Geometrical product specifications (GPS) — Surface texture: Profile — Part 1: Indication of surface texture
- [ISO 22081:2021](../sources/i/iso-22081-general-geometrical-size-specifications_iso_2021.md) — ISO 22081:2021 — Geometrical product specifications (GPS) — Geometrical tolerancing — General geometrical specifications and general size specifications
- [ISO 25178-1:2016](../sources/i/iso-25178-1-areal-surface-texture-indication_iso_2016.md) — ISO 25178-1:2016 — Geometrical product specifications (GPS) — Surface texture: Areal — Part 1: Indication of surface texture
- [ISO 2692:2021](../sources/i/iso-2692-mmr-lmr-rpr_iso_2021.md) — ISO 2692:2021 — Geometrical product specifications (GPS) — Geometrical tolerancing — Maximum material requirement (MMR), least material requirement (LMR) and reciprocity …
- [ISO 5459:2024](../sources/i/iso-5459-datums-datum-systems_iso_2024.md) — ISO 5459:2024 — Geometrical product specifications (GPS) — Geometrical tolerancing — Datums and datum systems
- [ISO 8062-3:2023](../sources/i/iso-8062-3-castings-general-tolerances_iso_2023.md) — ISO 8062-3:2023 — Geometrical product specifications (GPS) — Dimensional and geometrical tolerances for moulded parts — Part 3: General dimensional and geometrical …
- [JIS B 0021:1998](../sources/j/jis-b-0021-geometrical-tolerancing_jisc_1998.md) — JIS B 0021:1998 — 製品の幾何特性仕様（GPS）—幾何公差表示方式—形状，姿勢，位置及び振れの公差表示方式 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerancing of form, orientation, …
- [JIS B 0060-1…-10](../sources/j/jis-b0060-dtpd-series_jsa_2015.md) — JIS B 0060-1…-10 — デジタル製品技術文書情報 (Digital technical product documentation, DTPD), Japanese Standards Association / JISC. Parts 1–2 established October 2015; parts 3–4 …
- [Khan et al. 2025](../sources/p/parsing-engineering-drawings-donut_khan_2025.md) — Automated Parsing of Engineering Drawings for Structured Information Extraction Using a Fine-tuned Document Understanding Transformer
- [KS A ISO 1101](../sources/k/ks-a-iso-1101-geometrical-tolerancing_kats_2021.md) — KS A ISO 1101 — 제품의 형상 명세(GPS) — 기하 공차 — 형상, 자세, 위치 및 흔들림 공차 / Geometrical product specifications (GPS) — Geometrical tolerancing — Tolerances of form, orientation, …
- [lib3mf](../software/lib3mf.md)
- [Library of Congress 2025e](../sources/s/stl-format-description_loc_2025.md) — STL (STereoLithography) File Format Family
- [Lipman & Filliben 2020](../sources/t/testing-gdt-implementations-cad_lipman_2020.md) — Testing Implementations of Geometric Dimensioning and Tolerancing in CAD Software
- [Maupou et al. 2024](../sources/r/raster-drawing-digitisation-legacy-parts_maupou_2024.md) — Automatic raster engineering drawing digitisation for legacy parts towards advanced manufacturing
- [Mayo](../software/mayo.md)
- [Moroni et al. 2017](../sources/g/gps-verification-additive-manufacturing_moroni_2017.md) — Geometrical product specification and verification in additive manufacturing
- [Morse et al. 2016](../sources/l/linking-design-tolerancing-metrology_morse_2016.md) — Interoperability: linking design and tolerancing with metrology
- [NIST STEP File Analyzer and Viewer](../software/nist-step-file-analyzer-and-viewer.md)
- [Open CASCADE Technology](../software/open-cascade-technology.md)
- [PN-78/M-02137](../sources/p/pn-78-m-02137-form-location-tolerances_pkn_1978.md) — PN-78/M-02137 — Tolerancje kształtu i położenia. Nazwy i określenia / Tolerances of form and location — names and definitions
- [Praniewicz et al. 2020](../sources/s/supplemental-surfaces-registration-optical-cmm-xct_praniewicz_2020.md) — Exploring Registration of Optical, CMM and XCT for Verification of Supplemental Surfaces to Define AM Lattices: Application to Cylindrical and Spherical Surfaces
- [pythonocc-core](../software/pythonocc-core.md)
- [QIF bindings and samples](../software/qif-bindings-and-samples.md)
- [qif-brep2mesh](../software/qif-brep2mesh.md)
- [qif-validation-tools](../software/qif-validation-tools.md)
- [Ronďoš 2023](../sources/d/drawingless-documentation-engineering_rondos_2023.md) — Bezvýkresová dokumentace ve strojírenství
- [Steger et al. 2025](../sources/0-9/3d-implicit-general-tolerances-din2769_steger_2025.md) — 3D-i-Allgemeintoleranzen: 3D-Modellierung mit impliziten Allgemeintoleranzen in Anlehnung an DIN ISO 2768-1/2 bzw
- [STEPcode](../software/stepcode.md)
- [StepParser](../software/stepparser.md)
- [US Product Data Association / IGES/PDES… 1996](../sources/i/iges-5-3_uspro_1996.md) — Initial Graphics Exchange Specification IGES 5.3 (ANSI/US PRO/IPO-100-1996), 23 September 1996 (status: ANSI approval lapsed 2006; no further versions)
- [Villena Toro et al. 2023](../sources/o/ocr-engineering-drawings-quality-control_villenatoro_2023.md) — Optical character recognition on engineering drawings to achieve automation in production quality control

## Built from

- [overviews/T12.md](../../overviews/T12.md) — § 4.4; § 5.2 "Dimensional evaluation" and "Registration and fusion"
- [overviews/P0.md](../../overviews/P0.md) — § 3.7 (tolerance semantics, PMI, measurand); § 5.1 blocks T04, T05
- [PROJECT.md](../../PROJECT.md) — "Inputs"

<!-- referenced-by:start -->
## Referenced by

- [Cross-cutting threads](README.md)
- [Datum and best-fit alignment](../stages/datum-and-best-fit-alignment.md)
- [Deviation to CAD and tolerance assessment](../stages/deviation-to-cad-and-tolerance-assessment.md)
- [Dimensional evaluation (stage N)](../stages/N-dimensional-evaluation.md)
- [Gaps and open questions](gaps-and-open-questions.md)
- [Gaps by subject](gaps-by-subject.md)
- [Known inconsistencies in the research record](../about/record-inconsistencies.md)
- [National standards families that parallel ISO](national-standards-families.md)
<!-- referenced-by:end -->

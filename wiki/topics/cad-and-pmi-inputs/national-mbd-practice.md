[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › National practice for model-based definition

# National practice for model-based definition

Several countries have their own standards for 3D annotated models, alongside ISO 16792 and ASME Y14.41, and their industries publish guidelines and example data.
A supplier's model may follow any of them, so an inspection that reads characteristics from models meets these national variants.

## In brief

- Japan has the JIS B 0060 series on digital technical product documentation (DTPD), built from automotive guidelines and fed into the ISO 16792 revision.
- Japanese carmakers publish CAD requirements for the 3D annotated model and public example data sets.
- China has GB/T 24734 (2009, adapted from ISO 16792:2006) and a new nine-part MBD series GB/T 46849 (2025), with parts on inspection data and data checking.
- Russia and the CIS make the electronic geometric model a design document under the ESKD standard ГОСТ 2.052 and its 2024 Russian successor.
- Germany has VDA 4953 (simplified and drawing-free documentation) and VDA 4955 (CAD data quality).
- French-language aerospace theses from Québec studied moving drawing content into annotated models and archiving them.
- No Korean MBD literature or KS adoption record was found; most national texts were known only from catalogues.

## Japan

- The JIS B 0060 series, "digital technical product documentation" ([DTPD](../../glossary/d.md#dtpd)), has ten parts [JIS B 0060-1…-10](../../sources/j/jis-b0060-dtpd-series_jsa_2015.md):
  - 1 general, 2 vocabulary, 3 design-model representation, 4 dimensions and tolerances, 5 geometric tolerances, 6 welding, 7 surface texture;
  - 8 non-displayed requirements (attributes), 9 general matters and management information, 10 assembly 3D annotated models;
  - parts 1 and 2 date from 2015, parts 3 and 4 from 2017, parts 8 and 9 from 2021; part 10 was planned and its status is not confirmed.
  - The texts were not read; the Japanese standards web service was in maintenance during the research.
- A 2017 review describes the series' background [Kanada 2017](../../sources/d/dtpd-3d-drawing-standard_kanada_2017.md):
  - developed from about 2013 with the automotive and electronics industry associations, whose own guidelines for "3D-only drawings" came first;
  - it builds on ASME Y14.41 and ISO 16792, and says ISO 16792:2006 contained indications that 3D CAD could not reproduce;
  - its vocabulary includes the [3D annotated model](../../glossary/0-9.md#3d-annotated-model) (3DA model), displayed requirements ([annotations](../../glossary/a.md#annotation)), non-displayed requirements ([attributes](../../glossary/m.md#model-attribute)) and the [annotation plane](../../glossary/a.md#annotation-plane);
  - [Theoretically exact dimensions](../../glossary/t.md#theoretically-exact-dimension) are held in the model but intentionally not displayed.
- Automotive slides from 2020 give the history: JAMA started in 2003, a 3D-plus-2D guideline in 2004, a 3DA model guideline in 2008 with SASIG, and which JIS parts were fed into the ISO 16792 revision [Sarakai 2020](../../sources/j/jis-b0060-dtpd-development_jama_2020.md).
  - Examples of 3D-specific practice: attribute tables of hole coordinates, sizes and [position tolerances](../../glossary/p.md#position-tolerance) in place of annotated theoretically exact dimensions; [title block](../../glossary/t.md#title-block), parts list and notes as separate data items in assembly models.
  - The automotive association had a task on tools that verify the identity of translated data.
- The JAMA/JAPIA CAD requirements guideline for the 3D annotated model (version 4.0, January 2026, 146 pages) states what CAD systems must support so that a 3DA model can be the product definition [JAMA/JAPIA 2026](../../sources/c/cad-requirements-guideline-v4_jama_2026.md):
  - each requirement cites the JIS B 0060 clause it serves;
  - it asks for listing all size and geometric tolerances, linking dimensions to feature control frames, setting a [general tolerance](../../glossary/g.md#general-tolerance) class, and indicating tolerances directly or as attributes;
  - it covers datum targets, datums on cylinders and cones, composite position and projected tolerance;
  - virtual elements used as annotation targets must have links to source geometry that measurement software can read;
  - downstream manufacturing and quality requirements are named as future work.
- The JAMA "exemplar data" manual describes public 3DA data sets: seven parts published in July 2024, then a moulded instrument panel [JAMA 2026](../../sources/r/reference-data-manual-instrument-panel_jama_2026.md):
  - the stated use is as an authoring reference and as test data for translation and exchange checks, also outside the car industry and outside Japan;
  - the authoring policy leaves dimensions without tolerances unannotated, because the CAD geometry itself is the theoretically exact definition and can be measured;
  - design instructions were moved into the model tree and properties to avoid annotation overload, which the team calls the "hedgehog problem";
  - the data sets sit behind an anonymous questionnaire and were not downloaded.
- Japanese research on the quality of exchanged models is on [Checking the quality of a supplied definition](definition-quality-checking.md); drawing-recognition research is on [Extracting requirements from drawings](drawing-requirement-extraction.md).

## China

- GB/T 24734.1~.11-2009, "[digital product definition](../../glossary/d.md#digital-product-definition) data practices", adapts ISO 16792:2006 in eleven parts [GB/T 24734.1~.11-2009](../../sources/g/gbt-24734_sac_2009.md).
  - Part 1 holds terms and part 4 requirements for the design model; it was listed as valid by a reseller in October 2025.
- GB/T 46849.1~.9-2025, "requirements for model based definition", was issued at the end of 2025 and took effect in April 2026 [GB/T 46849.1~.9-2025](../../sources/g/gbt-46849-mbd-requirements_sac_2025.md):
  - parts: 1 general, 2 3D annotation, 3 design data, 4 process data, 5 inspection data, 6 service data, 7 data organisation, 8 data check, 9 data release;
  - part 5 covers model-based inspection data, its association with the geometric model, and release of test-result data;
  - part 8 covers checking model-based data at design, process, manufacturing, test and service stages;
  - part 3 still cites GB/T 24734, so the 2009 series stays in force alongside; the text is known from reseller previews only.
- Chinese research on dimension completeness and PMI exchange is on [Checking the quality of a supplied definition](definition-quality-checking.md) and [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md).

## Russia and the CIS

- ГОСТ 2.052, part of the unified design documentation system (ESKD), makes the [electronic geometric model](../../glossary/e.md#electronic-geometric-model) of a product a design document [GOST 2.052-2021](../../sources/g/gost-2-052-electronic-product-model_rst_2021.md):
  - editions 2006, 2015 and 2021 (interstate); in Russia ГОСТ Р 2.052-2024 replaced it from 1 January 2026;
  - part-specific rules are in ГОСТ 2.056 (electronic model of a part), and ГОСТ 2.053 covers the electronic product structure;
  - no authorised free copy was found.
- A Belarusian practice report on "drawingless" ESKD documentation states that the model consists of 3D geometry, attributes and 3D annotations, readable by people and machines [Koltsova & Kadolich 2023](../../sources/0-9/3d-model-primary-source-quality_koltsova_2023.md):
  - expected content includes mass, material, technical requirements, dimensions with limit deviations, form and location tolerances and datums, fits, threads, [roughness](../../glossary/r.md#roughness), joint designations, coating zones, inspection requirements and marking;
  - named downstream uses include automatic generation of inspection characteristics and automatic CMM programming.

## Germany

- VDA 4953 on simplified drawings and [drawingless product documentation](../../glossary/d.md#drawingless-product-documentation) is on [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md) [VDA 4953-1](../../sources/v/vda-4953_vda_2014.md).
- VDA 4955 on the scope and quality of CAD data is on [Checking the quality of a supplied definition](definition-quality-checking.md) [VDA 4955](../../sources/v/vda-4955-cad-data-quality_vda_2002.md).
- A search of the German national library found no German-language research on PMI semantics.

## France and Québec

- Three theses of one Québec aerospace project studied the elimination of drawings: interviews and process re-engineering [Quintana 2011](../../sources/e/elimination-dessins-modification-ingenierie_quintana_2011.md), transposing annotations into the model [Venne 2009](../../sources/t/transposition-annotations-maquette-aeronautique_venne_2009.md), and long-term archiving in [3D PDF](../../glossary/0-9.md#3d-pdf) [Kheddouci 2010](../../sources/a/archivage-maquette-annotee-pdf3d_kheddouci_2010.md).
  - Their results are on [Model-based definition: concept and evidence](mbd-concept-and-adoption.md) and [Validating translations and archiving CAD](cad-translation-validation-and-archiving.md).
- No French aerospace or national MBD guide was found.

## Other countries

- Czech: a bachelor's thesis reviews MBD and measures PMI transfer into an inspection program; see [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md) [Ronďoš 2023](../../sources/d/drawingless-documentation-engineering_rondos_2023.md).
- Finland: a doctoral thesis studies MBD across a network of small mechanical-engineering firms; see [Model-based definition: concept and evidence](mbd-concept-and-adoption.md) [Uski 2024](../../sources/m/mbd-manufacturing-ecosystems_uski_2024.md).
- Korea: no Korean-language MBD or PMI literature and no KS adoption record were found.

## Gaps and open questions

- The JIS, GB/T and GOST texts were not read; their content is known from catalogues, previews and secondary sources.
- The status of JIS B 0060 part 10 and of the related Russian standards ГОСТ 2.056-2021 and ГОСТ Р 2.057.
- How a national annotation policy, such as leaving untoleranced dimensions unannotated, is recognised by an inspection program that reads the model.

## See also

- [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md) — ISO 16792, ASME Y14.41 and the US defence data package.
- [National dialects: Japan, China and Korea](../tolerancing-gdt-gps/national-dialects-asia.md) — Japanese, Chinese and Korean tolerancing dialects.
- [National dialects: Europe and the Americas](../tolerancing-gdt-gps/national-dialects-europe-and-americas.md) — Russian, German, French and other tolerancing dialects.
- [National first article regimes](../first-article-inspection/fai-national-regimes.md) — national first-article regimes.

## Sources

- [GB/T 24734.1~.11-2009](../../sources/g/gbt-24734_sac_2009.md) — GB/T 24734.1~.11-2009 — 技术产品文件 数字化产品定义数据通则 (Technical product documentation — Digital product definition data practices), Parts 1–11
- [GB/T 46849.1~.9-2025](../../sources/g/gbt-46849-mbd-requirements_sac_2025.md) — GB/T 46849.1~.9-2025 — 技术产品文件 基于模型的定义要求 (Technical product documentation — Requirements for model based definition), Parts 1–9. SAMR / SAC, issued 2025-12-31, …
- [GOST 2.052-2021](../../sources/g/gost-2-052-electronic-product-model_rst_2021.md) — ГОСТ 2.052-2021 — Единая система конструкторской документации. Электронная модель изделия. Общие положения
- [JAMA 2026](../../sources/r/reference-data-manual-instrument-panel_jama_2026.md) — お手本データの解説 — インストルメントパネル (Reference Data Manual, Instrument Panel), 31 March 2026
- [JAMA/JAPIA 2026](../../sources/c/cad-requirements-guideline-v4_jama_2026.md) — JAMA/JAPIA CAD機能要求ガイドライン for 3D Annotated Model, JAMAEIC061 V4.0 (January 2026; V1.0 2009, V2.0 2021, V3.0 2024)
- [JIS B 0060-1…-10](../../sources/j/jis-b0060-dtpd-series_jsa_2015.md) — JIS B 0060-1…-10 — デジタル製品技術文書情報 (Digital technical product documentation, DTPD), Japanese Standards Association / JISC. Parts 1–2 established October 2015; parts 3–4 …
- [Kanada 2017](../../sources/d/dtpd-3d-drawing-standard_kanada_2017.md) — DTPD（3D製図）規格（その現状と今後）
- [Kheddouci 2010](../../sources/a/archivage-maquette-annotee-pdf3d_kheddouci_2010.md) — L'archivage à long terme de la maquette numérique 3D annotée
- [Koltsova & Kadolich 2023](../../sources/0-9/3d-model-primary-source-quality_koltsova_2023.md) — 3D-модель первоисточник качества изделий и синергии современных цифровых технологий
- [Quintana 2011](../../sources/e/elimination-dessins-modification-ingenierie_quintana_2011.md) — Vers l'élimination des dessins d'ingénierie des processus de modification d'ingénierie en aéronautique
- [Ronďoš 2023](../../sources/d/drawingless-documentation-engineering_rondos_2023.md) — Bezvýkresová dokumentace ve strojírenství
- [Sarakai 2020](../../sources/j/jis-b0060-dtpd-development_jama_2020.md) — JIS DTPDに準じたJAMA 組立3DAモデル CAD/PDM機能ガイドラインの紹介
- [Uski 2024](../../sources/m/mbd-manufacturing-ecosystems_uski_2024.md) — Model-Based Definition in Manufacturing Ecosystems: A Case of Finnish Mechanical Engineering Industry
- [VDA 4953-1](../../sources/v/vda-4953_vda_2014.md) — VDA 4953-1 — Vereinfachte Zeichnung (simplified drawing) and VDA 4953-2:2014-11 Zeichnungslose Produktdokumentation (ZPD) / Drawing-free Product Documentation, Verband …
- [VDA 4955](../../sources/v/vda-4955-cad-data-quality_vda_2002.md) — VDA 4955 — Umfang und Qualität von CAD/CAM-Daten (Scope and quality of CAD/CAM data), Verband der Automobilindustrie, AG Datenqualität; parts 4955/1 and 4955/2
- [Venne 2009](../../sources/t/transposition-annotations-maquette-aeronautique_venne_2009.md) — Capture des annotations au sein de la maquette numérique en développement de produits aéronautiques

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — language-sweep section (national MBD practice by country, terminology); L2 "MBD authoring and delivery practice standards"
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (practice standards); § 3.10
- [AREAS.md](../../../AREAS.md) — scope additions for P0-03

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Disagreements between sources, and key years](../../about/source-disagreements-and-key-years.md)
- [Glossary: 0-9](../../glossary/0-9.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: E](../../glossary/e.md)
- [Model-based definition: concept and evidence](mbd-concept-and-adoption.md)
- [National report conventions](../report-formats/national-report-conventions.md)
- [National standards families that parallel ISO](../../threads/national-standards-families.md)
- [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md)
- [Tolerancing dialects and CAD inputs across the pipeline](../../threads/tolerancing-and-cad-inputs.md)
<!-- referenced-by:end -->

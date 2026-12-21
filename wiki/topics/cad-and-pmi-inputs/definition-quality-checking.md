[Home](../../README.md) › [Topics](../README.md) › [CAD and PMI inputs](README.md) › Checking the quality of a supplied definition

# Checking the quality of a supplied definition

A supplied model can be geometrically broken, its annotations can be attached to the wrong faces, or its dimensioning can be incomplete, even when it looks right on screen.
Industry criteria and research describe what is checked before a definition is used downstream, from gaps between faces to missing tolerances and wrong datum references.

## In brief

- [Product data quality](../../glossary/p.md#product-data-quality) (PDQ) checks look for geometric [defects](../../glossary/d.md#defect) in exchanged [CAD models](../../glossary/c.md#cad-model): gaps, overlaps, kinks, inverted normals, tiny elements.
- German automotive VDA 4955 and the international SASIG guidelines set such criteria; ISO 10303-59 carries criteria and check results inside STEP.
- US defence practice adds 66 geometry criteria and 10 categories of annotation quality.
- A taxonomy sorts model quality into morphologic, syntactic and semantic levels; available tools mostly check the low levels.
- [Semantic representation errors](../../glossary/s.md#semantic-representation-error) in PMI may be invisible but break machine reading; one study sorts them into four classes.
- Japanese and Chinese research checks semantic PMI in STEP files and the completeness of 3D dimensioning.
- QIF puts a check of the tolerance definitions, and of whether a part can be measured with available resources, before the plan.

## Geometric data quality

- VDA 4955, "Scope and quality of CAD/CAM data", defines check criteria for the geometric quality of exchanged CAD models, used to align geometry-checking programs [VDA 4955](../../sources/v/vda-4955-cad-data-quality_vda_2002.md):
  - defects targeted include gaps and overlaps between faces, kink angles, inverted normals, duplicate elements, tiny curves or segments, and violated minimum radii;
  - carmaker-specific criteria are kept as selectable profiles, and suppliers generally check with their customer's criteria;
  - its international counterpart is the SASIG PDQ guidelines (ISO/PAS 26183:2006); the VDA text is known only from a 2002 trade article and secondary descriptions.
- The NIST pilot checked model data quality before downstream use against MIL-STD-31000A Appendix C and the SASIG, VDA and JAMA criteria [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md).
- MIL-STD-31000A Appendix C has 66 geometry criteria and 10 categories of annotation-quality criteria [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md).
  - The annotation criteria do not cover an annotation presented correctly but missing its semantics.
- A Japanese university series from 2003 to 2005 argued that PDQ criteria must be stated without ambiguity in terms of model description, topology and geometry, because CAD systems differ in representation and internal tolerance values [Tanaka et al. 2003](../../sources/s/stepbased-pdq-assurance_tanaka_2004.md).
  - It proposed expressing the criteria in STEP and classified check items by how each is measured; only abstracts were read.

## Quality data in STEP and QIF

- ISO 10303-59, "Quality of product shape data", represents PDQ criteria with their measurement requirements, and quality inspection results, in STEP [ISO 10303-59](../../sources/i/iso-10303-59_iso_2021.md):
  - it is meant for declaring and assuring quality and recording check results, so exchanged data carry their quality with them;
  - editions 2008, 2014 and 2021; the 2021 edition extends the scope to shape-related data;
  - per catalogue summaries, AP242 uses its resources for quality criteria and inspection results.
- Its development was Japanese-led and built on the carmakers' joint PDQ guideline [Hiraoka et al. 2006](../../sources/i/iso-10303-59-shape-data-quality-development_hiraoka_2006.md).
- A QIF document has sections for [validation](../../glossary/v.md#validation) counts and for product data quality [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md).
- [Validation properties](../../glossary/v.md#validation-property), which check that data survived a translation, are on [Validating translations and archiving CAD](cad-translation-validation-and-archiving.md).

## Levels of model quality

- A survey defines a taxonomy of CAD model quality on two axes [González-Lluch et al. 2017](../../sources/c/cad-model-quality-testing-survey_gonzalezlluch_2017.md):
  - representation type: explicit (B-rep and mesh) or procedural (feature-based);
  - three levels: morphologic (geometric and topological correctness), syntactic (proper use of modelling conventions) and semantic (keeping design intent for modification and reuse).
- Example errors per cell include open shells, inconsistent facet orientation and non-manifold elements in meshes, geometric against topological errors in B-reps, and lost design intent or undetected datums.
- Its stated conclusion: available tools mostly address low-semantic-level errors; higher semantic quality such as design intent is largely uncovered.
  - Its survey of commercial checking products was not used.

## Errors in semantic PMI

- A Chinese ontology-based study classes semantic representation errors in the PMI of an MBD model [Chen et al. 2024](../../sources/p/pmi-semantic-representation-errors-ontology_chen_2024.md):
  - associated-object errors: a linear size attached to points or edges instead of two proper elements, a tolerance on an inappropriate element, a datum feature symbol on an edge where a surface is required;
  - structural errors: missing, repeated or redundant dimensions;
  - parameter errors: misused [modifiers](../../glossary/m.md#modifier) and inconsistent values among tolerances on one element, for example an orientation value that must exceed the form value, or circular [runout](../../glossary/r.md#runout) below total runout;
  - symbol errors as a fourth class.
- Errors are found by [ontology](../../glossary/o.md#ontology) rules over PMI extracted from the CAD model and fed back to the designer; it covers GD&T, datum and [roughness](../../glossary/r.md#roughness) annotations.
- A Japanese series checks the PDQ of semantic PMI in exchanged STEP files of [3D annotated models](../../glossary/0-9.md#3d-annotated-model) [Kono et al. 2025](../../sources/p/pmi-product-data-quality-3da-verification_kono_2025.md):
  - the stated problem is that exchanged STEP data may lack the semantics even when the PMI looks present;
  - its three reports cover geometric tolerances, tolerances with datums and tolerances with modifiers, and show defects on the model; only abstracts were read.
- The 2014 QIF demonstration checked the correctness of tolerance definitions before creating the inspection plan [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md).
- [Design for inspection](../../glossary/d.md#design-for-inspection) checks before release that a definition is measurable with the organisation's rules and resources [Morse et al. 2016](../../sources/l/linking-design-tolerancing-metrology_morse_2016.md).

## Completeness of dimensioning

- Three Chinese studies check whether the dimensions on a 3D model are complete, neither missing nor redundant ([dimensioning completeness](../../glossary/d.md#dimensioning-completeness)); only abstracts were read:
  - a mapping-matrix method relates engineering dimensions to the parametric modelling parameters and derives completeness criteria from the reduced matrix [Luo et al. 2018](../../sources/d/dimension-completeness-mapping-matrix_luo_2018.md);
  - a rigid-body method handles cyclic constraints, adds virtual dimensions and classes each dimension into four completeness states [Cheng et al. 2015a](../../sources/d/dimension-completeness-rigid-body_cheng_2015.md);
  - a combined method checks annotation through a CAD interface, compares rendered views with a database by structural similarity, and searches the dimension graph for redundant or missing dimensions [Liu et al. 2025](../../sources/m/mbd-model-information-completeness-check_liu_2025.md).
- A 1991 Japanese system checked 2D CAD drawings for missing dimensions and wrong values; see [Extracting requirements from drawings](drawing-requirement-extraction.md) [Li et al. 1991](../../sources/d/drawing-dimension-check-cad-drawings_li_1991.md).

## Checks in national practice

- The Chinese MBD series has a part on checking model-based data at design, process, manufacturing, test and service stages: methods, items, process and results [GB/T 46849.1~.9-2025](../../sources/g/gbt-46849-mbd-requirements_sac_2025.md).
- A Belarusian practice report names checks of attributes against company rules, associativity, dimension chains, sufficiency of annotations, geometric integrity and manufacturability [Koltsova & Kadolich 2023](../../sources/0-9/3d-model-primary-source-quality_koltsova_2023.md).
- Japanese automotive work includes tools that verify the identity of translated data [Sarakai 2020](../../sources/j/jis-b0060-dtpd-development_jama_2020.md).

## Gaps and open questions

- Which semantic errors in a supplied definition must be detected before inspection planning; the research gives error classes and a test strategy, not a required list.
- The VDA 4955 and ISO 10303-59 texts were not read, and the SASIG guidelines have no entry.
- Most Japanese and Chinese studies were read as abstracts only.

## See also

- [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md) — testing CAD systems and translators for PMI.
- [Validating translations and archiving CAD](cad-translation-validation-and-archiving.md) — validation properties and archiving.
- [Semantic and presentation PMI](semantic-and-presentation-pmi.md) — what semantic PMI is.
- [Data quality and limits (stage P)](../../stages/P-data-quality.md) — data-quality checks on the CT side.

## Sources

- [Chen et al. 2024](../../sources/p/pmi-semantic-representation-errors-ontology_chen_2024.md) — Ontology-based methodology for the intelligent detection of product manufacturing information semantic representation errors in the model-based definition
- [Cheng et al. 2015a](../../sources/d/dimension-completeness-rigid-body_cheng_2015.md) — 利用刚性体识别的三维尺寸标注完备性检查
- [Dimensional Metrology Standards Consortium 2018a](../../sources/q/qif3-mbd-plan-schema_dmsc_2018.md) — Quality Information Framework (QIF) 3.0 — XML schemas for the input side: QIFDocument.xsd, QIFProduct.xsd (MBD), Features.xsd, Characteristics.xsd, IntermediatesPMI.xsd, …
- [GB/T 46849.1~.9-2025](../../sources/g/gbt-46849-mbd-requirements_sac_2025.md) — GB/T 46849.1~.9-2025 — 技术产品文件 基于模型的定义要求 (Technical product documentation — Requirements for model based definition), Parts 1–9. SAMR / SAC, issued 2025-12-31, …
- [González-Lluch et al. 2017](../../sources/c/cad-model-quality-testing-survey_gonzalezlluch_2017.md) — A survey on 3D CAD model quality assurance and testing tools
- [Hedberg et al. 2016b](../../sources/t/testing-digital-thread_hedberg_2016.md) — Testing the Digital Thread in Support of Model-Based Manufacturing and Inspection
- [Hiraoka et al. 2006](../../sources/i/iso-10303-59-shape-data-quality-development_hiraoka_2006.md) — 形状データ品質の国際規格ISO 10303-59の開発
- [Huang et al. 2016](../../sources/q/qif-end-to-end-demo-imts_huang_2016.md) — End-to-end Demonstration of the Quality Information Framework (QIF) Standard at the International Manufacturing Technology Show (IMTS) 2014
- [ISO 10303-59](../../sources/i/iso-10303-59_iso_2021.md) — ISO 10303-59 — Industrial automation systems and integration — Product data representation and exchange — Part 59: Integrated generic resource: Quality of product shape …
- [Koltsova & Kadolich 2023](../../sources/0-9/3d-model-primary-source-quality_koltsova_2023.md) — 3D-модель первоисточник качества изделий и синергии современных цифровых технологий
- [Kono et al. 2025](../../sources/p/pmi-product-data-quality-3da-verification_kono_2025.md) — 3DAモデルにおける国際標準に基づいた製品製造情報に関する製品データ品質の検証（第1報–第3報）
- [Li et al. 1991](../../sources/d/drawing-dimension-check-cad-drawings_li_1991.md) — CAD作図された機械図面に対するコンピュータ支援寸法検図システム (第1報) 一面図の局所寸法検図について
- [Lipman & Filliben 2020](../../sources/t/testing-gdt-implementations-cad_lipman_2020.md) — Testing Implementations of Geometric Dimensioning and Tolerancing in CAD Software
- [Liu et al. 2025](../../sources/m/mbd-model-information-completeness-check_liu_2025.md) — 基于模型定义的三维模型信息完备性检查技术研究
- [Luo et al. 2018](../../sources/d/dimension-completeness-mapping-matrix_luo_2018.md) — 三维零件模型工程尺寸完备性检查算法
- [Morse et al. 2016](../../sources/l/linking-design-tolerancing-metrology_morse_2016.md) — Interoperability: linking design and tolerancing with metrology
- [Sarakai 2020](../../sources/j/jis-b0060-dtpd-development_jama_2020.md) — JIS DTPDに準じたJAMA 組立3DAモデル CAD/PDM機能ガイドラインの紹介
- [Tanaka et al. 2003](../../sources/s/stepbased-pdq-assurance_tanaka_2004.md) — STEPに基づく製品データ品質保証に関する研究 (第1報–第5報) / STEP製品データ交換のためのデータ品質管理に関する研究 (第4–5報)
- [VDA 4955](../../sources/v/vda-4955-cad-data-quality_vda_2002.md) — VDA 4955 — Umfang und Qualität von CAD/CAM-Daten (Scope and quality of CAD/CAM data), Verband der Automobilindustrie, AG Datenqualität; parts 4955/1 and 4955/2

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — language-sweep section (quality checks on a supplied definition); L2 "Characteristic lists and definition quality"; "Semantic vs presentation PMI" (quality criteria); L3 open questions
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03 (definition quality / PDQ cluster)
- [AREAS.md](../../../AREAS.md) — scope additions for P0-03 (product data quality, quality checks on a supplied definition)

<!-- referenced-by:start -->
## Referenced by

- [CAD and PMI inputs](README.md)
- [Digital maturity of the quality infrastructure and machine-readable standards](../digital-quality-infrastructure/digital-maturity-and-machine-readable-standards.md)
- [Extracting requirements from drawings](drawing-requirement-extraction.md)
- [Glossary: D](../../glossary/d.md)
- [Glossary: P](../../glossary/p.md)
- [Glossary: S](../../glossary/s.md)
- [National practice for model-based definition](national-mbd-practice.md)
- [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md)
- [STEP application protocols](step-application-protocols.md)
- [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md)
- [Validating translations and archiving CAD](cad-translation-validation-and-archiving.md)
<!-- referenced-by:end -->

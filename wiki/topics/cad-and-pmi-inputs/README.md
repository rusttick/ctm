[Home](../../README.md) › [Topics](../README.md) › CAD and PMI inputs

# CAD and PMI inputs

The nominal part and its requirements reach an inspection as a [CAD model](../../glossary/c.md#cad-model) with product and manufacturing information (PMI), as a 2D drawing, as a mesh, or as a list of characteristics.
These pages describe the formats and practices that carry that definition, and what the research record says each can and cannot carry into an automated inspection.

## In brief

- In [model-based definition](../../glossary/m.md#model-based-definition) the annotated 3D model, not a drawing, defines the part; studies report shorter cycle times, but drawings often remain the contractual reference.
- [PMI](../../glossary/p.md#pmi) is either presentation for people or semantic data for machines; only the semantic form can be read without a person.
- [STEP](../../glossary/s.md#step) AP242 is the only STEP protocol with semantic PMI, and only on exact B-rep geometry; [QIF](../../glossary/q.md#qif) carries the definition, the characteristics and the measurement plan in one XML structure.
- JT and [3D PDF](../../glossary/0-9.md#3d-pdf) are viewing formats that can carry PMI; IGES and DXF carry annotations only as graphics.
- Tests from 2012 to 2015 found PMI lost in CAD systems and translators; a later small test found 47 % of PMI usable after import into one inspection program.
- Mesh formats (STL, 3MF) carry no tolerances; how tolerances reach a mesh-only nominal is an open question.
- Drawings arrive as vector files or scans; research extracts dimensions from them with stated success rates, but does not link them to model features.
- Identifiers that survive from CAD through QIF to results are proposed in a 2026 practice; an earlier experiment found none persisting.

## Pages

- [Model-based definition: concept and evidence](mbd-concept-and-adoption.md) — what a model-based definition holds, its scenarios, why drawings persist, and reported effects.
- [Semantic and presentation PMI](semantic-and-presentation-pmi.md) — the two forms of PMI, the parts of an annotated model, the standards chain, structured strings.
- [Testing PMI in CAD software and exchange files](pmi-conformance-testing.md) — the NIST test system, what CAD and translation tests found, and checking tools.
- [STEP application protocols](step-application-protocols.md) — AP203, AP214 and AP242, the Part 21 file, and how implementers write PMI and related data.
- [QIF on the input side](qif-product-definition-and-plans.md) — QIF's product definition, characteristics, plans, rules and resources, and the QIF 4.0 draft.
- [JT, IGES and 3D PDF](lightweight-and-legacy-cad-formats.md) — JT, IGES, PRC, U3D, PDF 2.0, PDF/E and the native, neutral and viewable taxonomy.
- [Standards for authoring and delivering model-based definitions](mbd-practice-standards.md) — ISO 16792, ASME Y14.41 and Y14.47, the US defence [technical data package](../../glossary/t.md#technical-data-package), German VDA 4953.
- [National practice for model-based definition](national-mbd-practice.md) — Japan, China, Russia and the CIS, Germany, France and Québec, and others.
- [Engineering drawings as an input](engineering-drawings-as-input.md) — drawing practice standards, vector and [raster drawings](../../glossary/r.md#raster-drawing), DXF, and what a drawing carries.
- [Extracting requirements from drawings](drawing-requirement-extraction.md) — reading dimensions, tolerances and frames from drawings, with stated results.
- [Tessellated nominals and tolerances on meshes](tessellated-nominals.md) — STL, 3MF, AMF and AP242 tessellation, and tolerances when only a mesh exists.
- [Product definition for additive manufacturing](additive-manufacturing-product-definition.md) — ASME Y14.46, the two geometries of an AM part, voxel-based nominals.
- [Characteristic lists and DMIS](characteristic-lists-and-dmis.md) — where characteristic lists come from, QIF designators and criticality, key characteristics, DMIS.
- [Linking the definition to inspection data](definition-to-inspection-links.md) — [persistent identifiers](../../glossary/p.md#persistent-identifier) from design to results, QIF and DMIS [traceability](../../glossary/t.md#traceability), query-based interoperability.
- [Checking the quality of a supplied definition](definition-quality-checking.md) — [product data quality](../../glossary/p.md#product-data-quality), semantic PMI errors, completeness of dimensioning.
- [Validating translations and archiving CAD](cad-translation-validation-and-archiving.md) — [validation](../../glossary/v.md#validation) properties, model deformation, LOTAR and archiving annotated models.

## How this bears on the pipeline

- [stage L (registration)](../../stages/L-registration.md) — the nominal model is the target of registration; a tessellated nominal can keep links to its exact faces.
- [stage N (dimensional evaluation)](../../stages/N-dimensional-evaluation.md) — dimensional evaluation needs the characteristics, datums and tolerances the input carries, and the governing standard behind them.
- [Deviation to CAD and tolerance assessment](../../stages/deviation-to-cad-and-tolerance-assessment.md) — [nominal–actual comparison](../../glossary/n.md#nominalactual-comparison) works on the exact or tessellated nominal; semantic PMI is defined only on exact geometry.
- [stage K (surface representation)](../../stages/K-surface-representation.md) — STL, 3MF and AP242 tessellation are both nominal inputs and mesh outputs of the pipeline.
- [stage S (results data model)](../../stages/S-results-data-model.md) — identifiers from the model, through QIF, tie each result to its characteristic.
- [D4 (surface mesh or point cloud)](../../data-levels/D4-surface-mesh.md) — when only a surface mesh exists, the mesh nominals and their limits described here apply.

## Open questions across the subject

- What minimum information a model must carry to replace a drawing for inspection.
- How "authoritative" and "reference" data are marked in a delivered data set, and which may be inspected to.
- How identifiers are kept stable from CAD through AP242 and QIF to results.
- How default and [general tolerances](../../glossary/g.md#general-tolerance), all-over profile notes and "unless otherwise specified" notes are represented semantically.
- How the ASME (round-half-even) and ISO (round-half-up) rounding rules are handled between systems.
- How tolerances are attached when only tessellated nominal geometry exists; the two dedicated papers are blocked.
- How the governing tolerancing standard and its edition are declared in the input.
- Which semantic errors in a supplied definition must be detected before inspection planning.
- How reliable extraction from raster drawings is, and how extracted dimensions are tied to model features.
- Not covered by the record: AP203 and AP214 entries, the STEP XML encodings, DIN SPEC 91383, ASME Y14.41.1, point-cloud or reverse-engineered nominals, and public data sets of scanned drawings.

<details>
<summary>Terms in other languages</summary>

- Japanese:
  - 3DAモデル / 三次元製品情報付加モデル — 3D annotated model; DTPD デジタル製品技術文書情報 — digital technical product documentation; 三次元図面 — 3D drawing
  - 表示要求事項 / 非表示要求事項 — annotation / attribute; 要求事項配置面 — annotation plane; 補足幾何形状 — supplementary geometry
  - モデル管理情報 — model management information; 製品特性 — product characteristics; 要素間連携 — associativity, cross-highlighting; 仮想要素 — virtual element
  - 普通寸法公差 — general dimensional tolerance; お手本データ — exemplar data; ハリネズミ問題 — annotation clutter
  - 製品データ品質 PDQ — product data quality; 形状データ品質 — shape data quality; 検図 — drawing check
  - 機械図面自動認識 — automatic recognition of mechanical drawings; スキャン図面 — scanned drawing; グラフィックPMI / セマンティックPMI — graphic / semantic PMI
- Chinese:
  - 基于模型的定义 — MBD; 技术产品文件 基于模型的定义要求 — requirements for model based definition (GB/T 46849); 技术产品文件 数字化产品定义数据通则 — digital product definition data practices (GB/T 24734)
  - 检测数据 — inspection data; 数据检查 — data check; 三维标注 — 3D annotation
  - 完备性检查 — completeness check; 尺寸冗余/缺失 — redundant / missing dimension; 映射矩阵 — mapping matrix
  - 刚性体识别 — rigid solid recognition; 虚尺寸 — virtual dimension; 定位元 — located primitive
- Russian:
  - электронная (геометрическая) модель изделия — electronic (geometric) model of a product; ЭМД — electronic model document; ЕСКД — unified system for design documentation
  - безчертежная технология — drawingless technology; 3D-аннотации — 3D annotations; атрибуты модели — model attributes; ассоциативность — associativity
  - нормоконтроль — standards compliance check; бинаризация технических чертежей — binarisation of technical drawings; синька — blueprint
- German:
  - zeichnungslose Produktdokumentation (ZPD) — drawing-free product documentation; vereinfachte Zeichnung — simplified drawing; 3D-Master; Stammdatenblatt — master data sheet
  - Umfang und Qualität von CAD/CAM-Daten — scope and quality of CAD/CAM data (VDA 4955); Geometriechecker — geometry checker; Zeichnungserkennung
- French:
  - définition du produit (DP) — product definition; dessin d'ingénierie (DI) — engineering drawing; modèle 3D enrichi / annoté — enriched / annotated 3D model
  - maquette numérique 3D annotée — annotated 3D digital mock-up; capture des annotations — capturing annotations
  - processus de gestion des modifications (PGM) — engineering change management; archivage à long terme — long-term archiving; PDF 3D PRC
- Czech:
  - bezvýkresová dokumentace — drawingless documentation; přenositelnost PMI — PMI portability; posunuté toleranční pole — offset tolerance zone
- Finnish:
  - mallipohjainen tuotemäärittely — model-based definition
- Slovak:
  - indikátor vlastnosti — property indicator; textová inštrukcia — textual instruction

</details>

## See also

- [Tolerancing: GD&T and GPS](../tolerancing-gdt-gps/README.md) — what the tolerances carried by these inputs mean.
- [First article inspection](../first-article-inspection/README.md) — the inspection these definitions feed, including [Digital and model-based first article inspection](../first-article-inspection/model-based-fai.md).
- [Report and output formats](../report-formats/README.md) — QIF and other formats on the results side.
- [CT data formats and metadata](../ct-data-formats/README.md) — the CT data that is compared with the nominal.
- [Digital quality infrastructure](../digital-quality-infrastructure/README.md) — identifiers and machine-readable certificates.
- [Reproducibility and archival](../reproducibility-and-archival/README.md) — archiving and reproducibility of records.

## Sources

## Built from

- [areas/P0-03/digest.md](../../../areas/P0-03/digest.md) — L3 overview (scope, coverage, open questions, terminology including the language-sweep terms); all L2 topic digests; leads (blocked items)
- [overviews/P0.md](../../../overviews/P0.md) — § 2 block P0-03; § 3.4, 3.7, 3.8, 3.10; § 4 blocks T05, T07, T09, T11 and the stage table; § 5.1 items for P0-03; § 5.2; § 6.2
- [AREAS.md](../../../AREAS.md) — scope notes and scope additions for P0-03
- [PROJECT.md](../../../PROJECT.md) — "Inputs" (CAD STEP file; GD&T input to be specified)

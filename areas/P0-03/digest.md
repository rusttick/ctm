pass-state: language-sweep complete 2026-11-10
progress: language sweep finished: 26 new entries (ja 12, zh 5, ru 3, fr 2, de 1, cs 1, es-group 1, ISO 10303-59 1), 4 exclusions, 0 supplanted; area total 99 entries. Next: gap fill (see leads).
previous: snowball complete 2026-11-09 — 36 new entries (23 read, 13 blocked records), 6 exclusions; seed complete 2026-11-08 — 37 entries (22 read, 15 blocked records).

# P0-03 digest — Input representations: CAD, PMI, characteristic definition

## L3 overview

Scope: every way the nominal product definition and its characteristics reach an inspection process —
STEP AP203/AP214/AP242 (semantic and presentation PMI), QIF MBD and Plans (ISO 23952), JT, IGES, 3D PDF/PRC,
2D drawings (vector and raster/scanned), DMIS input programs, plain characteristic lists, and the practice standards for authoring them.

Topics covered in the seed pass (details in L2 below):
- MBD concept, adoption and evidence: reviews and studies on replacing drawings with annotated models.
- Semantic vs presentation PMI: definitions, test models, and conformance and validation testing of CAD and derivative files.
- STEP: AP242 (only AP with semantic PMI), Part 21 encoding, CAx-IF implementer practices, persistent IDs.
- QIF: input-side schema (MBD, Features, Characteristics, Plans, Rules, Resources) and the ISO edition.
- Lightweight and legacy formats: JT, 3D PDF/PRC, IGES.
- MBD authoring and delivery practice standards: ISO 16792, ASME Y14.41, MIL-STD-31000B, VDA 4953, GB/T 24734.
- 2D drawings: digitisation of raster drawings and OCR of dimensions, tolerances and feature control frames.
- Linking design definition to inspection data: traceability, persistent identifiers, query-based interoperability.

Topics added in the snowball pass:
- Tessellated-only nominals: STL (no units, no metadata, no tolerances), 3MF (units, triangle sets, no PMI), AMF (single whole-part tolerance value),
  AP242 tessellated and "structured tessellated" geometry linked to exact surfaces; semantic PMI in AP242 restricted to exact geometry.
- Translation validation: NIST CTC/FTC results per format (STEP/JT/3D PDF), geometric and tessellated validation properties, COPS, LOTAR (EN 9300).
- Supporting STEP practices: supplemental geometry, alternative shapes (B-rep plus tessellated levels of detail), PMI Unicode strings.
- 3D PDF stack: PDF 2.0 (ISO 32000-2), PDF/E-1 (ISO 24517-1), U3D (ECMA-363), with PRC from the seed pass.
- Drawing practice and vector formats: ISO 128 series, ISO 129-1, ASME Y14.100, DXF; drawing extraction from vector PDF and raster images.
- AM product definition: ASME Y14.46 (AM characteristics, regions, lattices, transitions), ASME Y14.47 (model organisation).
- Characteristic lists and quality of the definition: QIF Bill of Characteristics, semantic representation errors in MBD, GD&T conformance-test strategy.
- Public MBD test data: NIST three-part assembly TDP with QIF FAI results.

### Language sweep (2026-11-10): what was added (26 entries; 99 in total)

- National MBD practice standards and guidelines, by country:
  - Japan: JIS B 0060-1…-10 DTPD series (jis-b0060-dtpd-series_jsa_2015; PW) and its history and part list (jis-b0060-dtpd-development_jama_2020);
    JAMA/JAPIA CAD function requirements for 3DA models V4.0 (cad-requirements-guideline-v4_jama_2026) and public exemplar 3DA data with authoring policy "CAD geometry is the TED; untoleranced dimensions not annotated" (reference-data-manual-instrument-panel_jama_2026).
  - China: GB/T 46849.1~.9-2025 MBD requirements, with parts on inspection (检测) data associated with the model and on data checking (gbt-46849-mbd-requirements_sac_2025; PW); GB/T 24734-2009 stays referenced.
  - Russia/CIS: ГОСТ 2.052 edition chain 2006 → 2015 → 2021 → ГОСТ Р 2.052-2024 "electronic geometric model" in force 2026-01-01 (gost-2-052-electronic-product-model_rst_2021; PW); Belarus practice list of annotation/attribute content (3d-model-primary-source-quality_koltsova_2023).
  - Germany: VDA 4955 CAD data quality criteria (vda-4955-cad-data-quality_vda_2002; PW). No German-language research on PMI semantics found (DNB SRU).
  - France/Québec: CRIAQ 4.7 master's theses on transposing drawing annotations to 3D (venne_2009: 97 % of ASME unit cases, 99.7 % of industrial sample content as stated) and archiving annotated models in 3D PDF/PRC (kheddouci_2010). No BNAE/AFNOR MBD guide found.
  - Korea: no Korean-language MBD/PMI literature or KS adoption record found (KoreaScience search, Crossref CDE prefix, WebSearch).
- Quality checks on a supplied definition (B3), now with a non-English strand:
  - STEP PDQ: ISO 10303-59 (iso-10303-59_iso_2021; PW) and its Japanese development (hiraoka_2006); STEP-based PDQ criteria series (tanaka_2004); PMI-semantic PDQ verification of 3DA STEP files (kono_2025 series); recovering semantic PMI from graphic PMI (murakami_2026); model deformation through translation/archive/upgrade (fujitani_2010).
  - Dimension completeness of 3D models (Chinese): mapping-matrix method (luo_2018), rigid-body recognition with cyclic constraints (cheng_2015), SSIM structural-difference + DFS dimension checks (liu_2025); STEP PMI parsing for cross-system exchange (qiao_2023).
  - Taxonomy of CAD model quality (morphologic / syntactic / semantic × explicit / procedural; gonzalezlluch_2017).
  - Measured PMI loss into a receiving inspection program via AP242 (rondos_2023: 47 % transferred and evaluable; tolerance classes, offset zones and notes lost).
- 2D drawings: dimension checking of CAD drawings (li_1991), blackboard recognition of scanned drawings (ota_1994), binarisation of scanned drawings and blueprints (molchanova_2015), numeral reading from scanned drawings with text detection + LMM (fukui_2025).

Saturation after the language sweep: per language, last queries mostly no-new — de (8 DNB queries, 1 entry), ko (5 query routes, 0), pl (2, 0), it (1 + 3 record checks, 0 kept), pt (5 BDTD queries, 1 blocked lead), es (2, 1). ja and zh still yield (J-STAGE API: 6 queries, ~12 entries; Chinese journal sites: 4 entries).
Overall estimate: not saturated; non-English material about 60 % covered (Japanese JSPE/JSME proceedings and Chinese journals behind walls are the main remainder). Last ten steps: 4 with a new entry (ISO 10303-59, J-STAGE PDQ/drawing queries, VUT thesis, UJI survey), 6 no-new → about 40 % new.

Access notes from this pass (for the orchestrator):
- J-STAGE robots.txt disallows /*_pdf for generic agents → only abstract pages used; many Japanese items have no abstract (JAMA 2010/2017, JEITA 2017, Tanaka 2019, Yano 2006) → PDFs are manual-read candidates.
- HAL API robots.txt disallows /search/ (one call made before reading it; logged); NUSL robots disallows /*export*; sciengine.com robots disallows AI agents by name; cims-journal.cn and txxb.com.cn 403; UTFPR repository and theses.fr no connection; JSA webdesk still in maintenance; OpenAlex 429.

Terminology added (original-language terms):
- Japanese: 3DAモデル (3D annotated model), DTPD デジタル製品技術文書情報, 表示要求事項 / 非表示要求事項 (annotation / attribute), 要求事項配置面 (annotation plane), 補足幾何形状 (supplementary geometry), モデル管理情報 (model management information), 製品特性 (product characteristics), 要素間連携 (associativity/cross-highlighting), 仮想要素 (virtual element), お手本データ (exemplar data), ハリネズミ問題 (annotation clutter), 製品データ品質 PDQ, 形状データ品質 (shape data quality), 検図 (drawing check), 機械図面自動認識, スキャン図面, グラフィックPMI / セマンティックPMI.
- Chinese: 基于模型的定义 (MBD), 技术产品文件 基于模型的定义要求 (GB/T 46849), 检测数据 (inspection data), 数据检查 (data check), 三维标注, 完备性检查 (completeness check), 尺寸冗余/缺失, 映射矩阵, 刚性体识别, 虚尺寸, 定位元.
- Russian: электронная (геометрическая) модель изделия, ЭМД, ЕСКД, безчертежная технология, 3D-аннотации, атрибуты модели, ассоциативность, нормоконтроль, бинаризация технических чертежей, синька (blueprint).
- German: Umfang und Qualität von CAD/CAM-Daten (VDA 4955), Geometriechecker, Zeichnungserkennung.
- French: maquette numérique 3D annotée, capture des annotations, archivage à long terme, PDF 3D PRC.
- Czech: bezvýkresová dokumentace, přenositelnost PMI, posunuté toleranční pole.

Coverage (after seed and snowball):
- Good: the NIST MBE/PMI line of work (test cases, CAD testing, digital-thread experiments), CAx-IF PMI practice, QIF schema structure.
- Good (after snowball): CAx-IF practices (PMI, tessellation, validation properties, supplemental geometry, alternative shapes, Unicode strings),
  tessellated-format specifications (3MF free text; STL and DXF via LoC), 3D PDF component specs (U3D free; PDF 2.0 and PDF/E by catalogue).
- Partial: formal standards (paywalled; ISO 128, ISO 129-1, ASME Y14.46/47/100, EN 9300, ISO/IEC 25422 from catalogue pages);
  tolerances on tessellated nominals (one read source, lipman_2015; the two dedicated papers, hallmann_2019 and leirmo_2020, are blocked);
  drawing extraction (four method papers now; algorithms belong to P1-20); non-English practice unchanged since seed.
- Not yet covered: AP203 and AP214 entries of their own (not in the Slovak catalogue); ISO 10303-28 / -3001 (AP242 XML); ASME Y14.41.1 (status not found);
  DIN SPEC 91383 (JT IAP); ASME Y14.36 / ISO 21920 surface-texture indications as input (P0-02 may hold); ballooned drawings as input (AS9102 forms held by P0-01/P0-05);
  scanned-drawing public datasets; Japanese and Korean MBD practice (JAMA PDQ; JIS/KS counterparts), Russian ESKD (GOST 2.052), Chinese GB/T 46849-2025;
  SVG and other vector drawing formats; point-cloud or scan-derived nominals (reverse-engineered CAD) as input.

Cross-area holdings (not duplicated here):
- P0-05: qif3-results-statistics-schema_dmsc_2018 (QIF Results/Statistics), dmis-5-3_dmsc_2016 (DMIS 5.3 / ISO 22093, input and output language),
  qif-integrating-metrology_zhao_2012, iso-10303-219_iso_2007.
- P0-02: ISO GPS and ASME Y14.5 semantics; GB/T and GOST tolerancing standards.
- P0-01: AS9102 and related FAI forms (characteristic accountability, ballooning).

Open questions raised by the sources (recorded, not answered):
- Which minimum information set must a model carry to replace a drawing for inspection? (ruemler_2016 could not establish a common information model; quintana_2011 classifies drawing elements.)
- How is "authoritative" vs "reference" data marked in a delivered dataset, and which one may be inspected to? (mil-std-31000-tdps-acquisition_windham_2024)
- How are identifiers kept stable from CAD through AP242/QIF to results? (requirements-design-manufacturing-inspection_hedberg_2022 found none persisted; rp-cross-domain-exchange-downstream_caxif_2026 proposes deterministic UUIDs.)
- How are default/general tolerances, all-over profile notes and "unless otherwise specified" notes represented semantically? (CAx-IF PMI RP 6.3; testing-digital-thread_hedberg_2016 case of a default profile note covering an omitted callout.)
- How are dimension rounding rules (ASME round-half-even vs ISO round-half-up) handled between systems? (CAx-IF PMI RP 4.1.1 leaves it out of scope.)
- Semantic PMI is defined only on exact B-rep in AP242; how are tolerances attached when only tessellated nominal geometry exists?
  (Partly answered by the sources: the CAx-IF PMI RP excludes semantic PMI on tessellated geometry; structured tessellation keeps links to exact faces
  (rp-tessellated-3d-geometry_caxif_2024, lipman_2015); STL and 3MF carry no tolerances, AMF one whole-part value; ASME Y14.46 adds region indicators;
  hallmann_2019 maps STEP PMI onto STL but is blocked.)
- How is the governing tolerancing standard (ASME Y14.5 vs ISO GPS, and edition) declared in the input? (QIF traceability has an "adopted standard" field;
  JT signalled it only through notes until edition 3 per white_2020.)
- Which semantic errors in a supplied definition must be detected before inspection planning? (chen_2024 classes; frechette_2013 conformance testing.)
- How reliable is characteristic extraction from raster drawings, and how are extracted dimensions associated with model features?

Saturation: not saturated (estimate after snowball: about 60–70 % of reachable English-language material).
Evidence: snowball pass ran about 34 distinct queries/steps (log 2026-11-09). Of the last ten steps, six still yielded a new relevant item
(Hedberg 2019 dataset, Mohammed 2023, Chen 2024, Unicode RP, Maupou 2024, Hallmann 2019 blocked) and four returned nothing new
(Quintana 2012 copies, JAMDSM 2025, general-tolerance query, bill-of-characteristics query) — about 60 % new, well above the 10 % threshold.
Forward citations of the core NIST papers are dominated by digital-twin/digital-thread work outside this area, so citation snowballing is thinning,
but keyword queries on tessellated nominals and drawing inputs still surface new primary items.

Terminology (with original-language terms):
- MBD (model-based definition), MBE (model-based enterprise), digital thread, TDP (technical data package), 3D master, 3Di PDF.
- PMI (product and manufacturing information; also "product manufacturing information"); FT&A (functional tolerancing and annotation).
- Semantic representation (representation PMI, machine-readable) vs presentation (graphic PMI: polyline or tessellated; character-based).
- Saved view, annotation plane, cross-highlighting, supplemental geometry, validation properties, PDQ (product data quality).
- CTC / FTC / STC (NIST combined, fully-toleranced, simplified test cases).
- Native / neutral / viewable; master / derivative; authoritative / reference (MIL-STD-31000B).
- QIF: MBD, Plans, Rules, Resources, Results, Statistics; four aspects definition / nominal / item / actual; QPId → UUID; CharacteristicDesignator; criticality MINOR/MAJOR/CRITICAL/KEY.
- STEP: AP203, AP214, AP242, Part 21, AIC 519, shape_aspect, geometric_item_specific_usage, dimensional_location, dimensional_size, datum_system.
- French: définition du produit (DP), dessin d'ingénierie (DI), modèle 3D enrichi / annoté, processus de gestion des modifications (PGM).
- German: zeichnungslose Produktdokumentation (ZPD), vereinfachte Zeichnung, 3D-Master, Stammdatenblatt.
- Finnish: mallipohjainen tuotemäärittely (MBD).
- Chinese: 技术产品文件 数字化产品定义数据通则 (TPD — digital product definition data practices).
- Tessellation: STL (ASCII/binary), 3MF (OPC package, triangle sets, positive fill rule), AMF (curved triangles, recursive subdivision),
  tessellated_shape_representation, structured tessellated geometry, geometric_link, chordal / angular deviation, levels of detail, watertight.
- Validation: geometric validation properties, COPS (cloud of points), tessellated validation properties, derivative-model equivalence, LOTAR.
- PDF: PDF 2.0, PDF/E-1, PDF/A-4e, U3D (CLOD mesh), PRC, 3D annotation, 3Di PDF.
- Drawings: ISO 128 (lines, views, sections), ISO 129-1 (presentation of dimensions; property indicator, textual instruction), ASME Y14.100, DXF group codes.
- AM definition (ASME Y14.46): bounded surface / volume region indicator, build direction, free zone, track path, support exclusion area, material transition.
- Quality of definition: semantic representation error (SRE), Bill of Characteristics (BoC), atomic test case, PMI Unicode string.
- Slovak (catalogue abstracts): indikátor vlastnosti (property indicator), textová inštrukcia (textual instruction).

## L2 topic digests

### MBD concept, adoption and evidence
- Reviews and conceptual papers: mbd-design-plm_alemanni_2011 (three MBD scenarios), mbd-replace-drawings_quintana_2010 (PW; content via thesis),
  mbd-enterprise-state-of-art_goher_2021 (BW, not read).
- Industry studies: testing-digital-thread_hedberg_2016 (model- vs drawing-based cycle time on three parts),
  promoting-mbd-complete-definition_ruemler_2016 (survey; received formats), drawingless-manufacturing-implementation_agovic_2022 (case study, ~50 3D masters).
- Doctoral theses: elimination-dessins-modification-ingenierie_quintana_2011 (fr; drawing functions, element classification, ECM),
  mbd-manufacturing-ecosystems_uski_2024 (SME network; PMI-driven CMM programming vs manual).
- Numbers as stated: 74.8 % cycle-time reduction (hedberg_2016, three parts); ~30 % less authoring time for PMI vs drawings (agovic_2022);
  96 % of drawing annotations transposable to models over eleven drawings and ~11 % ECM time/cost reduction in simulation (quintana_2011).

### Semantic vs presentation PMI; conformance and validation testing
- Definitions: pmi-modeling-capability-ctc-verification_cheney_2015 (per MBD component: geometry, annotations, coordinate systems, supplemental geometry, saved views),
  rp-pmi-representation-presentation-ap242_caxif_2024 (STEP-level definitions, Annex B terms), step-tolerancing-portrait_feeney_2015.
- Test models and results: pmi-cad-models-verification-guide_lipman_2017, testing-gdt-implementations-cad_lipman_2020, cheney_2015; GCR 15-998/999 not yet read.
- Conformance checking tools: step-file-analyzer_lipman_2017, pmi-step-conformance-checking_lipman_2015 (PW), qif-pmi-report-software_lipman_2019.
- Quality criteria for models: MIL-STD-31000A Appendix C geometry (66) and annotation (10 categories) criteria, as cited by lipman_2020 and hedberg_2016.

### STEP family
- Standards (PW, catalogue info only): iso-10303-242_iso_2025, iso-10303-21_iso_2016; AP203/AP214 still to record.
- Implementer practice (FR): rp-pmi-representation-presentation-ap242_caxif_2024, rp-cross-domain-exchange-downstream_caxif_2026; other CAx-IF RPs listed in the PMI RP entry.
- Excluded: ISO electronic-inserts portal for EXPRESS schemas (licence restriction; see excluded.md).

### QIF (input side)
- Schema: qif3-mbd-plan-schema_dmsc_2018 (OL:BSL-1.0; read from the qif-community repository); standard iso-23952_iso_2020 (PW); QIF 3.0 PDF behind a registration form (RW).
- Overviews: linking-design-tolerancing-metrology_morse_2016 (QIF chain, Resources, signatures, design-for-inspection); P0-05 holds zhao_2012 and the Results/Statistics schema.
- Bridges to STEP: rp-cross-domain-exchange-downstream_caxif_2026; experiment in requirements-design-manufacturing-inspection_hedberg_2022.

### Lightweight and legacy formats
- JT: iso-14306-1_iso_2024 (PW). 3D PDF/PRC: iso-14739-1_iso_2014 (PW). Both used as derivative PMI carriers in the NIST tests (lipman_2020).
- IGES: iges-v1_nagel_1980 (PD, drafting entities as graphics), iges-5-3_uspro_1996 (PW, last version); FIPS PUB 177-1 noted in the IGES 1.0 entry.

### MBD authoring and delivery practice standards
- International/US: iso-16792_iso_2021, asme-y14-41_asme_2019 (both PW); MIL-STD-31000B (BW, PD content) summarised via mil-std-31000-tdps-acquisition_windham_2024.
- National/industry: vda-4953_vda_2014 (de, PW), gbt-24734_sac_2009 (zh, PW).

### 2D drawings (vector and raster)
- Review: digitisation-complex-engineering-drawings_morenogarcia_2019 (raster digitisation framework; P&ID-focused).
- Method with stated accuracy: ocr-engineering-drawings-quality-control_villenatoro_2023 (title block, FCF and dimension pipelines; vector vs raster input classes).
- Blocked lead: MDPI Machines 2023 review of deep learning for 2D drawings (BW). Algorithm papers belong to P1-20.

### Linking definition to inspection data; interoperability concepts
- Persistent identifiers and traceability: rp-cross-domain-exchange-downstream_caxif_2026, requirements-design-manufacturing-inspection_hedberg_2022, morse_2016.
- Query-based interoperability: geometric-interoperability-queries_hoffmann_2014; related review standardizing-specification-verification-exchange_srinivasan_2008 (PW).

### Tessellated-only nominals and tolerances on meshes (snowball)
- Format specifications: 3mf-core-specification_3mfc_2025 (free, BSD-2-Clause; ISO edition iso-iec-25422_iso_2025, PW), stl-format-description_loc_2025,
  iso-astm-52915_iso_2020 (AMF; designation only per § 4.4), AP242 tessellation in rp-tessellated-3d-geometry_caxif_2024.
- What each carries, as stated: STL — facets and normals only, no units or metadata; 3MF — explicit unit, manifold meshes, triangle sets, no PMI;
  AMF — curved triangles and a single whole-part tolerance value, GD&T listed as possible future content (lipman_2015);
  AP242 — tessellated faces may keep a geometric_link to exact surfaces, but semantic PMI "shall only be used when exchanging exact geometry" (CAx-IF PMI RP § 3.4).
- Comparisons: mbe-concepts-additive-manufacturing_lipman_2015, geometric-models-standards-am-survey_xiao_2016; blocked: gdt-pmi-mapping-step-stl_hallmann_2019,
  tolerancing-from-stl-data_leirmo_2020.
- AM-specific characteristics in the definition: asme-y14-46_asme_2022 (PW; public TOC).

### Translation validation and archiving (snowball)
- Measured PMI loss per derivative format: pmi-ctc-validation-report2_cheney_2015; CAD capability: pmi-ftc-verification-report3_cheney_2015;
  test strategy: gdt-conformance-testing-strategy_frechette_2013.
- In-file checks: rp-geometric-validation-properties_caxif_2024 (centroid, volume, area, COPS), tessellated validation properties (rp-tessellated-3d-geometry_caxif_2024).
- Archiving: en-9300-lotar_asd_2024 (PW; parts 110/120/121), preserving-cad_ball_2013.
- Supporting AP242 practices: rp-supplemental-geometry_caxif_2025, rp-alternative-shapes_caxif_2025, rp-pmi-unicode-strings_caxif_2023;
  semantic-gdt-step-ap242-robotic_mohammed_2023 (Unicode-string vs standard-entity routes).

### 3D PDF stack (snowball)
- iso-32000-2_iso_2020 (BW), iso-24517-1_iso_2008 (PW; LoC reports little use, PDF/A-4e successor held by P0-11), u3d-universal-3d-file-format_ecma_2007 (free), iso-14739-1_iso_2014 (PRC, seed).

### Drawing practice, vector drawings and extraction (snowball)
- Practice standards (PW): iso-128-series_iso_2022, iso-129-1_iso_2018, asme-y14-100_asme_2017; model organisation asme-y14-47_asme_2023.
- Vector formats: dxf-format-description_loc_2024 (vendor-maintained spec excluded as commercial documentation).
- Extraction: dimension-requirements-drawings-qc_scheibel_2021 (vector PDF, clustering), parsing-engineering-drawings-donut_khan_2025 (nine annotation classes),
  raster-drawing-digitisation-legacy-parts_maupou_2024 (raster legacy drawings); blocked: drawing-ambiguities-reverse-engineering_company_2024.
- Numbers as stated: recall 0.82–0.93 per drawing (scheibel_2021); F1 97.3 % on crops (khan_2025); 67 % complete dimension sets (maupou_2024).

### Characteristic lists and definition quality (snowball)
- QIF Bill of Characteristics, inspection scope/mode and adopted-standard traceability: qif-end-to-end-demo-imts_huang_2016.
- Semantic error classes in MBD PMI: pmi-semantic-representation-errors-ontology_chen_2024.
- Standards mix for an automated machine–inspect cell: open-standards-flexible-manufacturing-mbe_white_2020.
- Public test data: design-manufacturing-inspection-data-assembly_hedberg_2019 (MBD + QIF FAI results).

## Leads for the next passes
- From the language sweep: ISO/DIS 16792 revision status; ISO/TS 10303-442 (AP242 modules incl. quality criteria/inspection results); JAMA/JAPIA 3DA model guideline (2021/22) and assembly CAD/PDM guideline (JAMA site, check terms); JAMA exemplar dataset (anonymous questionnaire gate → user decision);
  J-STAGE PDFs without abstracts (sosei.51.83, jjspe.83.727, jjspe.83.722, isciesci.63.5_182, jjspe72.1217) → manual reading; Zhang et al. 2020 图学学报 41(4) and CIMS abstract4484 (MBD → CMM measurement information) → blocked;
  Bijnens, Kellens, Cheshire 2018 doi:10.1016/j.procir.2018.09.048 (Procedia CIRP OA; UHasselt copy down); UTFPR Sato 2018 (PMI quality guidelines, pt); FKM 'Automatische Zeichnungserkennung' 1994/96; GOST 2.056-2021 and ГОСТ Р 2.057; GB/T 46848-2025 (design data management).
- Manual downloads (free to read, bot-walled): tolerancing-from-stl-data_leirmo_2020 (NTNU/NVA), drawing-ambiguities-reverse-engineering_company_2024 (T&F, RiuNet),
  doi:10.1016/j.measen.2024.101495 (GD&T transfer CAD to metrology software, OA), goher_2021 (seed).
- Gap fill: ISO 10303-28 / -3001 (AP242 XML), AP203/AP214 status, DIN SPEC 91383 (JT IAP), ASME Y14.41.1, ISO 16792 revision, Y14.36 / ISO 21920 indications;
  NIST SMS Test Bed TDP repository (other public MBD parts); CAx-IF PMI Unicode RP Revision J examples; EPDE 2019 MBD paper (Bournemouth eprints, check terms).
- Language sweep: JAMA/JSME MBD practice (J-STAGE works without walls; Chen et al. JAMDSM papers are Chinese-authored), GB/T 46849-2025 and GB/T 24734 revision,
  GOST 2.052, VDA 4953 public summaries, French AFNOR/BNAE MBD guides, Korean KS B ISO 16792.
- Not pursued (excluded): CAx-IF Persistent IDs RP (ip-restricted), NIST GCR 16-003 and 15-1009 (commercial kernel internals), NIST TN 1820 and MBE Summit 2024 slides (notices).

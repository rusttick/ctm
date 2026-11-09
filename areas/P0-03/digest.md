pass-state: snowball in-progress since 2026-11-09 (P0-03-snowball)
progress: 25 new entries so far (NIST GCRs, 3MF/AMF/STL/U3D/DXF, CAx-IF tessellated/GVP/suppl./alt-shape RPs, PDF 2.0, PDF/E, ISO 128, 129-1, ASME Y14.100/.46/.47, EN 9300 LOTAR, Ball 2013, White 2020, Xiao 2016, Lipman 2015, Leirmo 2020 blocked); 6 exclusions. Remaining: arXiv 2505.01530, Scheibel 2021, Quintana 2012, Frechette 2013, NISTIR 8102, TN 1820, Minho QIF thesis, forward citations of lipman_2020 / villenatoro_2023.
previous: seed complete 2026-11-08 with 37 entries (22 read, 15 blocked records).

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

Coverage:
- Good: the NIST MBE/PMI line of work (test cases, CAD testing, digital-thread experiments), CAx-IF PMI practice, QIF schema structure.
- Partial: formal standards (all paywalled; recorded from catalogue pages only), drawing digitisation (one review plus one method paper),
  non-English practice (one French thesis, one Finnish/English thesis, German and Chinese standards by title only).
- Not yet covered: AP203 and AP214 entries of their own (status unchecked); ISO 32000-2 and PDF/E (ISO 24517) for 3D PDF;
  ECMA-363 (U3D); ISO 10303-28 (STEP XML); ASME Y14.41.1 and Y14.47 (model organisation); ASME Y14.100, ISO 128 and ISO 129-1 (drawing practice);
  DXF and other vector drawing formats; ballooned drawings and plain characteristic lists as input (AS9102 forms are held by P0-01/P0-05);
  tessellated-only inputs (STL, 3MF, AMF) as nominal geometry, which PROJECT.md implies for some manufacturing processes;
  scanned-drawing datasets; Japanese and Korean MBD practice (JAMA PDQ guidelines are cited by hedberg_2016; JIS/KS counterparts not yet identified), Russian ESKD electronic product model standard (GOST 2.052).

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
- How reliable is characteristic extraction from raster drawings, and how are extracted dimensions associated with model features?

Saturation: not saturated.
Evidence: in the seed pass most queries still returned new relevant items (roughly 22 included reads out of about 30 distinct queries/steps;
the PMC and OpenAlex dissertation queries each yielded several new leads). Estimate: well under half of the seed-level material collected.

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

## Leads for the snowball pass
- NIST GCR 15-998 and GCR 15-999 (PMI project reports 2 and 3); NIST GCR 16-003; NIST TN 1820 (MBE Summit 2013); NISTIR 8102 (QIF end-to-end demo).
- Kwon et al. 2020 Adv. Eng. Inform. (PMC13189002; fusing as-designed and as-inspected data via knowledge graphs, QIF + AP242).
- Frechette, Jones, Fischer 2013 Procedia CIRP 10:211-215 (strategy for testing conformance to GD&T standards); Kindrick et al. (STEP conformance testing).
- Quintana et al. 2012 Computers in Industry doi:10.1016/j.compind.2011.10.003; Ramnath et al. 2020 IJCIM doi:10.1080/0951192x.2020.1718760 (CAD geometry and PMI interoperability, closed).
- Scheibel et al. 2021 (dimension extraction from drawings for QC); arXiv 2505.01530 (drawing parsing).
- Minho 2024 MSc thesis on QIF elementary geometries (pt, hdl:1822/101353); KTH/LiU/Purdue MSc theses on MBD.
- CAx-IF Persistent IDs RP v1.8; Supplemental Geometry RP; Tessellated 3D Geometry RP; Geometric Validation Properties RP.
- OpenAlex forward citations of hedberg_2016, quintana_2010 and lipman_2020.

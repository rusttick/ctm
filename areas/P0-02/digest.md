# P0-02 — GD&T / GPS dialects and semantics — digest

pass-state: snowball in-progress since 2026-11-09 (P0-02-snowball-agent)
progress: snowball started; working through seed "Open leads" and B1 scope additions (surface texture, process-specific, legacy editions).
previous: seed complete 2026-11-08 — 41 entries, 4 exclusions.

## L3 overview

### Topics and coverage after the seed pass

- ISO GPS core standards (geometrical tolerancing, datums, sizes, MMR, profile, patterns, general specs, non-rigid parts, population specs):
  well covered at catalogue/preview level (19 ISO entries); all PW, none read in full.
- ISO GPS conceptual layer (operators, skin model, features, characteristics, matrix): ISO 17450-1..4, 22432, 25378, 14638 recorded;
  free explanatory literature: formal-language-geospelling_ballu_2015, tolerancing-managing-uncertainty_morse_2018.
- ASME dialect: Y14.5-2018 and Y14.5.1-2019 recorded (PW); free history and mapping material in morse_2018, feng_1991.
- Dialect comparison ISO ↔ ASME: humienny_2021, humienny_2023 (both BW, open licence), morse_2018 tables, tornincasa_2019 excerpt, iglesias_2026 (Spanish).
- National dialects: China (GB/T 1182-2018 and the GB/T GPS set, GB/T 1958-2017 verification), Russia (GOST R 53442-2015, GOST 2.308 / GOST R 2.308-2023),
  Japan (JIS B 0021:1998, JIS B 0420-1:2016), Germany (DIN 2769 general tolerances). Thin: entries rest on catalogue data and search summaries.
- Formal / mathematical semantics: requicha_1983 (PW), feng_1991 (review), ballu_2015 (GeoSpelling syntax), mccaleb_1999 (datum data model),
  shakarji_2025 (median fits, percentile zones), wu_2016 (DRF composition), leonard_2013 (alternative model), lu_2011 (category-theory model).
- General (default) tolerances: din-2769_din_2023, steger_2025, iso-22081_iso_2021, ISO 2768 status facts.

### Gaps (not yet covered)

- Free full-text treatment of ASME Y14.5.1 math (sweeping-ball size, constrained L2 datums, zone-based profile); only catalogue summaries so far.
- Academic papers formalising ISO datum association (ISO 5459 annex A) and comparing it with ASME constrained L2; one 2026 Procedia CIRP lead (DRF computation comparison).
- Other national/regional dialects not yet searched: BS 8888 (UK), AS 1100 (Australia), CSA B78.2 (Canada), KS (Korea), ABNT (Brazil), IS (India), UNE (Spain), NF (France), UNI (Italy).
- Older dialect editions still found on legacy drawings (ANSI Y14.5M-1982, ASME Y14.5M-1994, ISO 1101:1983/2004/2012, DIN 7167 envelope rule, DIN ISO 2768); mapping tables between editions.
- Industry-specific GD&T dialects (e.g. automotive company standards, aerospace supplements, ASME Y14.8 castings/forgings, ISO 8062 moulded parts, ISO 10135 moulded parts drawing).
- Surface texture indications (ISO 21920, ISO 25178, ISO 1302 legacy) are part of GPS but were not searched; boundary with P0-02 to be settled by the orchestrator.
- Statistical tolerancing semantics (ASME ST symbol vs ISO 18391); edge indications (ISO 13715); cones (ISO 3040); filters as part of specifications (ISO 16610 series).
- Japanese sources: JISC and JSA services were down on 2026-11-08 (JSA reopening announced for 2026-11-11).

### Open questions recorded by sources (not answered here)

- ISO 1101:2017 and ISO 1660:2017 state that detailed partitioning rules and the default filter are not defined in GPS standards (iso-1101 entry).
- Whether ISO 22081 replaces ISO 2768-2 is disputed between ISO/CEN front matter and DIN (din-2769 entry).
- Which Y14.5 edition Y14.5.1-2019 formally supports: catalogue texts disagree (asme-y14-5-1 entry).
- Russia had two conflicting national rule sets for indicating geometrical tolerances until GOST R 2.308-2023 (gost-r-2-308 note).
- humienny_2021 states most ASME indications can be expressed in ISO with ISO 1101:2017 tools; the residual non-mappable cases are in the (unread) paper.

### Saturation state

Not saturated: in this seed pass almost every query or listing returned new relevant items (well above 10 % new).
Evidence: each of the ~20 distinct queries/listings produced at least one new entry; national-dialect and formal-semantics threads are only opened.

### Terminology (original-language terms collected)

- English ISO ↔ ASME pairs (morse_2018): theoretically exact dimension (TED) ↔ basic dimension; tolerance frame / tolerance indicator ↔ feature control frame;
  theoretically exact position (TEP) ↔ true position; roundness ↔ circularity; auxiliary dimension ↔ reference dimension; independency principle ↔ Rule #1 (envelope default);
  envelope requirement (E) ↔ (default) / independency symbol (I); CZ / SZ / SIM ↔ composite and simultaneous requirements; ISO UZ ↔ ASME unequally disposed profile.
- ISO size modifiers mentioned: LP, LS, GG, GX, GN, GC, CC, CA, CV, SX, SN, SA, SM, SD, SR, SQ, ACS, SCS (ISO 14405-1; only ACS, SCS, SR visible in the preview).
- ISO datum modifiers new in ISO 5459:2024: [SV], [SF], [SFxx]; datum coordinate system indicator; moveable datum target indicator.
- French: modèle de peau (skin model), opérateur de spécification / de vérification, GeoSpelling, TTRS (surfaces technologiquement et topologiquement associées).
- German: Allgemeintoleranzen, allgemeine geometrische Spezifikation, allgemeine Größenmaßspezifikation, Flächenprofiltoleranz, Größenmaßelement, Hüllbedingung (envelope), Unabhängigkeitsprinzip.
- Spanish: GPS&V (Especificación Geométrica de Producto y Verificación), dimensión teóricamente exacta, dimensión básica, indicador de plano de intersección, calibre funcional.
- Russian: допуски формы и расположения поверхностей (form and location tolerances), допуск ориентации / месторасположения / биения (orientation / location / run-out),
  база, комплект баз (datum, datum system), Основные нормы взаимозаменяемости (basic norms of interchangeability), ЕСКД (ESKD), правило Тейлора (Taylor rule).
- Chinese: 产品几何技术规范 (GPS), 几何公差 (geometrical tolerance), 形状、方向、位置和跳动 (form, orientation, location, run-out), 基准和基准体系 (datum and datum system),
  最大实体要求 / 最小实体要求 / 可逆要求 (MMR / LMR / RPR), 轮廓度 (profile), 成组（要素）与组合几何规范 (pattern and combined specification), 检测与验证 (detection and verification), 采标 (adopted standard).
- Japanese: 幾何公差 (geometrical tolerance), 形状・姿勢・位置・振れ (form, orientation, location, run-out), データム (datum), サイズ公差 (size tolerance), 製品の幾何特性仕様 (GPS).
- Slovak (catalogue language only): Geometrické špecifikácie výrobkov, geometrické tolerovanie, základne a sústavy základní.

### Access notes for later passes

- ÚNMS SR standards portal API (https://normy.normoff.gov.sk/api/standard/?name=...) needs no identity and returns scope text, edition and adoption level for EN/ISO standards;
  many records have free preview PDFs at /norma/<id>/nahlad (foreword, introduction, scope, sometimes terms).
- openstd.samr.gov.cn lists GB/T standards without identity; detail and text pages returned empty bodies to curl.
- iso.org, webstore.ansi.org, sciencedirect.com, mdpi.com and journals.pan.pl returned bot walls (403 / challenge pages) to curl.

## L2 topic digests

### Fundamental model and vocabulary of ISO GPS
- Operator model (specification vs verification operator, operations, skin model): iso-17450-1, iso-17450-2, formal-language-geospelling_ballu_2015, tolerancing-managing-uncertainty_morse_2018.
- Features and characteristics: iso-17450-3 (toleranced features), iso-17450-4 (quantifying functions), iso-22432, iso-25378; GeoSpelling characteristic families in ballu_2015.
- System structure: iso-14638 (matrix, chain links), iso-8015 (fundamental principles incl. independency, invocation, default).
- Uncertainty terms tied to specifications: iso-17450-2, morse_2018 (correlation/specification/method/implementation uncertainty) — overlaps P0-06.

### Geometrical tolerancing callouts (form, orientation, location, run-out, profile, patterns)
- ISO: iso-1101 (base grammar and per-characteristic definitions), iso-1660 (profile), iso-5458 (patterns, CZ/CZR/SIM), iso-2692 (MMR/LMR/RPR), iso-10579 (non-rigid).
- ASME: asme-y14-5 (all callouts), asme-y14-5-1 (math).
- National: gbt-1182 (China, MOD of ISO 1101), gost-r-53442 (Russia, ISO 1101:2012 based), jis-b-0021 (Japan, 1990s ISO basis).

### Datums and datum reference frames
- Standards: iso-5459 (2024 edition: all surface classes, datum coordinate system, association annex), asme-y14-5 (DRF and degrees of freedom), asme-y14-5-1 (constrained L2 default).
- Data models and construction: conceptual-data-model-datum-systems_mccaleb_1999 (EXPRESS model vs STEP Part 47), drf-composition-principle_wu_2016 (point–line–plane construction).
- Russian rule changes on datums (implicit datums dropped, common datum on shared axis dropped): gost-r-2-308-explanatory-note_tk482_2022.

### Size and dimensional tolerancing
- iso-14405-1 (2025 edition: new syntax, stacking, statistical size), iso-14405-2 (ambiguity of ± for non-size dimensions), iso-14405-3 (angular), iso-2692.
- Envelope vs independency (default size–form relation): iso-8015, tornincasa_2019, humienny_2021, humienny_2023, feng_1991.

### General (default) tolerances
- iso-22081 (concept, no values), din-2769 (German values; ISO 2768-2 status dispute), 3d-implicit-general-tolerances-din2769_steger_2025 (implicit general tolerances on 3D models), ISO 2768-1/-2 facts in din-2769 entry, GOST 30893.2 in gost note.

### Statistical and population tolerancing
- iso-18391 (population specifications), iso-14405-1 (statistical size), shakarji_2025 (median fits, quartile/percentile tolerance zones as proposed semantics).

### ISO ↔ ASME mapping and dialect differences
- Case-based mapping: humienny_2021 (12 cases), humienny_2023 (measurands, defaults).
- Tables of term and interpretation differences: morse_2018.
- Textbook-level comparison: tornincasa_2019 (excerpt), iglesias_2026 (philosophy: attribute/gauge vs variables/CMM; document-count and cost contrast).
- History of both lines: morse_2018, iglesias_2026, feng_1991.

### Mathematical / formal semantics (academic)
- Offset-zone theory: requicha_1983; early theories review: feng_1991.
- Formal languages: ballu_2015 (GeoSpelling syntax), leonard_2013 (alternative model claiming completeness and independence).
- Information models: mccaleb_1999 (EXPRESS), lu_2011 (category theory).
- New statistical semantics: shakarji_2025.

### National and regional dialects
- China: gbt-1182 (with the GB/T 17851, 16671, 17852, 13319, 45683 set), gbt-1958 (verification standard without ISO counterpart).
- Russia: gost-r-53442, gost-r-2-308-explanatory-note_tk482_2022 (two parallel series, conflicts, 2023 consolidation).
- Japan: jis-b-0021.
- Germany: din-2769, steger_2025; DIN EN ISO adoptions are identical to ISO.
- Latin America (Spanish-language teaching/comparison): iglesias_2026.

### Open leads (for snowball / gap-fill passes)
- Comparison of computational methods for establishing datum reference frames, Procedia CIRP 2026, doi:10.1016/j.procir.2026.08.002 (OA on ScienceDirect, BW for curl).
- Strategy for testing conformance to GD&T standards, Procedia CIRP 2013, doi:10.1016/j.procir.2013.08.033 (NIST authors; may sit in P0-03).
- Explicitly representing the semantics of composite positional tolerance for patterns of holes, IJAMT 2016, doi:10.1007/s00170-016-9457-8 (OA Springer).
- A review of representation models of tolerance information, IJAMT 2017, doi:10.1007/s00170-017-1352-4 (OA Springer).
- Tolerancing informatics, Appl. Sci. 2020, doi:10.3390/app11010198 (OA, MDPI bot wall).
- Current status and challenges of using geometric tolerance information, Adv. Manuf. 2014, doi:10.1007/s40436-014-0056-3 (OA).
- Representation and interpretation of geometric tolerances for polyhedral objects I, CAD 1998, doi:10.1016/s0010-4485(97)00088-2 (Elsevier open archive).
- Geometric tolerance evaluation and uncertainty analysis for coordinate metrology, Ohio State thesis 1994 (OhioLINK ETD).
- Geometrical product specifications — model for product life cycle, CAD 2008, doi:10.1016/j.cad.2008.01.004 (Huddersfield group).
- Discrete shape modeling for GPS (skin model), HAL thesis tel-00670109 (2011) — more relevant to P1-12/P1-13.
- Srinivasan's computational-metrology papers (refs 280, 281 in morse_2018); Jayaraman & Srinivasan virtual boundary requirements (1989).
- ASME Y14.5 preview pages (ASME CDN did not resolve; retry); JIS B 0021 / B 0420 previews (JSA, after 2026-11-11).
- GOST R 2.308-2023 full record; GOST R 53089-2008 (datums), GOST R 53090-2008 (MMR).
- BS 8888, AS 1100.201, CSA B78.2 records.

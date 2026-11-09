# P0-02 — GD&T / GPS dialects and semantics — digest

pass-state: snowball complete 2026-11-09
progress: snowball pass done: 35 new entries (10 read in full, 25 recorded from previews/catalogues/abstracts because PW/BW), 3 entry updates (humienny_2023 read in full; iso-1101 edition chain; asme-y14-5 R2024), 5 exclusions. Next: language sweep; gap fill on national dialects and product-standard dialects.
previous: seed complete 2026-11-08 — 41 entries, 4 exclusions.

## L3 overview

### Topics and coverage after the snowball pass (76 entries: 41 seed + 35 snowball)

- ISO GPS core standards (geometrical tolerancing, datums, sizes, MMR, profile, patterns, general specs, non-rigid parts, population specs):
  well covered at catalogue/preview level (19 seed ISO entries); all PW, none read in full. Snowball added the ISO 1101 edition chain (1983 → 2004 → 2012 → 2017) and the 2012→2017 change list (update in iso-1101 entry).
- ISO GPS conceptual layer (operators, skin model, features, characteristics, matrix): ISO 17450-1..4, 22432, 25378, 14638;
  free literature: ballu_2015, morse_2018, zupan_2024 (current-rules overview), frizza_2024 (measurand derivation from tolerance zones), maltauro_2023 (verification specifications, BW).
- ASME dialect: Y14.5-2018 (R2024, stabilized maintenance), Y14.5.1-2019; legacy Y14.5-2009 (front matter read), Y14.5M-1994, lineage back to MIL-STD-8 (gdt-standards-evolution-1946-1982_arccb_1994, BW).
- Dialect comparison ISO ↔ ASME: humienny_2023 now read in full (case-by-case defaults), humienny_2021 (BW), morse_2018, lemu_2014 (terminology/symbol tables, 2004/2009 editions), tornincasa_2019, iglesias_2026, berez_2026 (datum fitting comparison, BW).
- Surface texture indications (B1 addition): iso-21920-1 (replaces ISO 1302:2002; three acceptance rules, max rule default), iso-21920-3 (default completion of callouts; replaces ISO 4288), iso-25178-1 (areal); berglund_2020 (functional texture specification). ISO 21920-2 recorded as a fact (replaces ISO 4287/13565/12085).
- Process-specific tolerancing (B1 addition): castings iso-8062-3 (2023), moulded-part indications iso-10135, plastics iso-20457, welded constructions iso-13920, US castings/forgings/molded asme-y14-8 (2022), US composites asme-y14-37 (2019), AM: moroni_2017, pei_2022, praniewicz_2020 (TSS from ASME Y14.46, which is recorded in P0-03), extruded aluminium product standards vs GPS (humienny_2021 JME).
- Legacy editions and edition mapping (B1 addition): ISO 1101 chain; DIN 7167 (envelope default without indication), DIN 7168 (legacy general tolerances), DIN ISO 2768-2 (withdrawn, → DIN EN ISO 22081); Y14.5M-1994 → 2009 → 2018 change lists live in each edition's appendix A (all PW); DTIC 1994 report (BW) for 1946–1982.
- National dialects: China, Russia, Japan, Germany (seed); UK BS 8888:2020/2025 (index/invocation wrapper over ISO GPS); Canada CSA B78.2-M91 (status conflicting). Australia AS 1100.201 found only in vendor blogs (no entry).
- Other GPS indications: cones iso-3040, edges iso-13715 (ISO 8785 surface imperfections sits in P0-10).
- Formal / mathematical semantics and representation: requicha_1983, feng_1991, ballu_2015, mccaleb_1999, shakarji_2025, wu_2016, leonard_2013; snowball added qin_2017 (review of ten representation models), qin_2016 (OWL/SWRL semantics of composite position), roy_1998 (parametric form zones, BW), schleich_2020 (tolerancing informatics, BW).

### Gaps (not yet covered)

- Edition change lists themselves (appendix A of Y14.5M-1994, Y14.5-2009, Y14.5-2018; annex on changes of ISO 21920-1) are PW; no free mapping table between legacy US editions was found except the blocked DTIC report.
- ASME Y14.5.1 math beyond catalogue text; ISO 5459 annex association vs ASME constrained L2 (berez_2026 is BW).
- AS 1100.201 (Australia), KS (Korea), ABNT (Brazil), IS (India), UNE, NF, UNI national editions not recorded; JIS still blocked (JSA maintenance until 2026-11-11).
- ISO 8062-4 (not in STN catalogue), ISO 25178-3 (areal operators), ISO 16610 filters, ISO 18391 interplay with texture, ISO/TS 17863 (moveable assemblies), ISO 14405 statistical size vs ASME ST.
- Other product standards with their own tolerancing dialects (EN 755-9 type): forgings (EN 10243), sheet metal, springs, gears (ISO 1328) — only extruded aluminium seen so far.
- Language sweep not yet run for this pass (German, Chinese, Japanese, Russian, Polish, Czech sources are visible as leads).

### Open questions recorded by sources (not answered here)

- Seed questions remain (ISO 1101 partitioning/default filter not defined; ISO 22081 vs ISO 2768-2 status; Y14.5.1 edition coupling; Russian dual rule sets; residual non-mappable ISO↔ASME cases).
- ISO 5458:2018 makes SZ/CZ/CZR mandatory for patterns with unlocked degrees of freedom while ISO 1101:2017 keeps SZ optional (humienny_2023).
- ISO GPS gives no default roundness filter or probe tip, unlike ASME B89.3.1 (humienny_2023).
- ISO 17450-1 gives no operative definition of the deviation (measurand) for specifications by zone; frizza_2024 proposes one and asks for a standardised statistic for variable-width zones.
- Whether a volumetric (voxel) comparison can state conformity directly (moroni_2017).
- Measurands of lattice/TSS tolerances depend on sampling and registration (praniewicz_2020).
- BS 8888:2025 publication date and change list (sources disagree on dates).

### Saturation state (snowball pass, 2026-11-09)

Snowball literature thread: approaching saturation; standards/dialect thread: not saturated.
Evidence (last ten distinct steps, new relevant entries / items screened):
forward cites humienny_2021+humienny_2023+ballu_2015 2/44; forward cites morse_2018 1/~200; backward refs zupan_2024 5/26 (all standards leads);
forward cites shakarji_2025+mccaleb_1999+requicha_1983 0/51 (only blocked classic surveys); gap query "ISO 1101 2017 new tolerancing tools" 2/13;
gap query "ASME Y14.5 2018 changes 2009" 0/13; gap query "geometrical tolerancing standards comparison national" 0/13 (one T3 no-new);
Y14.37 search 1/16; ISO 20457 search 1/10; BS 8888:2025 search 0 (update only).
Literature steps run well under 10 % new; standards-catalogue steps still yield about one new process-specific or national standard per query.

### Terminology (original-language terms collected)

- Seed terminology retained below; additions from this pass:
- English ISO/ASME: gauging zone, inflation factor (frizza_2024); geometrical verification specification (maltauro_2023); theoretical / derived supplemental surface (TSS / DSS, ASME Y14.46); PLTZF / FRTZF (composite position tiers); SEP REQT; A-A common datum (ISO) vs single letter (ASME); maximum-tolerance rule, 16 % rule, median rule (ISO 21920-1); set-up class Scn, nesting index Nic; DCTG / GCTG / RMAG (ISO 8062-3 grades); DCTG 15wt; ABF acceptance conditions, ΔLV (ISO 20457); DFT INCL, +DFT, −DFT, match draft, full feature modifier, parting line symbol (ASME Y14.8); ply table (ASME Y14.37).
- German: Hüllbedingung ohne Zeichnungseintragung (DIN 7167), Allgemeintoleranzen; Längen- und Winkelmaße, Form und Lage; nicht für Neukonstruktionen (DIN 7168), Toleranzen für Form und Lage ohne einzelne Toleranzeintragung (DIN ISO 2768-2), Oberflächenbeschaffenheit: Profile (ISO 21920), Maß-, Form- und Lagetoleranzen für Formteile (ISO 8062).
- French: État de surface: Méthode du profil (ISO 21920), Tolérances dimensionnelles et géométriques des pièces moulées (ISO 8062).
- Slovak (catalogue): Charakter povrchu: Profil, Označovanie charakteru povrchu, Pravidlo akceptácie maximálnej / 16-percentnej / mediánovej tolerancie, Rozmerové a geometrické tolerancie pre tvarované diely, prídavky na obrábanie.
- English product-standard terms (EN 12020-2): contour, convexity–concavity, twist, angularity (non-GPS meanings).

Seed terminology:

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

- Snowball pass (2026-11-09): czasopisma.pan.pl serves Metrology and Measurement Systems PDFs to curl (journals.pan.pl does not); INRiM IRIS (iris.inrim.it), Politecnico di Milano (re.public.polimi.it), Chalmers (research.chalmers.se), sv-jme.eu, jmacheng.not.pl, tsapps.nist.gov, asme.org getmedia front-matter PDFs and din.de table-of-contents downloads all worked without identity.
  Blocked: ScienceDirect, MDPI, mmscience.eu (Cloudflare), apps.dtic.mil (403), CSA store (403), BazTech/yadda (captcha), Deep Blue (403). STN previews of withdrawn editions return 404.
  NIST-hosted publisher PDFs from the ASME digital collection carry an ASME terms-of-use stamp (treated as use-restriction); Huddersfield eprints item pages redirect to Huddersfield Pure (§ 4.4 footer).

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
- Information models: mccaleb_1999 (EXPRESS).
- New statistical semantics: shakarji_2025.

### National and regional dialects
- China: gbt-1182 (with the GB/T 17851, 16671, 17852, 13319, 45683 set), gbt-1958 (verification standard without ISO counterpart).
- Russia: gost-r-53442, gost-r-2-308-explanatory-note_tk482_2022 (two parallel series, conflicts, 2023 consolidation).
- Japan: jis-b-0021.
- Germany: din-2769, steger_2025; DIN EN ISO adoptions are identical to ISO.
- Latin America (Spanish-language teaching/comparison): iglesias_2026.

### Surface texture indications (snowball additions)
- Profile: iso-21920-1 (indication, acceptance rules, replaces ISO 1302), iso-21920-3 (specification operator defaults, replaces ISO 4288); ISO 21920-2 fact in iso-21920-1 entry.
- Areal: iso-25178-1 (indication; references ISO 25178-2/-3, x3p in part 72).
- Function-oriented specification: berglund_2020. Overview mention: zupan_2024.

### Process-specific tolerancing dialects
- Castings / moulded parts: iso-8062-3 (general tolerances and machining allowances, DCTG/GCTG grades), iso-10135 (drawing indications), iso-20457 (plastics), asme-y14-8 (US castings, forgings, molded parts, incl. draft, parting line, equalizing datums).
- Welded constructions: iso-13920. Composites: asme-y14-37. Extruded aluminium product standards vs GPS: humienny_2021 JME.
- Additive manufacturing: moroni_2017 (voxel-based hybrid PMI, CT verification by NMI), pei_2022 (lattice GD&T review, TSS), praniewicz_2020 (TSS verification with FVM/XCT/CMM); ASME Y14.46 recorded in P0-03.

### Legacy editions and edition mapping
- US: asme-y14-5-dimensioning-tolerancing_asme_2009 (appendix A changes, D former practices), asme-y14-5m-dimensioning-tolerancing_asme_1994, gdt-standards-evolution-1946-1982_arccb_1994 (BW), lemu_2014 (ISO 1101:1983 practices dropped in 2004).
- ISO: edition chain and 2017 change list in iso-1101-geometrical-tolerancing_iso_2017; composite frames of ISO 5458:1988 no longer defined (humienny_2023).
- Germany: din-7167 (envelope default without indication; applies when ISO 8015/DIN 2300 not cited), din-7168 (legacy general tolerances), din-iso-2768-2 (→ ISO 22081), din-2769 (seed).
- UK/Canada: bs-8888 (2020 → 2025), csa-b78-2 (1986 → M91).

### Measurand and verification semantics
- Measurand from a tolerance zone: frizza_2024 (gauging zone inflation), humienny_2023 (identical callouts, different measurands), shakarji_2025 (seed).
- Verification specification as its own layer: maltauro_2023 (BW).
- Datum fitting choices and their effect: berez_2026 (BW), asme-y14-5-1 (seed).

### Representation of tolerance semantics (overlap P0-03, P1)
- Reviews: qin_2017 (ten models), schleich_2020 (BW), lemu_2014.
- Specific models: qin_2016 (OWL/SWRL, composite position), roy_1998 (parametric form zones, BW), ballu_2015 (GeoSpelling, seed).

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
- Snowball-pass leads (2026-11-09): Humienny 2021 CIRP JMST doi:10.1016/j.cirpj.2021.02.009 (PW); Morse et al. 2014 MST doi:10.1088/0957-0233/25/6/064001 (PW); Ameta, Fox, Witherell 2018 TSS doi:10.1016/j.procir.2018.02.023 (BW);
  Praniewicz et al. 2023 Addit. Manuf. 68 (TSS partitioning); Oezden et al. 2019 IOP 564:012047 (drawing ambiguities); Jayaraman & Srinivasan 1989 doi:10.1147/rd.332.0090 (PW);
  Juster 1992 doi:10.1016/0010-4485(92)90086-p; Roy, Liu, Woo 1991 doi:10.1016/0010-4485(91)90045-x; Dantan et al. 2008 doi:10.1016/j.cad.2008.01.004 (PW);
  NIST "analysis of recent standards on composite product models" (P0-03); BS 8888:2025 change list; ISO 8062-4, ISO 25178-3, ISO/TS 17863, EN 10243 forgings, ISO 1328 gears as product-standard dialects; AS 1100.201; JIS retry after 2026-11-11.
